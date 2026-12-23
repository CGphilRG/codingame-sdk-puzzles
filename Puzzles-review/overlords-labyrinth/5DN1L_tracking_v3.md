# Suivi 5DN1L (Revue v3) — Overlord's Labyrinth (`2026-12-20`)

- **Tests JUnit 5 (`mvn -f pom-test.xml test`)** : **14 / 14 PASS** (`0` échec, `0` erreur).

## Réponse à poster à 5DN1L (EN)

> Thanks again for the thorough follow-up! All points from this review have been applied:
>
> - **Statement:** Formatted `width` and `height` with `<var>`, moved `, ignoring thin walls` right after `≤ Range`, updated `MSG` to say `in the viewer` and `cannot contain semicolons`, and reformatted the output example using `<action>`.
> - **Sanctum overkill score:** Confirmed — when multiple minions attack the enemy Sanctum on the same turn, the score awarded is always `2 × sum(ATK)` with no cap based on remaining HP.
> - **Viewer:** Neutral Pentagrams now use a warm gold tint on both the aura and rune sprite so they are clearly distinct from Blue in RPG Sprites mode, and minion sprites are slightly smaller with a thicker team ring so team colour stays visible even outside fullscreen.
> - **Console & end messages:** Capitalised `Pentagram` and `Gems`, changed `dmg` to `damage` and `pts` to `points`, and unified the `SUMMON ignored` message to `(Pentagram occupied)`. The referee is consistent with the statement (all `ACTIVATE` movements resolve before `SUMMON` placement; the two messages came from an early pre-check vs post-movement check).
> - **Default AI:** Added a 20% chance for minions to target a different unowned Pentagram so mirror matches no longer stall on the central tile.

## Traduction française

> Merci encore pour ce suivi ! Tous les points de cette revue ont été appliqués :
>
> - **Énoncé :** formatage de `width` et `height` avec `<var>`, déplacement de `, ignoring thin walls` juste après `≤ Range`, mise à jour de `MSG` (`in the viewer`, `cannot contain semicolons`) et reformatage de l'exemple avec `<action>`.
> - **Score sur le Sanctuaire :** confirmé — lorsque plusieurs serviteurs attaquent le Sanctuaire adverse au même tour, le score attribué vaut toujours `2 × somme(ATK)`, sans plafond lié aux PV restants.
> - **Viewer :** les Pentagrammes neutres utilisent désormais une teinte dorée sur l'aura et la rune pour se distinguer nettement du bleu en mode RPG Sprites, et les serviteurs sont légèrement réduits avec un anneau d'équipe plus épais pour rester lisibles hors plein écran.
> - **Messages console & fin de partie :** majuscules sur `Pentagram` et `Gems`, `damage` et `points` en toutes lettres, et unification du message `SUMMON ignored (Pentagram occupied)`. L'arbitre est bien cohérent avec l'énoncé (tous les `ACTIVATE` se résolvent avant le placement des `SUMMON`).
> - **IA par défaut :** ajout de 20 % de chance de cibler un autre Pentagramme non contrôlé afin d'éviter les blocages miroir au centre.
