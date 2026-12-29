# Chrono-Tactics — 5DN1L Review v3 Fixes

## Summary of Implemented Changes

### 1. Wood 3 Early-End Rule (`Referee.java`)
- **Issue**: No early-termination rule was documented for Wood 3, yet Wood 3 still ran a mathematical-victory early-end check.
- **Fix**: Removed the `if (leagueLevel == 1)` mathematical early-end block from `checkEarlyEnd(int turn)`. All 3 leagues now run the full 120 turns unless one squad is completely eliminated.

### 2. Tactical Push & Elimination Interaction (`Referee.java` + Statements EN/FR)
- **Fixes**:
  - Statement wording updated: `"same turn:"` → `"same turn."` and `"Because all pushes are validated before effects are applied, if"` → `"If"`.
  - In `resolvePushes()`, added `!pusher.isAlive()` check alongside `!target.isAlive()`:
    - A surviving unit's validated `PUSH` still executes even if an earlier push displaced or stunned it (stun only increases cooldown by 2).
    - If a unit is eliminated during Step 3 before its own `PUSH` executes, that `PUSH` is cancelled.
    - Any unit eliminated during Step 3 also has its Step 4 `BOMB` cancelled.
  - Documented these exact rules clearly in both EN and FR statement templates and regenerated all 8 expanded HTML files.

### 3. Chrono-Storm Ring Collapse Formula (Statements EN/FR)
- Simplified `<var>k</var> = min(<var>width</var>, <var>height</var>) / 2 - 2` → `<var>k</var> = <var>height</var> / 2 - 2` since `width >= height` is guaranteed.

### 4. Beacon Capture & Scoring (Statements EN/FR)
- Prepended `"At the end of each turn, "` (EN) / `"À la fin de chaque tour, "` (FR) before beacon capture description to clarify ownership transfers are evaluated at the end of each turn.

### 5. Unexecutable Actions (Statements EN/FR)
- Split the intro into two paragraphs, removed parentheses/brackets, and updated `"duplicate commands or both BOMB and PUSH"` → `"multiple movement commands or multiple special actions"`.

### 6. Source Code Section (Statements EN/FR)
- Updated `"The referee, viewer, and starter bots source code"` → `"The referee and viewer source code"` (matching the GitHub repo contents).

### 7. Viewer & Demo Replay (`Referee.java`, `Main.java`, `demo.js`)
- Widened the Chrono-Storm status banner box from `660px` to `860px` (`x = 960 - 430`) so `"CHRONO-STORM COMPLETE (INNER SANCTUARY SAFE)"` fits comfortably inside the box.
- Added `--export-demo` to `Main.java` and regenerated `src/main/resources/view/demo.js` (plus synced `codingame-sdk-puzzles-hub/replays/chrono-tactics/`) with the updated Lato fonts and widened banner box.

### 8. Console Log Formatting (`Referee.java`)
- Removed `GameManager.formatErrorMessage(...)` from `"MOVE out of bounds ignored."` so it is no longer shown in red.
- Removed `GameManager.formatSuccessMessage(...)` from `"Chrono-Storm degrades outer ring (depth k=...)!"` so it is no longer shown in green.

### 9. Default Boss AIs — Anti-Deadlock (`config/Boss.java`, `config/level1..3/Boss.java`)
- Fixed Wood 3 Boss target selection (`b[2] == -1` → `b[2] != 0`) so Wood 3 units keep contesting opponent beacons after neutral beacons are captured.
- Added per-unit stall detection (`lastPos`, `stallTurns`) and a 2-turn detour mechanism (`detourTarget`, `detourTtl`) across all 4 Boss AIs so collided or swapping units sidestep to another unowned beacon or walkable adjacent tile and break movement deadlocks.

## Verification
- **JUnit 5**: `18/18` tests PASS (`13/13` in `Review5DN1LReplayRulesTest` + `5/5` in `Review5DN1LStatementAndRepoAuditTest`, including new `test13_review3Wood3NoEarlyEndAndPushBombConsoleRules`).
- **Boss AIs**: All 4 `Boss.java` files compiled cleanly with `javac`; 15/15 Boss vs Boss mirror matches across Leagues 1–3 completed without stalls.
- **Statements**: All 8 expanded EN/FR HTML files verified for balanced HTML tags and consistent `tile/tiles` terminology.
