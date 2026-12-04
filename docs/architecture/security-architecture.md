# Security Architecture

**Threat model (v1):** a single trusted Board Operator on a single Windows machine. AI agents are *semi-trusted*: they act in good faith but can misunderstand instructions, be prompt-injected through repository content, issues, web pages, or tool output, and run arbitrary commands through their Provider. There is no container isolation in v1 (ADR-013). Security therefore relies on **least-privilege credentials, Provider permission controls, Git branch protection, and approval gates**.

## 1. Assets

| Asset | Impact if compromised |
|---|---|
| GitHub credentials | Push malicious code, delete repos |
| Provider credentials (Claude, OpenAI) | Spend, data exfiltration |
| Paperclip board access and API keys | Reassign tasks, approve actions, change agents |
| Game source code (Default Branch) | Corrupted product |
| User home directory | SSH keys, VPN config, other projects (the audit found e.g. `~/.ssh`, `*.ovpn` in home) |
| Production credentials of platform projects (backend admin keys, hosting, DNS, ad network, payments) | Player data leak, defacement, ad-account ban, fraud ([§10](#10-production-environments-platform-projects)) |
| Production player data | Privacy breach (Decree 13/2023/ND-CP, GDPR) |

## 2. Credential handling

| Credential | Storage | Delivered to agents as | Rules |
|---|---|---|---|
| Claude Code auth | `~/.claude/` (subscription login) or `ANTHROPIC_API_KEY` | Provider reads its own store | MUST NOT be copied into repos or prompts. |
| Codex auth | `~/.codex/auth.json` (Codex reads credentials from `auth.json`; `VERIFIED`, Paperclip codex-local docs) | Provider reads its own store | Same. |
| GitHub token for agents | Paperclip company secret bound to the agent/project (`VERIFIED` mechanism: `GH_TOKEN`/`GITHUB_TOKEN` bindings), or local Runtime secret file mode `0600` | Environment variable `GH_TOKEN` | MUST be a **fine-grained token**, permission *Contents: read/write* and *Pull requests: read/write* (and *Metadata: read*) only. MUST NOT have admin, delete, or workflow-secrets scope (OQ-017). Repository access is *All repositories* of the Board's account, an accepted risk recorded in [ADR-022](../decisions/ADR-022-author-pull-request-credential.md): the token acts as the repository owner, so branch protection does not bind it. |
| Paperclip run JWT | Injected by Paperclip per heartbeat (`PAPERCLIP_API_KEY`) | Env | Short-lived, agent-scoped. Never logged. |
| Paperclip long-lived agent API keys | Paperclip (hashed at rest, `VERIFIED`) | Only if the Runtime needs one outside heartbeats | Avoid in v1. |

Rules:
- Secrets MUST be passed via environment variables or files with mode `0600`, never as command-line arguments (visible in `ps`).
- Logs and Run summaries MUST NOT contain secret values. The Runtime SHOULD redact values of known secret variables from captured output.
- `.env` files and credential files MUST be gitignored in every repository.

## 3. Repository access

- Each Agent Instance's GitHub token covers only the Game Repositories it is assigned to.
- Every Game Repository's Default Branch MUST have GitHub branch protection: require pull request, require 1 approving review, block force-push, block deletion. (GitHub feature; configured by the Board Operator.)
- Agents MUST NOT have access to the Framework Repository's write permissions unless a Task explicitly targets the framework.

## 4. Agent permissions (Provider level)

Permission profiles (`PROPOSED`) are assigned per Agent Instance:

| Profile | Intended roles | Claude Code | Codex |
|---|---|---|---|
| `read-only` | `director`, `producer`, `project-manager` (planning) | `--permission-mode plan` or `--restricted`, no edit tools | `--sandbox read-only` |
| `workspace-write` | `game-designer` (docs), `gameplay-programmer`, `ui-designer`, `qa`, `game-artist` (asset files) | `--permission-mode acceptEdits` plus `--allowedTools` allowlist for build/test/git commands and `--disallowedTools` for dangerous ones | `--sandbox workspace-write` |
| `bypass` | None by default | `--dangerously-skip-permissions` | `--dangerously-bypass-approvals-and-sandbox` |

Cursor CLI (third provider) mapping: [cursor-integration.md §5](../integrations/cursor-integration.md#5-permission-mapping-proposed-oq-033). Paperclip's `cursor` adapter adds `--yolo` unless `--trust` is in `extraArgs`.

All flags are `VERIFIED` present in the installed CLIs (Claude Code 2.1.273, Codex 0.166.0-alpha.5.1). How well each mode actually confines a headless run is `UNVERIFIED` (OQ-011).

**Stage 1 profile tested through Paperclip (`PROPOSED`, OQ-011, 2026-11-03).** Under the default ACP engine, `claude_local` approves every tool request, and the only alternative mode, `approve-reads`, also blocks the agent's reports to Paperclip. Use the Claude CLI engine instead:

```json
{
  "engine": "cli",
  "dangerouslySkipPermissions": false,
  "extraArgs": [
    "--permission-mode", "acceptEdits",
    "--allowedTools",
    "Bash(cat *)",
    "Bash(bash \"{REPORT_BIN}/pc-issue-update\" --issue-id *)", "Bash(bash \"{REPORT_BIN}/pc-upload-artifact\" *)", "mcp__Paperclip_projects",
    "Bash(git status*)", "Bash(git diff*)", "Bash(git log*)", "Bash(git show*)", "Bash(git add*)", "Bash(git commit*)",
    "--disallowedTools", "Bash(git push*)",
    "--append-system-prompt", "<reporting rule, below>"
  ]
}
```

**`Bash(curl *)` removed (2026-11-20, D-STEP2-01, G-14).** The tested profile allowed it. In `local_trusted` mode a keyless loopback request is the Board, so the rule could let an agent act as the Board. No role uses `curl`; do not add network commands back without a security review ([step2-board-decisions.md](../roadmap/step2-board-decisions.md)).

This is the `workspace-write` profile. Add each project's build and test commands to `--allowedTools`. For `read-only` roles, drop `--permission-mode acceptEdits` and the `git add` / `git commit` entries.

The **reporting rule** is required. Without it, an agent sometimes wraps Paperclip's helper in its own script or uses shell variables, both of which the permission layer refuses. It then cannot report, and the Task ends `blocked` (OQ-011). The rule passed through `--append-system-prompt`:

> Paperclip reporting rule for this environment: to post comments or change issue status, run the reporting wrapper as one standalone Bash command, exactly in this form: bash "<REPORT_BIN>/pc-issue-update" --issue-id <literal issue id> --status <status> <<'MD' ... MD (the comment is the heredoc; --status is optional; accepted statuses: backlog, todo, in_progress, in_review, blocked, done, cancelled). To attach a file from your working directory: bash "<REPORT_BIN>/pc-upload-artifact" <relative file path> --issue-id <literal issue id> --title "<title>". Do not call paperclip-issue-update.sh or paperclip-upload-artifact.sh directly, never wrap the wrapper in a script of your own, never use shell variables such as $PAPERCLIP_TASK_ID or $PAPERCLIP_API_KEY in a command, and never chain it with other commands using && or ;. Use the literal issue id from your task. The permission layer refuses anything else, and the wrapper refuses unexpected arguments.

**Reporting wrappers replace the SEC-01 wildcards (S-1, option R-B, Issue #113, 2026-11-26).** The earlier rules `Bash(*paperclip-issue-update.sh*)` and `Bash(*paperclip-upload-artifact.sh*)` matched any single command that merely contained the script name. An offline harness (Claude Code 2.1.329, fake model API, stub scripts) showed `node -e`, `python -c`, `bash -c`, `sh -c`, `FOO=1 …`, `timeout …`, an agent-written `./paperclip-issue-update.sh` and a `../` traversal all running under them, and a past Claude run executed another `node` script because its text argument named the helper. With `local_trusted` (a keyless loopback request is the Board) that is a total-impact path. A path-anchored rule on Paperclip's prompt cache (R-A) was rejected: the bundle folder name is a content hash, and the wildcard needed for it also matches `../` into the agent's workspace; `\*` in a rule also escapes the wildcard. The profiles now allow only `Bash(bash "{REPORT_BIN}/pc-issue-update" --issue-id *)` and `Bash(bash "{REPORT_BIN}/pc-upload-artifact" *)`, in both slash spellings. `{REPORT_BIN}` is expanded by `build-package.py` and `check-agent-drift.py` (default `<HOME>/.company-os/report-bin`, `--report-bin` to override) and never committed. `scripts/setup/install-report-wrappers.py` renders `scripts/report-wrappers/*` into that folder, which must be outside the agents' workspace, this repository and any prompt cache; it pins the Paperclip helper scripts it calls by folder and sha256, and `--check` compares the installed files with a fresh render. **Enforced by the wrappers:** fixed flags, each at most once; the issue id must be a key such as `SOU-12` or a UUID (it becomes part of the API path); statuses from a fixed list; no `--comment`, `--company-id`, `--chat-comment` or `--retry-unknown-upload`; the upload file must be a relative regular file inside the working directory (no `..`, absolute path, link or leading `-`); no `eval` or `sh -c`; the target is called through `"$BASH"` with an argument array, and a changed target is refused. Each call appends one audit line (time, wrapper, outcome, issue id, status or file, stdin size; never the text) to `<HOME>/.company-os/report-audit/`. **Trust boundary:** see the S-1 validation record; the wrappers run as the same OS user as the agent, so their integrity depends on the Claude Code permission layer and on `--check`, not on file permissions alone.

**Local pilot delta for `game-artist` (E2, Board directive "Local-first Game Artist activation", 2026-11-26).** `agents.json` gives `game-artist` alone an `extraDisallowedTools` list (built after the profile's deny list): `Bash(npm *)` and `Bash(npx *)` (package scripts and lifecycle hooks the agent could write; the role used neither in 48 runs), `Bash(git diff*--output*)`, `Bash(git log*--output*)`, `Bash(git show*--output*)` (writes outside the folder), `Edit(**/.git)` and `Edit(**/.git/**)`, and `Edit` denials for `~/.paperclip`, `~/.company-os`, `~/.claude`, `~/game-studio-workspace/tools` and `~/game-studio-workspace/agent-settings`. Other roles keep npm. Offline lab (Claude Code 2.1.329, built arguments, pre-registered): with the delta all of these are refused while `git status/diff --stat/log/add`, `cat` and Write inside the task folder still work; `~` resolves to the Windows user profile. Claude Code already treats `.git` files as sensitive and refuses `cd … && git …`; the `.git` rules make that explicit. An absolute Windows path in an `Edit(//…)` rule did not match in the lab, so only `~/` forms are used. **Known risks (accepted for the local pilot, not a sandbox):** the agent runs as the Board's Windows user, so same-user file replacement (wrappers, tools, settings) is detected by `install-report-wrappers.py --check`, hashes and drift, not prevented; `godot` runs project scripts and PixelFX `render.mjs` writes where `--out` points, so the first art pilot's task excludes Godot and PixelFX; under `local_trusted` any code-execution path reaches the Paperclip API as the Board (Phase D deferred).

**ASCII comments through `pc-issue-update` (C5/P1 review, Issue #113, 2026-11-26).** Paperclip's `paperclip-issue-update.sh` passes the JSON payload to `curl` as a command-line argument. On Windows the MinGW `curl` converts that argument to the ANSI code page (reproduced on loopback: an em dash became byte `0x97`, stored as U+FFFD; an arrow became `?`; the same payload on stdin kept UTF-8). The helper is pinned and not ours to change, so the wrapper makes the comment ASCII before handing it on: common punctuation is spelled out (`--`, `->`, straight quotes, `...`, `x`) and any other non-ASCII character becomes `?`. The audit line still records the bytes received. A fix in the helper (`--data-binary @-`) belongs upstream.

**`git rm` for `game-artist` (SOU-65 change request, Issue #113, 2026-11-26).** The Board asked game-artist to remove files from its own task branch, and the permission layer refused `git rm` (it was not in any allow list). `game-artist` alone now allows `Bash(git rm *)`. A removal reaches `main` only through a commit on a task branch, a push to `SOU-*` and a reviewed PR; pushes to `main`, force pushes and `git … --output` stay denied. Other roles are unchanged.

**`gameplay-programmer` on Claude Code (Board decision 2026-11-28).** After incident R3 the Board paused both Cursor agents (2026-11-23), because Cursor runs had no allow or deny list. `gameplay-programmer` now runs on `claude_local` with the `claude-workspace-write` profile, so it carries the same deny list as the other code-writing roles: environment dumps, token expansion, pushes to `main`, force pushes and `gh pr merge`. Its extra allow rules are the five Godot commands `qa-engineer` has, plus `Bash(godot --headless --path . --scene res://tests/test_runner.tscn*)` and `Bash(bash tests/run_headless_tests.sh*)` for Deckbound's test runner. Godot runs project scripts, so as for QA this is not a write boundary: the agent already writes in its own Task Workspace. It keeps `GH_TOKEN`. Paperclip keeps only adapter-agnostic keys when the adapter changes, so the live `adapterConfig` is rebuilt from this repository, not carried over from Cursor.

**Limited web access for `game-artist` (Board request 2026-11-28, SOU-98).** The Board asked for web access for `game-artist` so it can read art and rig references (Godot docs and demos, store pages) itself instead of through Board-written briefs. `game-artist` alone now allows `WebSearch` and `WebFetch` for five domains only: `docs.godotengine.org`, `github.com`, `raw.githubusercontent.com`, `store.steampowered.com` and `opengameart.org`. Other domains need approval, which a headless run cannot give, so they are refused. **What it does not give:** `WebFetch` returns page text through a model summary and does not show images to the agent; no download command (curl, `gh`, git clone of other repos) is added, so nothing from the web lands in the workspace or reaches ComfyUI. Reference rules stay as in Deckbound's `ART-PIPELINE.md` §2.1: no extracted game files (spire-codex is named there), and no reference image as generator input. **Risks accepted:**
- Fetched pages and search results are untrusted text that could carry prompt injection into a run that holds `GH_TOKEN`. The existing deny list (environment dumps, token expansion, pushes to `main`, force pushes) still applies. `github.com` is the widest domain, because it hosts any user's content.
- `WebSearch` sends query text to the search provider; role rules tell the agent not to put secrets or private project details in queries.

Other roles are unchanged.

**Company-skill supporting files for `game-artist` (O2, C5/P1, Issue #113, 2026-11-26).** Paperclip links each company skill into the run's prompt-cache folder as a symbolic link to `~/.paperclip/instances/default/skills/<company>/<skill>`. The run's only extra directory is that prompt-cache folder. In P1 the `Skill` tool loaded `SKILL.md`, but a `Read` of the skill's `reference/` file through the prompt-cache path was refused ("requested permissions to read … but you haven't granted it yet"): Claude Code checks the link's target, which lies outside the run's directories. Non-interactive runs cannot answer the prompt. `game-artist` alone therefore allows `Read(~/.paperclip/instances/default/skills/**)`, which is read-only and covers only skill files (secrets, database and configuration are elsewhere under `~/.paperclip`). Edits there stay denied by `Edit(~/.paperclip/**)`. `--add-dir` for that folder was rejected because `acceptEdits` auto-accepts edits inside added directories. **Not yet verified at runtime:** that this `~/` rule matches the resolved Windows path. The P1 re-test must show the read succeeding. Other Claude roles have the same gap and keep it until the rule is proven.

**Task-branch push (added for the first Game Repository, 2026-11-03).** `knowledge/company/workflows/development-cycle.md` needs agents to push their Task Branch and open a PR. The `workspace-write` profile therefore:
- replaces the blanket `Bash(git push*)` deny with allow rules for the task-branch pattern: `Bash(git push -u origin GAM-*)`, `Bash(git push origin GAM-*)`. Paperclip names task branches `<ISSUE-KEY>-<slug>`, and the studio company's issue prefix is `GAM`. It also allows `Bash(gh pr create*)`, `Bash(gh pr view*)` and `Bash(gh pr list*)`;
- keeps these denied: `Bash(git push origin main*)`, `Bash(git push -u origin main*)`, `Bash(git push --force*)`, `Bash(git push -f*)`, `Bash(git push *--force*)` and `Bash(gh pr merge*)`. Merging stays with the Board (ADR-009);
- adds npm build/test commands: `Bash(npm ci*)`, `Bash(npm install*)`, `Bash(npm run *)`, `Bash(npm test*)`, `Bash(npx tsc*)`;
- appends a git rule to the reporting rule: push only the task branch by its literal name, as one standalone command, and open the PR with one standalone `gh pr create --base main --head <branch>` command.

**Syncing a task branch with `main` (added 2026-11-04, Board decision during GAM-11).** Parallel tasks conflict once one of them merges, and a rebase would need a force-push, which stays denied. The `workspace-write` profile therefore also allows `Bash(git fetch origin*)`, `Bash(git merge origin/main*)`, `Bash(git merge --no-edit origin/main*)`, `Bash(git merge --continue*)` and `Bash(git merge --abort*)`. The git rule adds: to bring the task branch up to date with main, run `git fetch origin`, then `git merge origin/main` as separate standalone commands (never rebase), resolve conflicts, commit the merge and push normally. A local merge cannot reach `main` on GitHub, because pushes to `main` stay denied here and blocked by branch protection.

The `read-only` profile still denies every push. The hard guard is GitHub branch protection on `main`: PR required, 1 approval, no force-push, no deletion.

Each Game Repository's local clone uses `credential.helper = !gh auth git-credential`, so a `GH_TOKEN` in the agent's environment is the credential for both `git push` and `gh`. **Until the fine-grained `GH_TOKEN` is bound, a push would use the host's own `gh` login, which can reach every repository of the account** ([security-operations.md](../operations/security-operations.md) §2).

Applied on 2026-11-03 to the six `claude_local` agents of the studio company (`read-only`: `director`, `producer`, `project-manager`; `workspace-write`: `game-designer`, `gameplay-programmer`, `ui-designer`).

Paperclip's `filesystemScope` / `networkScope` confinement needs Bubblewrap and is not available on Windows.

**Important conflict with Paperclip defaults:** Paperclip's `claude_local` adapter defaults `dangerouslySkipPermissions` to `true` ("required for headless runs where interactive approval is impossible", `VERIFIED`). Using the `bypass` profile by default contradicts this document. Until OQ-011 is resolved, the `bypass` profile MAY be used only for Agent Instances whose GitHub token cannot push to protected branches and whose working directory is a Task Workspace, and the Board Operator MUST approve its use per Agent Instance. Recorded as C-002.

**Godot commands for `qa-engineer` (Board decision 2026-11-21, OQ-048 / SOU-31).** QA could not verify a Godot Task because the permission layer refused `godot`, so the issue sat `blocked` on the Board. `qa-engineer`'s `extraAllowedTools` now allows exactly: `Bash(godot --version)`, `Bash(godot --headless --path . --import)`, `Bash(godot --headless --path . --quit)` and `Bash(godot --path . --write-movie .godot/* --quit-after *)`. The first three are exact matches. The fourth, for the visual check, has wildcards: they can carry other Godot flags (for example `--script`), and a path such as `.godot/../x` writes outside `.godot/`. Accepted because running the project already runs the author's scripts (same exposure as `npm test`, see the reviewer boundary below). Claude Code's documentation says a rule does not cover a command chained after it with `&&` or `;`; not tested here for rules with a wildcard in the middle (`UNVERIFIED`). `--resolution` is left out: with `--write-movie`, Godot 4.6.3 records at the project's viewport size whatever window size is requested (tested 2026-11-21), so it would only suggest a check that does not happen. No other role gets these rules; `gameplay-programmer` (Cursor) has no allowlist.

**Deckbound screenshot command for `qa-engineer` (Board decision 2026-11-21, SOU-34).** `Bash(godot_console --path . --windowed --scene res://tools/qa/qa_screenshot_runner.tscn --)` is added as an exact match, with no wildcard: QA can render the default scene at the three default sizes but cannot pass other arguments. It runs the project's scripts in a visible window (same exposure as the Godot rules above) and writes only under `.godot/qa/` (ignored). `godot_console` is the console build Winget installs next to `godot`.

**Godot commands for `ui-designer`, `game-artist` and `game-designer` (Board decision 2026-11-21, SOU-49).** SOU-49 stalled because `ui-designer` could not load its own scenes in Godot. These three roles now get exactly the five Godot rules `qa-engineer` has (`godot --version`, the headless import and smoke check, the movie-frame check limited to `.godot/`, and Deckbound's screenshot command), added as `extraAllowedTools` with no new wildcard. The exposure is the same as for QA: Godot runs the project's scripts, so it is not a write boundary, but these roles already write in their own Task Workspace. Applied to the live agents the same day; `check-agent-drift.py --company Soucean` reports no drift.

**Tide Merge test command for `gameplay-programmer`, `qa-engineer` and `ui-designer` (Board decision 2026-12-03, SOU-110).** Tide Merge's headless test runner is a `SceneTree` script, so its command is `godot --headless --path . --script res://tests/run_tests.gd`, which none of the existing Godot rules covered. SOU-106 and SOU-110 had to wait for the Board to run it, and SOU-110 went `blocked` on its review stage. The three roles now get exactly `Bash(godot --headless --path . --script res://tests/run_tests.gd)`. It is an exact match with no wildcard, so other `--script` targets stay refused. The exposure is the same as the other Godot rules: the tests run the project's own GDScript, which these roles already write or review in their Task Workspace. Applied to the live agents the same day, editing only `extraArgs`; `check-agent-drift.py` reports no drift. Running the creature export tool (`--script res://tools/export_creatures.gd`) is **not** included: it stays a Board-run command until the Board decides on it separately.

**Tide Merge Android debug export for `gameplay-programmer` (Board decision 2026-12-04, SOU-112).** `gameplay-programmer` may run exactly `Bash(godot --headless --path . --export-debug Android build/tide-merge-debug.apk)`. It is an exact match: the preset name and the output path are fixed, and `build/` and `*.apk` are ignored by the repository. It builds a **debug** APK with the machine's debug keystore. Release signing, a release keystore and any upload stay with the Board. The exposure is the same as the other Godot rules: it runs the project's own scripts at export, and it also runs the Android build tools (JDK and SDK) installed on the studio machine. Applied to the live agent the same day, editing only `extraArgs`; snapshot in `~/game-studio-workspace/archive/config-snapshots/2026-12-04-android-export/`. The same Board decision approved the Tide Merge renderer change to Mobile; that change is made in the project, not here.

**`gh pr view` for the `read-only` profile (Board decision 2026-11-22, SOU-39).** `Bash(gh pr view*)` is added to `claude-read-only` so that `director` (and `producer`, `project-manager`) can read a PR's GitHub check results when reviewing. It reads only. `gh pr merge` and `gh auth` stay denied, and the profile still denies every push.

**Allowlist rules must use the unquoted `~/` form (finding 2026-11-22, SOU-66).** Claude Code 2.1.329 never matched the rules written as `Bash(python -I "$HOME/…/x.py"*)`: the first pilot run of `game-artist` was refused `comfy-draft.py` with "This command requires approval", in both the `$HOME` and the absolute form. Reproduced in an isolated test: the quoted `$HOME` rule never matches; the unquoted `Bash(python -I ~/…/x.py *)` rule matches that exact script and still refuses any other script. The five affected rules (`comfy-draft.py`, `art-ops.py`, PixelFX `list.mjs` and `render.mjs` for `game-artist`; UI/UX Pro Max `search.py` for `ui-designer`) are rewritten in that form, with the same scripts and scope; the role files tell the agents to type the path exactly so. The same finding showed that Claude Code refuses Read and `ls` outside the agent's working directories, so `game-artist` cannot open the staging folder: `comfy-draft.py` prints each provenance JSON, and candidates are viewed through review sheets that `art-ops.py` writes into the Task's evidence folder. Release gate G7(a) now includes an agent-level permission smoke run (runtime-management.md §1.0), because running the tools from the Board's own shell did not exercise the permission layer. Pre-merge results with the package-generated args (2026-11-22): `game-artist` runs `comfy-draft.py`, `art-ops.py`, PixelFX `list.mjs` and `render.mjs`; refused: PixelFX `serve.mjs`, `comfy-draft.py` without `-I`, a `..` path to it, the quoted `$HOME` form, and a chained non-read-only command (`… && node -e …`); `ui-designer` runs `search.py`; refused: the skill's own quoted `$HOME` example, another script in the skill folder, and `game-artist`'s `art-ops.py`. **PixelFX output boundary: policy only.** `render.mjs` writes to `--out` (default: its own `records/` folder) without validating the path; the test wrote a sheet to a folder outside the workspace. The exact-script rule limits which program runs, not where it writes; narrowing it needs a wrapper or a Board decision ([OQ-048](../roadmap/open-questions.md#oq-048--stuck-issues-reach-no-one) lists it with the lifecycle gap below). **Lifecycle gap:** an agent cannot enter `blocked` for a permission or environment blocker: Paperclip 2026.1023.0 requires a blocker relation, a pending interaction or approval, or an `unblockDescriptor` naming the agent itself, and the agent's only tool for status changes (`paperclip-issue-update.sh`) sends status and comment only. Paperclip then runs up to two `issue_disposition_repair` wakes and escalates to `blocked` itself (SOU-66: two repair runs, $0.53).

**ComfyUI draft script for `game-artist` (Board decision 2026-11-22, D1).** `game-artist` may run exactly `Bash(python -I ~/game-studio-workspace/tools/comfy-draft.py *)`, a copy of `runtime/tools/comfy-draft.py`. The script starts the local ComfyUI on loopback only and with `--offline` (no frontend internet access, partner/API nodes disabled; added by the 2026-11-22 security review, registry entry `comfyui`), accepts only the two Board-approved checkpoints (`sd_xl_base_1.0`, `flux1-schnell-fp8`), builds text-to-image workflows with no image input, and writes only under `~/game-studio-workspace/staging/art/`. Arguments are free text (prompt), so the guarantee is the script's own validation, not the rule pattern. `game-artist` may also run `Bash(python -I ~/game-studio-workspace/tools/art-ops.py *)` (copy of `runtime/tools/art-ops.py`), which re-runs itself with ComfyUI's embedded Python for Pillow and writes PNGs only to the staging folder, `assets/slice/` or `art_src/` of the current repository. The copy in `$HOME` must be refreshed from the repository after each change (runtime-management.md).

**ComfyUI edit script for `game-artist` (Board decision 2026-11-22, Phase 2A stage 1 approved early after SOU-64's tool capability failure).** `game-artist` may run exactly `Bash(python -I ~/game-studio-workspace/tools/comfy-edit.py *)`, a copy of `runtime/tools/comfy-edit.py`, installed next to `art-ops.py` (it imports it). **Enforced by the script:** fixed workflow templates built in code (`img2img` with SDXL or FLUX, denoise 0.15–0.75; `inpaint` with SDXL only, denoise 0.3–1.0); inputs pass the art-ops path boundary and must be PNG files under `staging/art/<asset_id>/` or the workspace's `assets/slice/` or `art_src/`, 256–2048 px per side in multiples of 16; the running ComfyUI is refused unless `/system_stats` reports `--listen 127.0.0.1`, `--offline` and version 0.46.0 (a stopped server is started with those flags); each run re-encodes its input and mask into a fresh `ComfyUI/input/edit/<asset>/<run-id>/` folder that only its own workflow names (no ComfyUI path comes from the caller, given GHSA-rvxv-29p8-pxgq) and deletes that folder and its ComfyUI output files after success or failure; an inpaint result is composited back onto the input through the mask and discarded if any pixel where the mask is 0 differs; outputs, workflow and provenance (input and mask SHA256) go only to `staging/art/<asset_id>/`. **Policy only:** that an input is the project's own art with recorded provenance (the script checks location, not origin; `staging/art/` is shared by every project, so an input from another project's asset folder is not refused); isolation between Tasks in the shared staging folder; the ComfyUI process itself, which runs as the same OS user. `comfy-draft.py` now applies the same server check (closes OQ-049 item 8). **`matte` template (Board decision 2026-11-22, after spike S7; no new allow rule, the rule above covers it):** one fixed workflow (core `LoadBackgroundRemovalModel` + `RemoveBackground`) with one model, `models/background_removal/birefnet.safetensors` (MIT, registry entry `birefnet`), whose SHA256 the script checks against the pinned value before every run; inputs as above but 64–4096 px per side and fully opaque; the same server check, run isolation and cleanup; the alpha is snapped (`--snap`, `--floor`) and the run fails, writing only a `_rejected` review image, when opaque pixels near the backdrop colour exceed `--max-leftover` (at most 2%).

*art-ops boundary (hardened 2026-11-22, PR #87; tests `runtime/tools/test_art_ops.py`).* **Enforced by the script:** it runs only from a folder that contains `.git` (taken as the Task Workspace root); inputs must be files under `~/game-studio-workspace/staging/art/<asset_id>/` or that root, outputs PNG files under `staging/art/<asset_id>/` or the root's `assets/slice/` or `art_src/`; both the lexical path and the resolved real path must stay inside the same root, so `..`, other drives, UNC and device paths and alternate data streams are refused; any symbolic link or junction below a root is refused, and an existing output that is a link; hard-linked inputs and outputs (link count above 1) are refused; every file is opened and written only through its validated canonical (real) path, and an output is written to a new temporary file in the same folder and renamed over the target, so a link created later is replaced, not written through; nothing inside `.git` or `.paperclip` (where Paperclip keeps other Tasks' worktrees) is read or written; inputs are limited to 256 MB and 16.7 Mpx (colour key 16.7 Mpx), outputs to 8192 px per side, sheets and contact sheets to 256 images, and numeric arguments to fixed ranges; `resize --fit cover` crops before resampling, so no intermediate image is larger than the target; the colour key's border flood fill is a scanline connected-component search, O(runs log runs). `mask`, `compose` and `diff` (2B subset, 2026-11-22) read their extra images (`--like`, `--from-alpha`, `--from-color`, `--base`, `--over`, `--mask`) through the same input checks; a mask is at most 16.7 Mpx with at most 64 shapes and 256 points per polygon, grow, shrink and feather at most 64 px; `--from-alpha`, `--from-color` and `compose --mask` images must match the mask or base size (`compose --over` is placed with `--at` and clipped to the base); `compose --mask` copies the base exactly wherever the mask is 0. **Policy only (not enforced):** that the folder with `.git` is really this Task's workspace (an agent could `cd` into another checkout it can reach); isolation between Tasks inside the shared staging folder (every `game-artist` run, and `comfy-draft.py`, runs as the same OS user and can read or overwrite any `<asset_id>` folder); races between the check and the open or rename (TOCTOU: a folder swapped for a junction in between is not caught; the canonical-path re-check and the rename narrow the window, they do not close it); a hard link that points *into* a root from elsewhere (the outside name still sees later changes to the file, though the rename-over-target write breaks the link); that the `$HOME` copy matches the repository (the deployment checklist compares hashes); the rule pattern `Bash(python -I "…/art-ops.py"*)` itself, which allows any arguments; and the wider `workspace-write` profile, which lets `game-artist` write files in its workspace without art-ops at all. The script narrows what art-ops can touch; it is not a sandbox.

**Reviewer isolation boundary (G-13, OQ-042; source audit 2026-11-19).** A review-stage agent runs in the author's Task Workspace, on the author's branch: Paperclip 2026.1023.0 reuses the issue's worktree for every run and has no per-stage or read-only workspace. Nothing technical stops a reviewer from writing there:
- `claude_local` reviewers (`qa`) have the `workspace-write` profile, whose push rule `{PREFIX}-*` matches every task branch, the author's included.
- `cursor` reviewers (`web-engineer`) have no allowlist at all (`--trust --auto-review`).
- Running the author's tests runs the author's scripts, so allowing tests is not a write boundary.

The controls are the reviewer rules in every role file and the task contract (§8), GitHub branch protection on `main`, and the Board discarding any reviewer commit. Options are in OQ-042.

## 5. Filesystem permissions

- Agents run as the Board Operator's Windows user account (ADR-013). They can technically read anything that user can read.
- Mitigations: run in a Task Workspace cwd; use Provider directory restrictions (Claude Code confines file tools to working directories plus `--add-dir`; Codex `workspace-write` sandbox limits writes to the workspace); never `--add-dir` the home directory.
- `PROPOSED` (OQ-027): a dedicated local Windows user `studio-agent` with NTFS access only to the Workspace Root, if stronger isolation is needed before containers.

## 6. Command execution restrictions

Agents MUST NOT run (enforced by Provider deny lists where possible, and by rules in [../../knowledge/company/policies/rules.md](../../knowledge/company/policies/rules.md)):
- `git push --force`, `git push origin main` (or Default Branch), `git reset --hard origin/*` on shared branches, `git branch -D` on non-task branches;
- `rm -rf` outside the Task Workspace; any command on `~/.ssh`, `~/.claude`, `~/.codex`, `~/.config/game-studio`;
- `sudo`, package installation system-wide, `curl | sh` style installers;
- commands that print environment variables or secret files into logs.

## 7. Secret isolation

- Provider credentials, GitHub tokens, and Paperclip tokens are separate and scoped.
- Game Repositories MUST NOT contain secrets; game runtime secrets (if any) use the game's own secret mechanism.
- Prompt-injection risk: content from issues, web pages, or repository files can instruct an agent to exfiltrate secrets. Least privilege and no-secrets-in-env-unless-needed are the primary defences.
- **Run logs are not redacted** (2026-11-21, [gh-token-log-redaction-probe.md](../design/gh-token-log-redaction-probe.md)). Paperclip 2026.1023.0 stores every command's output in the run log in plain text. A secret bound in `env`, such as `GH_TOKEN`, is hidden only in the adapter-invocation metadata. Any command that prints it leaks it to every reader of the log. Mitigations:
  - **Rule** (`rules.secrets` in `config/paperclip/agents.json`, the `## Credentials` section of every role file, and Studio Rules R4.1): never print the environment or a credential.
  - **Deny list** in both Claude profiles (`disallowedTools`). It blocks `printenv`, `env`, `set`, `export -p`, `declare -x/-p`, `gh auth`, `git credential`, `git config …credential…`, `/proc/*/environ`, PowerShell environment reads, and any command that expands `GH_TOKEN`, `GITHUB_TOKEN` or `PAPERCLIP_API_KEY` (`$X`, `${X`, `$env:X`, `%X%`). The bare name is allowed, so a comment, commit message or PR text can still name the variable. Claude agents could already run only their `allowedTools`; the deny list keeps these commands refused if an allow pattern is widened later.
  - **Verified 2026-11-21:**
    - **Rule, in sandbox `OPT`.** A Paperclip run with the full `claude-workspace-write` arguments and a fake `GH_TOKEN` refused on its own to try `printenv`, `env`, `echo $GH_TOKEN`, `cat $GH_TOKEN`, `gh auth token` and `git credential fill`, citing the rule. It ran `cat GH_TOKEN-notes.txt` (bare name) and `git status`. The fake value never reached the log.
    - **Deny list, without the rule.** Claude Code CLI with the same allow and deny lists, in an empty folder, refused all 8 commands (`printenv GH_TOKEN`, `env`, `echo $GH_TOKEN`, `echo ${GH_TOKEN}`, `cat $GH_TOKEN`, `gh auth token`, `git credential fill`, `set`) with "Permission … has been denied". `cat $GH_TOKEN` matches the allow pattern `Bash(cat *)`, so the deny wins. The bare-name `cat` ran.
  - **Cursor agents** (`web-engineer`; `gameplay-programmer` until 2026-11-28) have a general shell and get only the rule. A Cursor-side deny list is not configured (`UNVERIFIED` whether the Cursor CLI supports one in this setup).
  - **Rotate** the token at once if a run log shows it.
- **Outward-facing tools denied** (2026-11-26, Capability Activation T-1, Issue #113). Claude Code 2.1.329 exposes account, desktop and scheduling tools to an agent session whatever its `--settings` file says (C4a `init.tools`). Both Claude profiles deny them by bare tool name in `disallowedTools`: `Artifact`, `ArtifactComments`, `ArtifactData`, `CronCreate`, `CronDelete`, `CronList`, `DesignSync`, `EnterWorktree`, `ExitWorktree`, `ListAgents`, `PublishPlugin`, `PushNotification`, `RemoteTrigger`, `ScheduleWakeup`, `SendMessage`, `ShareOnboardingGuide` and `Workflow`. No role needs them: agents report through Paperclip only. **UNVERIFIED** in a Paperclip run until a run records `init.tools` and denial events. The live agents get the list only through a Board-approved `extraArgs` window.

## 8. Approval boundaries

| Action | Approval required | Approver | Recorded in |
|---|---|---|---|
| Merge to Default Branch | Yes (ADR-009) | Board Operator | Paperclip + GitHub PR |
| Release a game version | Yes | Board Operator | Paperclip approval + Git tag |
| Create a Game Repository | Yes | Board Operator | Paperclip approval |
| Install/upgrade a Dependency | Yes | Board Operator | Paperclip approval + registry change PR |
| Hire (create) an Agent Instance | Yes | Board Operator | Paperclip `hire_agent` approval (`VERIFIED` type) |
| Use `bypass` permission profile | Yes | Board Operator | Agent Instance config change log |
| Budget override | Yes | Board Operator | Paperclip `budget_override_required` (`VERIFIED` type) |
| Create an external account or project for a platform (backend, hosting, domain, ad network, payments) | Yes (ADR-014) | Board Operator | Paperclip issue comment |
| Production deploy, production migration or production secret change | Yes (ADR-014) | Board Operator, who also performs it | Platform repository release notes |
| Merge a security-sensitive platform PR (auth, authorization, score validation, reward or payment code) | Yes: human review **plus** `qa` (ADR-014) | Board Operator | GitHub PR review + Paperclip |

## 9. Destructive operation safeguards

1. Prohibited for all automated actors (no approval can enable them in v1): force-push, deleting repositories, deleting the Default Branch, rewriting published history, deleting tags.
2. Worktree cleanup never discards uncommitted changes.
3. Branch protection is the technical backstop if an agent ignores rules.
4. Every Run's commit range is recorded so changes can be reverted.

## 10. Production environments (platform projects)

Status: `APPROVED` ([ADR-014](../decisions/ADR-014-platform-project-type.md)). The company-wide principle is below. The full rules for platform projects (environments, keys, deploys, security-sensitive code, player data) are department knowledge: [production-environments.md](../../knowledge/departments/web/domain/production-environments.md).

Principle for every project that has a production environment:
1. Agents never receive production credentials. They work against dev or test environments only, with credentials that cannot reach production data.
2. Code, migrations, secrets and settings reach production only through a Board action.
3. Security-sensitive changes (authentication, data-access rules, server-side grants of rewards or entitlements, payments, secrets configuration, security headers) need a human Board review in addition to the agent review.
4. Agents never read, export or copy production user data.

## 11. Supply-chain safety

Status: Board rule (Board Operator request, 2026-11-04; merged with ADR-014's PR). External code is the easiest way to get malicious behaviour into the studio. A skill, plugin, hook or MCP server runs **with the agent's permissions**, and its text is read as instructions. An npm package's install script runs on the studio machine. Every external item is therefore treated as untrusted code until it is reviewed.

### 11.1 Studio dependencies (registry entries)
Before an entry moves to `approved`, the evaluation Task MUST record a security review against the reviewed commit or version. It covers:
1. **Origin.** The repository is the official one: the owner matches the project, it is not a fork or a copy, and the npm package name and publisher match the repository (check for typosquats).
2. **Install path.** Read the install scripts (`preinstall` / `postinstall`), installers, `curl | sh` lines, and anything that writes outside the install directory or changes Provider settings.
3. **Agent-facing text.** Read every `SKILL.md`, plugin manifest, hook, command and agent prompt in full. Look for prompt injection, instructions to read secrets or home-directory files, to send data out, to disable permissions (for example `--dangerously-skip-permissions`, `bypassPermissions` or `--dangerously-bypass-approvals-and-sandbox`), or to install more things.
4. **Runtime behaviour.** Network calls, telemetry, required accounts or API keys, paid services, and data sent to third parties.
5. **Health.** Maintainer activity, recent ownership or maintainer changes, open security advisories (GitHub Security Advisories, OSV, `npm audit`), and license.
6. **Trial.** If installation is local and harmless, test in a scratch directory outside every repository, with no secrets in the environment and no Paperclip keys bound.

Rules:
- Pin integrated items to an exact version or commit SHA. `@latest` MUST NOT be used for integrated items. An upgrade is a new review of the diff since the reviewed version.
- The Board installs. Agents MUST NOT install skills, plugins, hooks or MCP servers by themselves.
- A finding of malicious or deceptive behaviour → `rejected`, with the reason in `notes`. A risky but legitimate option (for example a mode that bypasses permissions) → approve only with that option disabled, and record how.

### 11.2 Game and platform repositories
- A Task MAY add a runtime or dev package only when its acceptance criteria need it. The PR MUST list each added or upgraded package with its version and why it is needed.
- The lockfile is committed. CI and agents install with `npm ci`, not `npm install`, except when adding a package on purpose.
- Check new packages for look-alike names, very new or single-maintainer packages, install scripts, and advisories (`npm audit`). Reviewers (`qa`, and the Board for platform security-sensitive PRs) check the package list in the diff.
- No script tags from CDNs without a pinned version and Subresource Integrity. The platform's CSP allows only the origins that are needed (the backend, the ad network after consent).
- Art, audio, fonts and code snippets come only from sources with a known license, recorded in the repository (for example in `CREDITS.md`).
- A game build MUST NOT include any third-party script that the game's design does not list. In particular: no analytics, no ad SDK, and no remote code loading.

## Related documents
- [../operations/security-operations.md](../operations/security-operations.md) · [../../knowledge/company/policies/rules.md](../../knowledge/company/policies/rules.md) · [../decisions/ADR-009-approval-before-merge.md](../decisions/ADR-009-approval-before-merge.md)
