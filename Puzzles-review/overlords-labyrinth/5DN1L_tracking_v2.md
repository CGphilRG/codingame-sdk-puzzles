# Suivi & Vérification Unitaire des Remarques 5DN1L (Revue v2) — Overlord's Labyrinth

- **Dernière vérification** : `2026-12-12` (Revue v2 implémentée, vérifiée localement et déployée)
- **CodinGame** : Contribution [`Overlord's Labyrinth`](https://www.codingame.com/contribute/view/1586818a88014df499301a39a4dbd615c75dfe) (**v16**, Build **`2872`** `ready`, aperçu IDE : https://www.codingame.com/ide/demo/16105570ef908dcb3ae623448e63b2335067810)
- **Dépôt GitHub** : https://github.com/CGphilRG/codingame-overlords-labyrinth (branche `main`, commit `a167856` — `Boss.java`, `bot.py` & tests locaux JUnit 5 exclus)
- **Suites de tests automatisés (`2026-12-12`)** (`cd overlords-labyrinth-sdk && mvn -f pom-test.xml test`) :
  - **JUnit 5 ([`Review5DN1LReplayRulesTest.java`](../../../overlords-labyrinth-sdk/src/local-test/java/com/codingame/game/Review5DN1LReplayRulesTest.java) + [`Review5DN1LStatementAndRepoAuditTest.java`](../../../overlords-labyrinth-sdk/src/local-test/java/com/codingame/game/Review5DN1LStatementAndRepoAuditTest.java))** : **14 / 14 tests passants** (`0` échec, `0` erreur), incluant les nouvelles règles v2 (tailles variables & symétrie sur 30 seeds, annulation collisions/swaps, interdiction d'activation au tour d'invocation, commandes ignorées sans coût en Gemmes/quota en Bois 1, scores en entrée, commande `MSG`, 9 matchs miroir `python3 bot.py` sur 3 ligues) et l'audit des 8 HTML / 4 `stub.txt`
  - **Simulations Java (`Main --simulate`)** : **15 / 15 simulations passantes** sur les 3 ligues (`0` erreur)

---

## Tableau récapitulatif des demandes de 5DN1L — Revue v2 (`2026-12-12`)

| # | Section | Demande de 5DN1L (v2) | Périmètre | Résumé des modifications | Vérification | Statut |
|:-:|:---|:---|:---|:---|:---|:---:|
| 1 | Rules & Maps | Remplacer le paragraphe d'intro par 3 paragraphes + tailles variables & placement équitable des Pentagrammes | `Referee.java`, statements EN/FR | Tailles impaires dynamiques (`9×9` à `13×13`) avec symétrie rotationnelle 180°, Sanctuaires en `(1, height/2)` / `(width-2, height/2)` (`40` PV) et `5` Pentagrammes placés équitablement (distances BFS identiques). | `variableLabyrinthSizesAreSymmetricConnectedAndFairAcrossSeeds` (30 seeds) + audit HTML | [x] |
| 2 | Energy Gems & Minion Legions | Retirer `(and Player 0 before Player 1)`, scinder les paragraphes, wording `SUMMON` / `ACTIVATE`, interdiction d'activer le tour d'invocation, annulation collisions/swaps/occupés | `Referee.java`, statements EN/FR | Résolution simultanée des deux joueurs ; `summonedThisTurn` empêche l'activation le même tour ; mouvements simultanés avec annulation par point fixe des collisions, swaps et cases occupées. | `summonedMinionCannotBeActivatedSameTurn` + `simultaneousMoveCollisionsAndSwapsAreCancelled` | [x] |
| 3 | Turn Resolution Order & Scoring | Renommer la section, ajouter l'étape 1, clarifier Pentagram Capture, `and ignoring thin walls` (Bois 3), attaques simultanées avant retrait, `Overlord`, `per turn` | Statements EN/FR (`level{1,2,3}`) | Structure et formulations exactes appliquées dans les 8 HTML EN et FR. | `Review5DN1LStatementAndRepoAuditTest` | [x] |
| 4 | Invalid & Unexecutable & Defeat | `the score becomes -1`, retirer `WRAITH in Wood 3` en Bois 2/1, préciser 0 Gemme / 0 activation consommés ; retirer 1er point de Defeat Conditions | `Referee.java`, statements EN/FR | Règle vérifiée en Bois 1 (`ACTIVATE` invalide ignoré puis double-activation réussie) et documentée ; Defeat Condition redondante supprimée. | `ignoredCommandsConsumeNeitherGemsNorActivationAllowanceInWood1` + audit HTML | [x] |
| 5 | Game Protocol & Bots | `tile's`, scores courants (`myScore oppScore`), `SUMMON`/`WAIT`/exemple, commande optionnelle `MSG`, mise à jour bots | `Referee.java`, `Player.java`, `stub.txt` (×4), `Boss.java` (×4), `Agent1/2`, `bot.py`, statements | Ligne 1 enrichie à 5 entiers (`myScore oppScore`), commande `MSG <text>` prise en charge dans le HUD, tous les bots/stubs adaptés et testés. | `botPyHandlesAllLeaguesAndVariableLabyrinthSizesAcrossSeeds` (9 matchs) + `Main --simulate` (15 matchs) | [x] |
| 6 | Viewer & Play-testing | Neutre distinct du bleu, marqueur/tooltip/barre PV des Sanctuaires, logs console & timeline | `Referee.java` | Neutre gris ardoise (`0x94a3b8`), losange doré + barre de PV + tooltip Sanctuaire, `addToGameSummary` et `addTooltip` ajoutés. | Compilation + Build `2872` + `mvn test` | [x] |

---

## Proposition de réponse v2 à poster à 5DN1L

> Thanks again for the follow-up review! All of your suggestions from this round have been implemented and verified:
>
> - **Rules, Turn Resolution Order & Invalid Commands:** Applied all wording, paragraph splits, and section title changes across both statements, including removing `(and Player 0 before Player 1)` and the redundant Defeat Condition, removing `WRAITH in Wood 3` from Wood 2/1, and adding `and ignoring thin walls` in Wood 3.
> - **Simultaneous Command Resolution:** Both Overlords' commands are now resolved simultaneously rather than Player 0 before Player 1. Minions summoned during the current turn cannot be activated until the following turn, and any movements that collide on the same tile, swap positions, or attempt to enter a tile held by a stationary minion are cancelled.
> - **Ignored Commands:** Unexecutable commands consume neither Gems nor activation allowance (in addition to incurring no penalty), and this is now stated explicitly.
> - **Game Protocol & Bots:** Added both Overlords' current scores (`myScore` and `oppScore`) to the turn input, added the optional `MSG` command, updated `Initialization Input` / `Output for One Game Turn` (including `WAIT` wording and example formatting), and updated the sample bot and stubs.
> - **Viewer & Console Events:** Neutral Pentagrams now use a distinct neutral grey instead of purple/pink, Sanctums have a distinct diamond border, HP bar, and expanded tooltip, and key events as well as invalid or ignored unexecutable commands are logged to the console / timeline.
> - **Labyrinth Size & Pentagram Placement:** Variable rotationally symmetric odd grid sizes (`9×9` up to `13×13`) are now active, with fair rotationally symmetric Pentagrams (the two Sanctums remain along the horizontal center axis for quick visual orientation while walls and flank Pentagrams vary).
>
> Looking forward to your next round of feedback!

### Traduction française (v2)

> Merci encore pour cette nouvelle revue ! Toutes vos suggestions ont été implémentées et vérifiées :
>
> - **Règles, Ordre de Résolution & Commandes Invalides :** l'ensemble des reformulations, découpages de paragraphes et renommages ont été appliqués aux deux énoncés, y compris le retrait de `(and Player 0 before Player 1)` et de la condition de défaite redondante, le retrait de `WRAITH in Wood 3` en Bois 2/1 et l'ajout de `and ignoring thin walls` en Bois 3.
> - **Résolution Simultanée des Commandes :** les ordres des deux Overlords sont désormais résolus simultanément (sans priorité au Joueur 0). Un serviteur invoqué au tour courant ne peut pas être activé avant le tour suivant, et tout déplacement entrant en collision sur une même case, échangeant deux positions ou ciblant une case occupée par un serviteur immobile est annulé.
> - **Commandes Ignorées :** les commandes inexécutables ne consomment ni Gemmes ni quota d'activation (en plus de n'entraîner aucune pénalité), ce qui est désormais précisé explicitement.
> - **Protocole & Bots :** les scores actuels des deux Overlords (`myScore` et `oppScore`) ont été ajoutés aux entrées de tour, la commande optionnelle `MSG` a été ajoutée, les sections *Initialization Input* / *Output for One Game Turn* (`WAIT`, exemple) ont été mises à jour ainsi que les stubs et le bot de référence.
> - **Viewer & Logs Console :** les Pentagrammes neutres utilisent désormais un gris neutre bien distinct du bleu et du rouge, les Sanctuaires disposent d'un contour distinctif, d'une barre de PV et d'une infobulle dédiée, et les événements clés ainsi que les commandes invalides ou ignorées sont journalisés dans la console et la timeline.
> - **Tailles de Labyrinthes & Pentagrammes :** les dimensions impaires variables à symétrie rotationnelle (`9×9` à `13×13`) sont désormais en place avec un placement symétrique et équitable des Pentagrammes (les deux Sanctuaires restent sur l'axe horizontal médian pour la lisibilité immédiate, tandis que les cloisons et les Pentagrammes latéraux varient selon la graine).
>
> Au plaisir de lire vos prochains retours !
