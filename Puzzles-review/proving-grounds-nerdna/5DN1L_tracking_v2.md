# Suivi 5DN1L (Revue v2) — Proving Grounds of Nerdna (`2026-12-20`)

- **Tests JUnit 5 (`mvn -f pom-test.xml test`)** : **11 / 11 PASS** (`0` échec, `0` erreur).

## Réponse à poster à 5DN1L (EN)

> Thanks again for the detailed review and replay checks!
>
> - **Statement:** Changed `rotational` to `rotationally`, updated the pillar description, moved Relic Chest spawn rules before **Hero Classes**, split the class/ability section into separate **Hero Classes** and **Hero Abilities** lists as suggested, applied all wording edits in **Turn Resolution Order** and **Output for One Game Turn** (`SLASH`), and updated **Constraints** for all three divisions.
> - **Viewer FX fixes:** Replaced single shared FX sprites with sprite pools positioned immediately (without tweening), fixing both the missing second `FIREBALL` effect and the slash animation flying across the grid.
> - **Console messages:** Added console messages for combat/healing scoring events (`SLASH`, `FIREBALL`, hero eliminations, `HEAL`) as well as ignored unexecutable commands.
> - **Combat-before-chest confirmation:** Confirmed — a hero eliminated during combat before chest collection receives no relic points (only living heroes can collect chests).
> - **Grid & map variety:** For now, keeping the `11×11` grid, `5` Relic Chests, and fixed starting positions keeps the puzzle focused and balanced; variable layouts may be considered in a future iteration.

## Traduction française

> Merci encore pour cette revue détaillée et vos vérifications sur les replays !
>
> - **Énoncé :** `rotationally`, reformulation du pilier, déplacement des règles d'apparition des coffres avant **Hero Classes**, séparation en **Hero Classes** et **Hero Abilities**, application de toutes les retouches dans **Turn Resolution Order**, **SLASH** et **Constraints** sur les 3 ligues.
> - **Correctifs Viewer FX :** remplacement des sprites FX uniques par des pools positionnés instantanément, corrigeant à la fois l'absence de la 2e boule de feu et l'animation de slash traversant la grille.
> - **Messages console :** ajout des messages console pour les événements de score (`SLASH`, `FIREBALL`, éliminations, `HEAL`) ainsi que les commandes inexécutables ignorées.
> - **Confirmation combat avant coffre :** confirmé — un héros éliminé pendant la phase de combat ne reçoit aucun point de relique (seuls les héros vivants collectent les coffres).
> - **Variété de carte :** pour l'instant, la grille `11×11`, les `5` coffres et les positions de départ fixes sont conservés pour l'équilibre et la lisibilité ; des variantes pourront être envisagées ultérieurement.
