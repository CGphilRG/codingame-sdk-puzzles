# Overlord's Labyrinth — 5DN1L Review v5 Fixes

## Summary of Implemented Changes

### Wood 3 Default AI — Anti-Stalemate Improvement (`config/level1/Boss.java`)
- **Issue**: 5DN1L noted that the Wood 3 game could still stall after ~12 turns with neither side attacking the opponent (while Wood 2 and Wood 1 played out decisively with varied Pentagram targeting).
- **Fix**:
  - When a Wood 3 minion stalls for `>= 2` turns and enemy minions are present, it now actively targets the **nearest enemy minion** to engage in combat and break corridor deadlocks.
  - Wood 3 summoning now sorts controlled Pentagrams closest to the enemy Sanctum (matching Wood 2/1) and alternates between `HOUND` (faster flanker) and `GUARD` so units don't pile up behind the starting Sanctum.

## Verification
- `javac config/level1/Boss.java`: **OK**
- `mvn -q -f pom-test.xml test`: **14/14 JUnit 5 tests PASS**
