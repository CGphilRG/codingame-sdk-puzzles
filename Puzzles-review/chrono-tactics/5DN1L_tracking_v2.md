# Suivi 5DN1L (Revue v2) — Chrono-Tactics (`2026-12-20`)

- **Tests JUnit 5 (`mvn -f pom-test.xml test`)** : **17 / 17 PASS** (`0` échec, `0` erreur).

## Réponse à poster à 5DN1L (EN)

> Thanks for the detailed second review and play-testing! All of your points have been addressed:
>
> - **Statement & Stubs:** Applied all wording edits across Rules, Simultaneous Movement, Tactical Push (clarified it uses the *pushing* unit's ID order), Chrono-Storm (noted that a tile can be hit by both `BOMB` and Chrono-Storm in the same turn), added explicit **Cooldown Tick** (at turn start; newly set cooldowns do not decrease the same turn) and **Tile Collapse** steps, moved **Unexecutable Actions** to a standalone section (covering Wood 3/2/1 and clarifying that duplicate commands or `BOMB` + `PUSH` on the same line are syntax errors), renamed to **Game Protocol**, reformatted **Constraints** one per line, and removed `indestructible` from stubs and tooltips.
> - **Referee bug fixes:**
>   - `BOMB` and `PUSH` now consistently reject extra parameters.
>   - Out-of-bounds `PUSH` targets now log a console message consistently.
>   - Chrono-Storm's ring degradation message now logs *before* any resulting unit-destruction messages.
>   - Removed premature early-end termination in Wood 2 and Wood 1 (it was an early mathematical-score check that ignored squad-elimination bonuses; it is now restricted to Wood 3 only).
> - **Viewer:** Added dark backing panels behind top/bottom text (removing the hard-to-read outline), rendered `MSG` in each player's HUD, and expanded the explosion FX pool so simultaneous bombs all display explosions.

## Traduction française

> Merci pour cette deuxième revue détaillée et vos tests ! Tous vos points ont été corrigés :
>
> - **Énoncé & Stubs :** toutes les reformulations appliquées sur Rules, Simultaneous Movement, Tactical Push (précisé qu'il s'agit de l'ID de l'unité qui *pousse*), Chrono-Storm (une case peut être touchée par `BOMB` et Chrono-Storm au même tour), ajout des étapes **Cooldown Tick** (en début de tour ; un cooldown nouvellement posé ne diminue pas le même tour) et **Tile Collapse**, section autonome **Unexecutable Actions**, renommage en **Game Protocol**, contraintes une par ligne, et retrait de `indestructible` dans les stubs et infobulles.
> - **Corrections arbitre :** rejet cohérent des arguments en trop sur `BOMB`/`PUSH`, log console pour les `PUSH` hors grille, message Chrono-Storm affiché avant la destruction des unités, et suppression de la fin anticipée en Bois 2/1 (qui ignorait les bonus d'élimination ; désormais limitée à Bois 3).
> - **Viewer :** bandeaux sombres derrière les textes haut/bas, affichage de `MSG` dans le HUD, et pool d'explosions pour afficher toutes les bombes simultanées.
