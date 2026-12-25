# Overlord's Labyrinth — 5DN1L Review v6 Fixes

## Summary of Implemented Changes

### Wood 3 Default AI — Corridor Deadlock Fix (`config/level1/Boss.java`)
- **Issue**: On replay `951807796`, the Wood 3 game could still stall after ~12 turns. Local 20-seed mirror testing reproduced the exact issue (`4/20` seeds stuck at `200 vs 200`): when `stalled >= 2`, the previous Wood 3 boss deterministically locked onto the nearest enemy minion, bypassing `avoidPrevious` and repeatedly targeting the same blocked tile across a narrow corridor. It also attempted to summon on occupied Pentagrams.
- **Fix**:
  - Removed the deterministic nearest-enemy lock when stalled; stalled minions (`>= 2` turns without moving) now pick a **different** objective from their previous target, choosing among non-central neutral Pentagrams, enemy Pentagrams, enemy minions, the enemy Sanctum, and random flanking waypoints to escape jammed corridors.
  - Added an occupancy check before `SUMMON` so the Wood 3 boss only summons on free controlled Pentagrams.

## Verification
- 20-seed Wood 3 mirror benchmark (`RunW3Diag`): **0/20 stalls, 0/20 draws** (previously `4/20` stuck at `200 vs 200`; all 4 previously stuck seeds now finish decisively with Sanctum destruction or high-scoring combat).
