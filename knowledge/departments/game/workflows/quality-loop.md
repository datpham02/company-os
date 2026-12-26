# Workflow: Game Quality Loop

- **ID:** `game-quality-loop` · **Status:** `PROPOSED` (2026-12-26) · **Owner:** Board Operator, until a role is named · **Board gate:** yes, through [code-review-and-merge.md](../../../company/workflows/code-review-and-merge.md)
- **Extends:** [code-review-and-merge.md](../../../company/workflows/code-review-and-merge.md) and [asset-production.md](asset-production.md). It adds checks; it replaces no review or approval.
- **Origin:** lessons from Tide Merge (164 PRs, 2026-12-02 to 2026-12-25).

Agents cannot read this repository at run time. Whoever writes a Task pastes the parts it needs into the description.

## Trigger
A Task changes gameplay, physics, a screen or a visual effect; or a build is about to go to the Board.

## Required inputs
The PR head commit; the project's test command and play scripts; the Task's acceptance criteria.

## Actors
| Role | Part |
|---|---|
| Implementer (`gameplay-programmer`, `game-artist`) | Tests, real-game pictures, UI checklist |
| `qa` | Independent review with the exact allowed commands |
| Board Operator | Automatic play, final self-check, asks the Board |

## Steps
1. **Automatic play.** After a change to gameplay, physics or effects that run during play, and before every build for the Board, a script plays the real game quickly:
   - at least 6 runs of about one minute, with different random seeds;
   - it fails when a piece leaves the play area, a position is not finite, a script error appears, or the game cannot return to the menu;
   - it opens every level at least once;
   - before a build it also taps random buttons, loads damaged save files, sends the game to the background, and uses the smallest, the longest and a tablet screen size.

   A passing unit-test suite does not replace this step. On Tide Merge the screen shake threw creatures out of the pool; 1199 tests passed and the play script found it in 6 of 6 runs.
2. **UI checklist.** For every changed screen, check the whole screen and not only the changed part:
   - text is in proportion to its plate and stays off the rim (default gap 8 px at 1080 x 1920);
   - nothing touches, overlaps or is cut, with the longest text and every state (locked, owned, cannot afford, empty);
   - groups are balanced and centred, and nothing is crowded;
   - cards in one row share one text size and one layout;
   - colours are bright enough to read on every background the player can choose;
   - a short notice floats and fades; it takes no layout space and blocks no touch;
   - effects stay inside the play area.
3. **One fault, one general test.** When the Board or a check finds a visual fault, the fix includes a test over every item, state and screen that could have the same fault, not only the reported one. The author shows that the test fails on the old code. A project adds its own Board feedback to its checklist in its `AGENTS.md`.
4. **Pictures for approval.** Pictures and clips come from the real game at its real size, with before and after. A close-up is cropped, never enlarged from a smaller window. The Operator looks at them at the size the Board will see before sending them.
5. **Two rounds, then change the method.** When the Board rejects the look of the same thing twice, stop refining. Show the Board one or two other methods with a small sample of each. This applies the iteration budget of [asset-production.md](asset-production.md) step 1 to Board rejections too. On Tide Merge hand-drawn vector creatures took 7 rounds before the method changed.
6. **Phone test.** Offer the Board a build after each finished batch of player-visible work, and before the next batch starts. Send it with the checklist below. The Board decides when a build is made.

## Phone checklist (about five minutes)
1. Install over the previous version: coins, stars and best score are still there.
2. Play one endless game to the end. Is it smooth, does each drop land where you tap?
3. Play one level with tilt, if the game has it.
4. Listen: music, merge and button sounds. Feel the vibration.
5. Open every main screen once. Is anything cut by the notch or the bottom bar?
6. Leave the app during play and come back: the game waits on Pause.
7. Watch one test ad and get its reward, if the build has ads.

## Expected outputs
Play-script result with the commit it ran on; pictures; a list of what was not checked.

## Approval requirements
None of its own. The Board still approves every merge (ADR-009).

## Failure cases
| Failure | Response |
|---|---|
| The project has no play script | Say `automatic play: UNVERIFIED` in the approval request, and open a Task to add one to the game repository |
| The play script finds a fault | The Task returns to its author with the seed or the log |
| A check needs a real phone (tilt, sound, vibration, speed, real ads) | `UNVERIFIED` until the Board's phone test |

## Related
[../README.md](../README.md) · [asset-production.md](asset-production.md) · [../../../company/standards/task-contract.md](../../../company/standards/task-contract.md)
