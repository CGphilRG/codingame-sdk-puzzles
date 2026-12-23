# Suivi & Vérification Unitaire des Remarques 5DN1L — Captives Raid: Heroes

- **Dernière vérification** : `2026-12-16`
- **Suites de tests automatisés (`0` échec, `0` erreur)** :
  - **JUnit 5 (`cd captives-raid-heroes-sdk && mvn -f pom-test.xml test`)** : **9 / 9 tests passants** (`HeroesPuzzleTest` `4/4` + `Review5D1NLFixesTest` `5/5`, incluant les 18 cas/validateurs et la vérification `hindrance` `1`/`0`)
  - **Tests unitaires Python (`python3 -m unittest solutions/test_solutions.py -v`)** : **9 / 9 tests passants**

---

## Tableau récapitulatif des demandes de 5DN1L

| # | Section | Demande de 5DN1L | Résumé des modifications | Vérification | Statut |
|:-:|:---|:---|:---|:---|:---:|
| 1 | Global & Overview | `extract` → `escape`, `wt` → `weight`, titre standardisé **Captives Raid: Heroes**, renvoi vers la formule de score | Appliqué sur `statement_en.html` et `statement_fr.html`. | `Review5D1NLFixesTest` | [x] |
| 2 | Board | Renommer `2. Board`, retirer la phrase River Tile, déplacer LoS ici et retirer `(zoneType = 1)` | Section `2. Board` épurée avec tableau des zones et règle LoS. | `Review5D1NLFixesTest` | [x] |
| 3 | Units & Characteristics | Archétypes variables en intro, `Melee / Ranged Tier`, `Max Weight`, séparer `Skill` / `Starter Item`, clarifier objets de départ + poids actuel / encombrement | Tableau mis à jour ; clarification explicite que le bonus de l'objet de départ est inclus dans le rang initial, que son poids compte dans le poids actuel, et que le seuil de malus commence à `maxWeight - 2` (`Captive` = poids `3`). | `Review5D1NLFixesTest` | [x] |
| 4 | Sections 4–9 | Restructurer en `4. Hero Actions`, `5. Gems & Combat` (tableau combat), `6. Chests` (tableau butin + visibilité), `7. Overlord Units and Economy` (tableau unités + River), `8. Order of Events` (ordre soumis + actions inexécutables), `9. Viewer` | Plan exact en 9 sections appliqué en EN et FR ; `MANIP` confirme aussi le ramassage d'un objet lâché au sol. | `Review5D1NLFixesTest` | [x] |
| 5 | Game Input & Code | 4 chiffres binaires N/E/S/O, `aliveModels` → `aliveUnits`, `slumbering` → `hindrance` (`1` = éveillé, `0` = endormi), séparer `activeEnemyCount` et `poiCount` | `RaidEngine.java`, `stub.txt`, `Solution.java`, `captives_raid_heroes.py` et énoncés mis à jour et testés. | `testBinaryFourBitExitsMaskProtocolAndRowMajorOrder` + `9/9` Python | [x] |

---

## Proposition de réponse à poster à 5DN1L (Captives Raid: Heroes)

> Thanks for the detailed restructuring suggestions. I have updated **Captives Raid: Heroes** accordingly:
>
> - **Terminology & Title:** Standardized the title to **Captives Raid: Heroes**, replaced `extract`/`extraction` with `escape`, and replaced `wt` with `weight`.
> - **Board & Units:** Renamed Section 2 to **Board** (moving LoS here and River Tiles to Section 7), clarified that Hero archetypes vary across test cases, split `Skill` and `Starter Item` into separate columns, renamed `Max Carry` to `Max Weight`, and added `Tier` to `Melee / Ranged Tier`.
> - **Starter Items & Weight:** Clarified that each starter item's combat bonus is already included in the Hero's starting tier, its weight counts toward the Hero's **current weight**, and it can be dropped via `DROP` to free capacity. Also clarified that `maxWeight - 2` is the *encumbrance penalty threshold* (not starting weight), with the penalty and Captive weight (`3`) written as two separate sentences.
> - **Restructured Sections 4–9:** Reorganized into **4. Hero Actions** (formatted list with explicit `MOVE` costs), **5. Gems & Combat** (stamina pool, exertion limits, and 3-tier combat table), **6. Chests** (loot table; loot is determined by the scenario seed, applied immediately, and shown in the viewer HUD and turn summary), **7. Overlord Units and Economy** (unit table + River Tiles & dredging), **8. Order of Events** (clarified that commands execute in the order submitted, and replaced "invalid preconditions" with a clear explanation of unexecutable commands ignored without penalty), and **9. Viewer**. Note: `MANIP` can also pick up a ground item previously dropped in that zone.
> - **Game Input & Protocol:** Replaced `NESW bits` with the full North/East/South/West description, renamed `aliveModels` to `aliveUnits`, replaced `slumbering` with `hindrance` (`1` = awake/causes hindrance, `0` = slumbering), and separated the descriptions of `activeEnemyCount` and `poiCount`.

### Traduction française

> Merci pour ces suggestions de restructuration détaillées. **Captives Raid: Heroes** a été mis à jour en conséquence :
>
> - **Terminologie & titre :** titre harmonisé en **Captives Raid: Heroes**, remplacement de `extract`/`extraction` par `escape` et de `wt` par `weight`.
> - **Plateau & unités :** Section 2 renommée **Board** (Ligne de Vue déplacée ici et Tuiles de Rivière déplacées en Section 7), précision sur la variation des archétypes de Héros selon les cas de test, séparation des colonnes `Skill` et `Starter Item`, renommage `Max Carry` → `Max Weight` et ajout de `Tier` à `Melee / Ranged Tier`.
> - **Objets de départ & poids :** précision que le bonus de l'objet de départ est déjà inclus dans le rang initial du Héros, que son poids compte dans le **poids actuel**, et qu'il peut être lâché via `DROP` pour libérer de la capacité. Il est également précisé que `maxWeight - 2` est le *seuil de malus d'encombrement* (et non le poids initial), avec le malus et le poids de la Captive (`3`) formulés en deux points distincts.
> - **Sections 4 à 9 restructurées :** réorganisation en **4. Hero Actions** (liste formatée avec coûts `MOVE` explicites), **5. Gems & Combat** (réserve de gemmes, limites d'effort et tableau de combat), **6. Chests** (tableau de butin ; l'objet dépend de la graine, s'applique immédiatement et apparaît dans le HUD et le résumé de tour), **7. Overlord Units and Economy** (tableau des unités + Tuiles de Rivière et dragage), **8. Order of Events** (exécution dans l'ordre soumis et explication claire des commandes inexécutables ignorées sans pénalité), et **9. Viewer**. Note : `MANIP` permet aussi de ramasser un objet précédemment lâché au sol dans la zone.
> - **Entrées & protocole :** remplacement de `NESW bits` par la description complète Nord/Est/Sud/Ouest, renommage `aliveModels` → `aliveUnits`, remplacement de `slumbering` par `hindrance` (`1` = éveillé/gêne, `0` = endormi), et séparation des descriptions de `activeEnemyCount` et `poiCount`.
