# Fixes — Proving Grounds of Nerdna (5DN1L Review v2 — 2026-12-20)

## English Summary
- **Statements (`statement_en.html.tpl`, 4 generated EN HTMLs)**:
  - Changed `rotational` to `rotationally` and pillar text to `Impassable and indestructible dungeon pillar`.
  - Moved Relic Chest spawning rules before `Hero Classes`.
  - Split `Hero Classes & Abilities` into two clean sections: **Hero Classes** and **Hero Abilities** (matching the requested sublist layout, keeping `+10` in the Undead Guardians step).
  - Updated `Cooldown Tick & Simultaneous Movement` collision wording, replaced `hit points` with `points awarded`, refined `Undead Guardians & Relic Chests` wording (`during the turn`, `All`, `deal their`, `standing on or first moving onto`), changed `an` to `the` in `SLASH`, and updated `Constraints` (`Every player starts with ...`, `relicCount always starts at 5.`).
- **Viewer & Console (`Referee.java`)**:
  - Replaced single `fxFireball`, `fxHeal`, and `fxSlash` sprites with multi-sprite pools using `Curve.IMMEDIATE`, fixing both missing dual fireballs and the flying-slash tween artifact.
  - Added console summary messages for scoring combat/heal events (`SLASH`, `FIREBALL`, hero eliminations, `HEAL`) and ignored unexecutable abilities.
- **Verification**: `11 / 11` JUnit 5 tests PASS (`0` failures).

## Résumé Français
- **Énoncés** : `rotationally`, reformulation du pilier, déplacement des règles d'apparition des coffres avant `Hero Classes`, séparation en **Hero Classes** et **Hero Abilities**, ajustements de *Turn Resolution Order*, *SLASH* et *Constraints*.
- **Viewer & Console** : pools dédiés pour `fxFireball`, `fxHeal` et `fxSlash` avec `Curve.IMMEDIATE` (corrigeant les doubles boules de feu et les slashs traversant la grille), et ajout des logs console pour les événements de score (`SLASH`, `FIREBALL`, éliminations, `HEAL`) et commandes ignorées.
- **Vérification** : `11 / 11` tests JUnit 5 passants.
