# Overlord's Labyrinth — kozuechan Review Tracking

## Issue Reported
Untrusted player commands should not be passed to `gameManager.addToGameSummary` or `player.deactivate`. Sending `b"\x80" * 9999 + b"\n"` crashed the referee.

## Fix Applied
- **Overlord's Labyrinth** (`overlords-labyrinth-sdk/src/main/java/com/codingame/game/Referee.java` — deployed on CodinGame v22, GitHub `1cac7d6`):
  - Removed all raw player input (`trimmed` / `line`) from `failInvalidCommand`, `gameManager.addToGameSummary`, and `player.deactivate`.
  - Added a max command-line length guard (`> 4096` chars) before splitting.
  - Sanitized `MSG` text to printable ASCII (`[^\x20-\x7E]`) before truncating to 28 chars.
  - Verified with kozuechan's exact `b"\x80" * 9999 + b"\n"` reproducer (`Scores: {0=-1, 1=0}`, `FailCause: null`) and `14/14` JUnit 5 tests PASS.
- **Propagated to all 7 other puzzles** (compiled & all JUnit 5 suites PASS):
  - `chrono-tactics-sdk`
  - `proving-grounds-nerdna-sdk`
  - `corsairs-maelstrom-sdk`
  - `quantum-relay-sdk`
  - `ultima-dungeon-delver-sdk`
  - `ironblood-overlord-series/captives-raid-heroes-sdk`
  - `ironblood-overlord-series/captives-raid-overlord-sdk`

## Response to kozuechan (English)
> Thanks for catching that! I removed raw player input from `addToGameSummary` and `deactivate`, added a max line-length guard, and sanitized `MSG` text to printable ASCII. Tested with your `b"\x80" * 9999` reproducer and the referee now handles it cleanly without crashing.

## Réponse à kozuechan (Français)
> Merci pour le signalement ! J'ai supprimé les entrées brutes des joueurs de `addToGameSummary` et `deactivate`, ajouté une limite de longueur de ligne et nettoyé le texte de `MSG` en ASCII imprimable. Testé avec ton reproducteur `b"\x80" * 9999`, le referee gère désormais le cas proprement sans planter.
