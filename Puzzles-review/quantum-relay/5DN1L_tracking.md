# Suivi & Vérification Unitaires des Remarques 5DN1L — Quantum Relay

- **Dernière vérification** : `2026-11-27`
- **CodinGame** : Contribution [`Quantum Relay`](https://www.codingame.com/contribute/view/15864612ee375b7372711a629aff1930a46f01) (**v12**, Build **`1886`** `ready`, aperçu IDE : https://www.codingame.com/ide/demo/1605690daf156413f9393afba6e22199f0011bc)
- **Dépôt GitHub** : https://github.com/CGphilRG/codingame-quantum-relay (branche `main`, commit `7dfc28d` — tests locaux & `Boss.java` exclus)
- **Suite de tests automatisés** (`cd quantum-relay-sdk && mvn -q -f pom-test.xml test`) : **8 / 8 tests passants** (`0` échec, `0` erreur) + **15 / 15 simulations multi-ligues** (`QuantumFlowAI` `5-0` Wood 3, `5-0` Wood 2, `4-1` Wood 1)
  - [`../../../quantum-relay-sdk/pom-test.xml`](../../../quantum-relay-sdk/pom-test.xml) : POM local JUnit 5 / Surefire (exclu via `.git/info/exclude`)
  - [`Review5DN1LReplayRulesTest.java`](../../../quantum-relay-sdk/src/test/java/com/codingame/game/Review5DN1LReplayRulesTest.java) : **5 tests replay** via [`ReplayTestHarness.java`](../../../quantum-relay-sdk/src/test/java/com/codingame/game/ReplayTestHarness.java) (`MultiplayerGameRunner.simulate()`)
  - [`Review5DN1LStatementAndRepoAuditTest.java`](../../../quantum-relay-sdk/src/test/java/com/codingame/game/Review5DN1LStatementAndRepoAuditTest.java) : **2 tests d'audit** sur les 8 statements HTML, les `welcome_*.html`, [`../../../quantum-relay-sdk/config/stub.txt`](../../../quantum-relay-sdk/config/stub.txt) et `.gitignore`

---

## Tableau récapitulatif des demandes de 5DN1L (11 points)

| # | Section | Demande de 5DN1L | Périmètre | Résumé des modifications | Test unitaire & contexte replay vérifié | Statut / Avancement |
|:-:|:---|:---|:---|:---|:---|:---:|
| 1 | Turn Order (Movement) | Préciser que le déplacement se fait en ligne droite et que drones/Pulsars n'entrent jamais en collision | `statement_{en,fr}` | Précisé (`moves in a straight line`, `Drones, Pulsars, and Motherships never collide`). | `Review5DN1LStatementAndRepoAuditTest` & `Review5DN1LReplayRulesTest#test01` | [x] Terminé |
| 2 | Turn Order (Movement) | Clarifier si plusieurs drones (même équipe ou adverses) et/ou Pulsars peuvent occuper les mêmes coordonnées | `statement_{en,fr}` | Clarifié : plusieurs drones (même équipe ou adverses), Pulsars et Vaisseaux-Mères peuvent partager exactement les mêmes coordonnées `(x, y)`. | `Review5DN1LReplayRulesTest#test01_straightLineMovementNoCollisionAndCoordinateOverlap` | [x] Terminé |
| 3 | Turn Order (Links) | Clarifier que les faisceaux laser sont des segments rectilignes | `statement_{en,fr}` | Précisé (`straight-line outgoing laser beam` / *faisceau laser rectiligne*) et précisé l'exclusion des extrémités exactes partagées lors du test d'intersection. | `Review5DN1LStatementAndRepoAuditTest` & `Review5DN1LReplayRulesTest#test03` | [x] Terminé |
| 4 | Turn Order (Links) | Préciser la durée de vie d'un `LINK` (tour courant uniquement vs persistant) + repli auto-link | `statement_{en,fr}` | Clarifié : un `LINK`/`OVERCHARGE` ne s'applique **que pour le tour courant** ; règle exacte de repli automatique lorsque `LINK` est omis ajoutée explicitement. | `Review5DN1LReplayRulesTest#test01` & `test02_singleTurnLinkSharedFriendlyTargetAndAutoLink` | [x] Terminé |
| 5 | Turn Order (Links) | Clarifier si plusieurs drones alliés peuvent se relier à une même cible | `statement_{en,fr}` | Clarifié : oui, plusieurs drones alliés peuvent se relier au même drone (ou Vaisseau-Mère) en partageant l'unique bande passante sortante de ce relais cible, sans interférence entre alliés. | `Review5DN1LReplayRulesTest#test02_singleTurnLinkSharedFriendlyTargetAndAutoLink` | [x] Terminé |
| 6 | Quantum Beam Interference | Retirer les parenthèses et ajouter une virgule avant `"or"` dans `"Normal vs Normal (or Overcharged vs Overcharged)"` | `statement_{en,fr}` (`level3`) | Remplacé par `<b>Normal vs Normal, or Overcharged vs Overcharged:</b>` (et équivalent FR `<b>Normal contre Normal, ou Surchargé contre Surchargé :</b>`). | `Review5DN1LStatementAndRepoAuditTest#test5DN1LQuantumRelayStatementRequirements` | [x] Terminé |
| 7 | Quantum Beam Interference | Changer `"Overcharged beam retains 6 bandwidth"` en `"Overcharged beam's bandwidth is halved to 6"` | `statement_{en,fr}` (`level3`) | Formulation exacte appliquée EN/FR + cas multi-intersections documenté. | `Review5DN1LReplayRulesTest#test03` & `Review5DN1LStatementAndRepoAuditTest` | [x] Terminé |
| 8 | Energy Harvesting & Flow | Clarifier la récolte simultanée par deux équipes sur un même Pulsar, surtout quand `energy < demand0 + demand1` | `Referee.java`, `statement_{en,fr}` | Boucle de `resolveEnergyFlow()` refondue pour être 100 % symétrique : demande simultanée par équipe ; si `demand0 + demand1 > energy`, répartition proportionnelle `floor(energy * teamDemand / (demand0 + demand1))` (reste indivisible conservé dans le Pulsar, récompense `OVERCHARGE` 2:1 sans biais joueur 0). | `Review5DN1LReplayRulesTest#test04_symmetricSimultaneousHarvestingOnScarcePulsarAndOverchargeRatio` | [x] Terminé |
| 9 | Energy Harvesting & Flow | Clarifier les taux de régénération entre Pulsars (`3 to 5`) | `Pulsar.java`, `Referee.java`, `statement_{en,fr}` | Chaque Pulsar expose son `regenRate` (`2` à `6`, plafond `65` central / `60` autres) et bascule aux tours `21, 41, 61, 81`. | `Review5DN1LReplayRulesTest#test05_fluxShiftsAtTurns21_41_61_81AndWood1DynamicGameplay` | [x] Terminé |
| 10 | General Gameplay | Rééquilibrage pour dynamiser le mid/late-game (pulsars contestés, épuisement, redéploiement, interférences) | `Referee.java`, `Boss.java`, `Agent1/2.java`, `statement_{en,fr}` | Pulsars rééquilibrés (capacités `36/65`, `30/60`, `48/60`, paire médiane proche de la ligne médiane, espacement garanti `>= 420` px) + **Quantum Flux Shifts** instables aux tours `21, 41, 61, 81` (+10 énergie sur les Pulsars `regenRate >= 5`). | `Review5DN1LReplayRulesTest#test05` + simulations L1/L2/L3 + replay Hub `replay3.json` (4 flux shifts & interférences vérifiés) | [x] Terminé |
| 11 | Turn Input & Constraints | Inclure `regenRate` dans l'entrée de chaque tour + mettre à jour `stub.txt`, `Constraints` et bots | `Referee.java`, `stub.txt`, `Boss.java`, `Agent1/2.java`, statements | `regenRate` ajouté en 5e entier par Pulsar ; `stub.txt`, tous les `Boss.java`, `Agent1/2.java`, les 8 statements et les contraintes (`0 <= energy <= 65`, `2 <= regenRate <= 6`) mis à jour. | `Review5DN1LStatementAndRepoAuditTest` & `Review5DN1LReplayRulesTest#test05` | [x] Terminé |

---

## Proposition de réponse à poster à 5DN1L (Quantum Relay)

> Thanks again for the very helpful review and for play-testing Wood 1!
>
> Your gameplay impression was spot-on: with high initial Pulsar reservoirs and static regen, early/mid-game relay chains stayed mostly parked near each team's side without enough reason to contest the center or redeploy. To address both your rules questions and that gameplay feedback, I've updated both the game engine and the statement:
> - **Dynamic, Unstable Pulsars & Contested Midline (`Referee.java` / `Pulsar.java`)**:
>   - Tuned Pulsar energy reservoirs (`36/65` center, `30/60` contested midline pair, `48/60` flanks, guaranteed `>= 420` spacing) and moved the midline pair closer to the center axis so center control and cross-lane beam paths actually contest and intersect!
>   - Added **Quantum Flux Shifts** at the start of turns `21`, `41`, `61`, and `81`: regeneration rates (`regenRate` `2` to `6`) rotate symmetrically between Pulsar groups, and surging Pulsars (`regenRate >= 5`) receive a `+10` energy burst — making Pulsars genuinely unstable and forcing bots to monitor reserves and redeploy drones!
>   - Added **`regenRate`** to the per-turn Pulsar input line (`pulsarId px py energy regenRate`, with `stub.txt`, league bots, and Constraints `0 <= energy <= 65`, `2 <= regenRate <= 6` updated accordingly).
> - **Symmetric Simultaneous Harvesting (`resolveEnergyFlow`)**:
>   - When both teams harvest the same Pulsar simultaneously and `demand0 + demand1 > energy`, energy is now split proportionally (`floor(energy * teamDemand / (demand0 + demand1))`, indivisible remainder kept in the Pulsar), removing any first-player bias and rewarding `OVERCHARGE` 2:1 on scarce Pulsars.
> - **All Statement & Wording Clarifications**:
>   - Clarified straight-line movement, zero collisions (same/opposing drones, Pulsars, and Motherships can share coordinates), straight-line laser segments, single-turn `LINK` lifetime + auto-link fallback, shared target linking, and applied your exact phrasing updates under **Quantum Beam Interference** (`Normal vs Normal, or Overcharged vs Overcharged:` and `Overcharged beam's bandwidth is halved to 6`).
>
> Looking forward to hearing how the updated Wood 1 matches feel!

### Traduction française

> Merci encore pour cette revue très utile et pour avoir testé Wood 1 !
>
> Votre impression sur le déroulement du jeu était tout à fait juste : avec des réserves initiales de Pulsar élevées et une régénération fixe, les chaînes de relais du début et du milieu de partie restaient surtout positionnées près du territoire de chaque équipe, sans raison suffisante de contester le centre ou de redéployer les drones. Pour répondre à la fois à vos questions sur les règles et à vos remarques sur le gameplay, j'ai mis à jour le moteur du jeu et l'énoncé :
> - **Pulsars dynamiques et instables, et ligne médiane disputée (`Referee.java` / `Pulsar.java`)** :
>   - Les réserves d'énergie des Pulsars ont été ajustées (`36/65` au centre, `30/60` pour la paire contestée de la ligne médiane, `48/60` sur les flancs, avec un espacement garanti de `>= 420` px). La paire de la ligne médiane a été rapprochée de l'axe central afin que le contrôle du centre et les trajectoires des faisceaux entre les voies se disputent et se croisent réellement !
>   - Des **Quantum Flux Shifts** ont été ajoutés au début des tours `21`, `41`, `61` et `81` : les taux de régénération (`regenRate` de `2` à `6`) tournent symétriquement entre les groupes de Pulsars, et les Pulsars en hausse (`regenRate >= 5`) reçoivent une impulsion de `+10` énergie. Les Pulsars deviennent ainsi réellement instables, ce qui oblige les bots à surveiller leurs réserves et à redéployer leurs drones !
>   - `regenRate` a été ajouté à la ligne d'entrée de chaque Pulsar à chaque tour (`pulsarId px py energy regenRate` ; `stub.txt`, les bots des ligues et les contraintes `0 <= energy <= 65`, `2 <= regenRate <= 6` ont aussi été mis à jour).
> - **Récolte simultanée et équitable (`resolveEnergyFlow`)** :
>   - Lorsque les deux équipes récoltent simultanément sur le même Pulsar et que `demand0 + demand1 > energy`, l'énergie est maintenant répartie proportionnellement (`floor(energy * teamDemand / (demand0 + demand1))`, le reste indivisible demeurant dans le Pulsar). Cela élimine tout avantage lié à l'ordre des joueurs et récompense `OVERCHARGE` au ratio 2:1 sur les Pulsars à faible réserve.
> - **Toutes les clarifications de l'énoncé et de la formulation** :
>   - Le déplacement en ligne droite, l'absence de collisions (des drones alliés ou adverses, des Pulsars et des Vaisseaux-Mères peuvent partager les mêmes coordonnées), les segments laser rectilignes, la durée de `LINK` limitée à un tour et le repli automatique, la possibilité de partager une cible, ainsi que vos formulations exactes sous **Quantum Beam Interference** (`Normal vs Normal, or Overcharged vs Overcharged:` et `Overcharged beam's bandwidth is halved to 6`) ont été clarifiés.
>
> J'ai hâte de savoir ce que vous pensez du rythme des parties Wood 1 après ces changements !
