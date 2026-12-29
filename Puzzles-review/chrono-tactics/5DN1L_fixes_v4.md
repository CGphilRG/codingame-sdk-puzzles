# Chrono-Tactics — 5DN1L Review v4 Fixes

## Summary of Implemented Changes

### Tactical Push Statement Restructuring (EN & FR)
- **Confirmed interpretation**: Verified 5DN1L's exact description against `Referee.java`'s `resolvePushes()` and `resolveBombs()`:
  1. Target unit and destination coordinates `(tx + dx, ty + dy)` are captured during validation (`pushEffects.add(...)`).
  2. Pushes execute in pushing unit ID order (Player 0 then Player 1).
  3. If either the pushing unit (`!pusher.isAlive()`) or the target (`!target.isAlive()`) was eliminated earlier in Step 3, that push is cancelled; eliminated units also lose their Step 4 `BOMB`.
  4. Otherwise, the push acts on its stored target using its stored destination, even if the pusher or target has since moved.
- **Updated files**:
  - `config/statement_en.html.tpl` and `config/statement_fr.html.tpl`
  - All 8 expanded HTML files (`config/statement_{en,fr}.html`, `config/level{1,2,3}/statement_{en,fr}.html`)
  - Removed the separate special-case paragraph about adjacent mutual pushes and `2 -> 4` cooldowns.
- **Tests updated**:
  - `Review5DN1LStatementAndRepoAuditTest.java` updated to verify the new restructured wording.

## Verification
- `mvn -q -f pom-test.xml -Dtest=Review5DN1LStatementAndRepoAuditTest test`: **5/5 PASS** (HTML tags balanced, no `cell/cells` in EN statements, all new Tactical Push assertions green).
- No referee logic changed (`Review5DN1LReplayRulesTest`: 13/13 PASS from v3).
