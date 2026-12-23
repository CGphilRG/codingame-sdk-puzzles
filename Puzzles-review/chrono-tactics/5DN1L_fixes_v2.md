# Fixes — Chrono-Tactics (5DN1L Review v2 — 2026-12-20)

## English Summary
- **Statements (`statement_en.html.tpl`, `level2/welcome_en.html`, `stub.txt` x4)**:
  - Applied all wording improvements (removed `width×height`, simplified void/pillar descriptions, refined Simultaneous Movement and Tactical Push, replaced Chrono-Storm intro paragraph, added `Cooldown Tick` and `Tile Collapse` steps, moved `Unexecutable Actions` into a standalone section covering Wood 3/2/1 and duplicate/combined `BOMB`+`PUSH` syntax errors, renamed `Game Input & Output` to `Game Protocol`, reformatted Constraints one per line, removed `indestructible` from stubs and tooltips).
- **Referee & Viewer (`Referee.java`, `Player.java`)**:
  - Rejected trailing extra tokens after `BOMB`, `PUSH`, and `WAIT` consistently.
  - Added console log for out-of-bounds `PUSH` targets.
  - Replaced single explosion sprite with an 8-sprite pool so simultaneous `BOMB`s all display explosions.
  - Logged Chrono-Storm ring degradation before unit-destruction messages.
  - Displayed `MSG` text in each player's HUD panel and added dark backing panels behind top/bottom text instead of outlined text.
  - Restricted early mathematical-victory termination to Wood 3 only (fixing premature turn-81 endings in Wood 2/1 where squad elimination can still reverse the match).
- **Verification**: `17 / 17` JUnit 5 tests PASS (`0` failures).

## Résumé Français
- **Énoncés & Stubs** : toutes les reformulations v2 appliquées, ajout des étapes `Cooldown Tick` et `Tile Collapse`, section autonome `Unexecutable Actions`, renommage `Game Protocol`, contraintes une par ligne, retrait de `indestructible` dans les stubs et infobulles.
- **Arbitre & Viewer** : rejet cohérent des paramètres excédentaires sur `BOMB`/`PUSH`/`WAIT`, log console pour `PUSH` hors grille, pool de 8 sprites d'explosion, ordre corrigé des logs Chrono-Storm, affichage de `MSG` dans le HUD, panneaux sombres derrière les textes haut/bas, et limitation de l'arrêt mathématique anticipé à Bois 3 uniquement.
- **Vérification** : `17 / 17` tests JUnit 5 passants.
