# Suivi & Vérification Unitaire des Remarques 5DN1L — Captives Raid: Overlord

- **Dernière vérification** : `2026-12-16`
- **Suites de tests automatisés (`0` échec, `0` erreur)** :
  - **JUnit 5 (`cd captives-raid-overlord-sdk && mvn -f pom-test.xml test`)** : **8 / 8 tests passants** (`OverlordPuzzleTest` `3/3` + `Review5D1NLFixesTest` `5/5`, incluant les 18 cas/validateurs et la vérification `hindrance` `1`/`0`)
  - **Tests unitaires Python (`python3 -m unittest solutions/test_solutions.py -v`)** : **9 / 9 tests passants**

---

## Tableau récapitulatif des demandes appliquées depuis la revue 5DN1L

| # | Section | Demande appliquée | Résumé des modifications | Vérification | Statut |
|:-:|:---|:---|:---|:---|:---:|
| 1 | Global & Overview | `extract` → `escape`, titre standardisé **Captives Raid: Overlord**, renvoi vers la formule de score | Appliqué sur `statement_en.html` et `statement_fr.html`. | `Review5D1NLFixesTest` | [x] |
| 2 | Board | Renommer `2. Board`, déplacer LoS ici (sans `(zoneType = 1)`), déplacer River Tile en Section 6 | Section `2. Board` harmonisée avec la version Heroes. | `Review5D1NLFixesTest` | [x] |
| 3 | Units, Actions & Order of Events | Préciser la variabilité des tuiles/archétypes, liste formatée `4. Overlord Actions`, `hindrance = 1`, `7. Order of Events` (ordre soumis + actions inexécutables), `8. Viewer` | Structure et formulations alignées en EN et FR. | `Review5D1NLFixesTest` | [x] |
| 4 | Game Input & Code | 4 chiffres binaires N/E/S/O, `aliveModels` → `aliveUnits`, `slumbering` → `hindrance` (`1` = éveillé, `0` = endormi), séparer `activeEnemyCount` et `poiCount` | `RaidEngine.java`, `stub.txt`, `Solution.java`, `captives_raid_overlord.py` et énoncés mis à jour et testés. | `testBinaryFourBitExitsMaskProtocolAndRowMajorOrder` + `9/9` Python | [x] |

---

## Proposition de réponse à poster à 5DN1L (Captives Raid: Overlord)

> Thanks for the feedback on the Heroes side — I have also applied all matching improvements to **Captives Raid: Overlord**:
>
> - **Terminology & Structure:** Standardized the title to **Captives Raid: Overlord**, replaced `extract`/`extraction` with `escape`, linked the Overview objective to the score formula in *Victory Conditions*, renamed Section 2 to **Board** (moving LoS here and River Tiles to Section 6), and separated **Viewer** into its own section.
> - **Actions & Order of Events:** Reformatted **Overlord Actions** as a structured list with costs, clarified that commands execute in the order submitted, and replaced "invalid preconditions" with a clear explanation of unexecutable commands ignored without penalty.
> - **Game Input & Protocol:** Replaced `NESW bits` with the full North/East/South/West description, renamed `aliveModels` to `aliveUnits`, replaced `slumbering` with `hindrance` (`1` = awake/causes hindrance, `0` = slumbering), and separated the descriptions of `activeEnemyCount` and `poiCount`.

### Traduction française

> Merci pour vos retours sur la version Héros — j'ai également appliqué l'ensemble des améliorations correspondantes à **Captives Raid: Overlord** :
>
> - **Terminologie & structure :** titre harmonisé en **Captives Raid: Overlord**, remplacement de `extract`/`extraction` par `escape`, renvoi vers la formule de score dans *Conditions de Victoire*, Section 2 renommée **Board** (Ligne de Vue déplacée ici et Tuiles de Rivière en Section 6), et section **Viewer** dédiée.
> - **Actions & ordre des événements :** **Overlord Actions** reformaté en liste structurée avec coûts, précision que les commandes s'exécutent dans l'ordre soumis, et remplacement de « invalid preconditions » par une explication claire des commandes inexécutables ignorées sans pénalité.
> - **Entrées & protocole :** remplacement de `NESW bits` par la description complète Nord/Est/Sud/Ouest, renommage `aliveModels` → `aliveUnits`, remplacement de `slumbering` par `hindrance` (`1` = éveillé/gêne, `0` = endormi), et séparation des descriptions de `activeEnemyCount` et `poiCount`.
