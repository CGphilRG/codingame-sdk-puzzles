# Overlord's Labyrinth — 5DN1L Review v4 Fixes

## Summary of Implemented Changes

### 1. Viewer — Initial Demo (`demo.js`)
- **Issue**: The initial demo replay still displayed the previous Neutral Pentagram colors.
- **Fix**: Added `--export-demo` to `Main.java` and regenerated `src/main/resources/view/demo.js` using the updated `Referee.java` renderer (decisive League 3 match, `392 vs 200`), so the initial preview immediately reflects the new Neutral Pentagram colors and improved contrast.

### 2. Viewer — Neutral Pentagram Contrast
- **Issue**: Neutral Pentagrams (`0xfbbf24`) were distinct from Blue, but still blended somewhat with the board floor background.
- **Fix** (`src/main/java/com/codingame/game/Referee.java`):
  - Slightly dimmed floor tile sprites (`setAlpha(0.76)`) over the dark board background (`0x0b0e17`) so active elements stand out more clearly.
  - Added a dark backing circle (`0x0b0e17`, `fillAlpha = 0.74`, `lineWidth = 2`, `lineColor = 0x1e293b`) behind each Pentagram's aura and rune sprite.
  - Increased the Pentagram aura opacity (`fillAlpha` `0.26 -> 0.52`) and ring thickness (`lineWidth` `4 -> 5`) so Neutral, Red, and Blue Pentagrams are immediately legible against the grid.

### 3. Default AI — Anti-Stall & Tactical Target Assignment
- **Issue**: Wood 3, Wood 2, and Wood 1 default AIs could still stall when both players converged on the central Pentagram.
- **Fix** (`config/Boss.java`, `config/level1/Boss.java`, `config/level2/Boss.java`, `config/level3/Boss.java`):
  - **Persistent per-minion targets**: Each minion is assigned a persistent objective (capture a neutral Pentagram, capture an enemy Pentagram, defend a threatened allied Pentagram, or attack the enemy Sanctum) and continues pursuing it until it arrives or the target's ownership changes.
  - **Stall / blockage detection**: Tracks each minion's position turn-to-turn; if a minion fails to advance for `>= 2` consecutive turns due to blocking units, it automatically reconsiders and selects a different target.
  - **Decaying non-central Pentagram priority**: Starts with a `50%` probability (turns 1–20) of targeting a non-central neutral Pentagram, decaying linearly to `20%` by turn 50+, reducing early-game central deadlocks and adding tactical variety.

## Verification
- All 4 Boss AIs (`config/Boss.java`, `config/level1/Boss.java`, `config/level2/Boss.java`, `config/level3/Boss.java`) compiled cleanly with `javac`.
- `mvn -q -f pom-test.xml test`: **14/14 JUnit 5 tests PASS**.
- `Main --simulate`: 15/15 matches across Leagues 1–3 completed without errors.
- `demo.js` regenerated and verified with updated Neutral Pentagram colors and backing.
