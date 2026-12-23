# Fixes — Overlord's Labyrinth (5DN1L Review v3 — 2026-12-20)

## English Summary
- **Statements (`statement_en.html.tpl`, `statement_fr.html.tpl`, 8 generated HTMLs)**:
  - Formatted `width` and `height` using `<var>` in Rules.
  - Moved `, ignoring thin walls` immediately after `≤ Range` in Simultaneous Attacks.
  - Updated `MSG` description to `in the viewer`, added `and cannot contain semicolons`, and formatted the turn output example using `<action>` instead of `<code>`.
- **Viewer (`Referee.java`)**:
  - Changed Neutral Pentagram color to warm gold (`0xfbbf24`) and tinted the rune sprite (`runeSprite.setTint(col)`) so Neutral, Red, and Blue Pentagrams are unmistakable in RPG Sprites mode.
  - Slightly reduced minion sprite size (`0.55 * cellSize`) and thickened the team-colored aura ring (`0.39 * cellSize`, `lineWidth = 5`) so team ownership is clearly visible even in non-fullscreen mode.
- **Referee Console & Game-End Messages (`Referee.java`)**:
  - Capitalized `Pentagram` and `Gems`, replaced `dmg` with `damage` and `pts` with `points`, and unified the duplicate `SUMMON ignored` message to `(Pentagram occupied)`.
- **Default AI (`config/Boss.java`, `config/level3/Boss.java`)**:
  - Added a 20% chance for minions to target a different unowned Pentagram to prevent mirror-match collision deadlocks on the central Pentagram.
- **Verification**: `14 / 14` JUnit 5 tests PASS (`0` failures).

## Résumé Français
- **Énoncés** : `<var>` sur `width`/`height`, déplacement de `, ignoring thin walls` après `≤ Range`, `in the viewer` + `cannot contain semicolons` sur `MSG`, exemple reformaté avec `<action>`.
- **Viewer** : teinte dorée (`0xfbbf24`) appliquée à la rune des Pentagrammes neutres pour les distinguer nettement du bleu en mode RPG Sprites ; sprites de serviteurs légèrement réduits et anneau d'équipe épaissi pour une lisibilité immédiate.
- **Messages console** : majuscules sur `Pentagram` et `Gems`, `damage`/`points` en toutes lettres, et unification du message `SUMMON ignored (Pentagram occupied)`.
- **IA par défaut** : 20 % de chance de cibler un autre Pentagramme non contrôlé pour éviter les blocages miroir au centre.
- **Vérification** : `14 / 14` tests JUnit 5 passants.
