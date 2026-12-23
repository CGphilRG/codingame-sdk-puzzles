Toutes les remarques de **5DN1L** sur **Corsairs of the Maelstrom** ont été appliquées, testées (`9/9` tests JUnit 5 + `15/15` seeds simulées `5-0` par ligue), poussées sur GitHub (`21aefde`) et publiées sur CodinGame (**Build `1885` → `ready`**, **v13**, preview IDE : https://www.codingame.com/ide/demo/1605692ff7906372a45b3320918ac8fbdaaa75f) :

### 1. Viewer & Referee ([Chest.java](file:///Users/display/PycharmProjects/Fall-Challenge-2026/corsairs-maelstrom-sdk/src/main/java/com/codingame/game/Chest.java), [Referee.java](file:///Users/display/PycharmProjects/Fall-Challenge-2026/corsairs-maelstrom-sdk/src/main/java/com/codingame/game/Referee.java))
- **Cycle de vie & réapparition des coffres (`Chest` / `Referee`)** : attribution de nouveaux `chestId` (`nextChestId++`) et téléportation instantanée (`Curve.IMMEDIATE` + mise à jour tooltip) lors de la réapparition par paire symétrique (`< 4` coffres actifs), supprimant l'effet visuel de coffres glissant sur l'océan en changeant de valeur.
- **Écran de fin (`onEnd()`)** : capture de l'Or réellement livré (`delivered[i]`) **avant** l'application du départage par l'Or transporté (`* 1000 + carried`), corrigeant l'affichage trompeur `"454 Gold (+4 aboard)"` en `"<delivered> Gold (<carried> aboard)"`.
- **Cohérence des règles en jeu** : blocage effectif de `ANCHOR` en Wood 3 et départage des ramassages multiples par distance minimale (`d < bestDist`, puis plus petit `shipId`).

### 2. Énoncés ([statement_en.html.tpl](file:///Users/display/PycharmProjects/Fall-Challenge-2026/corsairs-maelstrom-sdk/config/statement_en.html.tpl) & [statement_fr.html.tpl](file:///Users/display/PycharmProjects/Fall-Challenge-2026/corsairs-maelstrom-sdk/config/statement_fr.html.tpl) + `level1/2/3` + `welcome_*.html`)
- **Noms des ligues & masse de la cargaison** : `welcome_*.html` alignés sur **Wood 2 / Wood 1** (*Bois 2 / Bois 1*) ; formulation `"variable cargo mass"` remplacée par une explication explicite (l'Or transporté alourdit le navire et réduit l'accélération selon `accel = power / (1.0 + 0.15 * gold)`).
- **Nouvelle section Expert Rules (*Règles Expertes*)** : formules exactes du rebond aux limites du secteur (`[40, 1560] × [40, 860]`, amortissement `-0.4`), du champ vectoriel du Vortex du Maelström (`swirl`, `pull`, `anchorDamping`), et de l'onde de choc des canons (`scale`, impulsion vitesse et déplacement immédiat).
- **Ordre de résolution d'un tour** :
  - **Maelstrom Vortex Currents** : inclusion explicite de `"currents"` pour relier clairement à *Kinematics & Water Drag*, et précision que le naufrage remet à `0` les deux composantes `vx` et `vy`.
  - **Cannons (`FIRE`)** : clarification de `"plundered directly"` (transfert immédiat de `<= 2` Or d'un ennemi touché vers le tireur ; aucun vol sur un allié ou un ennemi sans Or).
  - **Plunder & Delivery** : évaluation exclusivement sur la **position finale** du tour (jamais le long du trajet intermédiaire), ramassage exclusif par le navire le plus proche (`<= 85`), et livraison possible dans le même tour qu'un ramassage/pillage (`<= 130` du Port).
  - **Sector Boundary** : paragraphe dédié placé juste avant *Unexecutable Actions*.
- **Conditions de victoire, Protocole & Contraintes** :
  - Suppression de `"(with a strictly higher score than your opponent)"` et explication du départage par l'Or à bord après `120` tours.
  - Mention Wood 3 uniquement dans *Initialization Input* : `The Maelstrom has no effect in the current league.`
  - Syntaxe *Output* : ajout de `(<action>SAIL</action> or <action>ANCHOR</action>)` (selon la ligue), de `, or a standalone cannon shot`, remplacement par `A cannon shot is issued using the following syntax:`, et exemple de tir seul (`FIRE 750 400`).
  - Contraintes : `chestCount` initial (`initially 8`) + borne basse réelle (`4` en Wood 3, `2` en Wood 2/1), plus `<var>gold</var> &ge; <const>0</const>` et `<const>2</const> &le; <var>chestGold</var> &le; <const>5</const>`.

### 3. Stub ([stub.txt](file:///Users/display/PycharmProjects/Fall-Challenge-2026/corsairs-maelstrom-sdk/config/stub.txt))
- Précision sur `chestCount` (`Number of currently uncollected (active) floating treasure chests`) et mise à jour du motif de sortie incluant le tir seul :
  `[SAIL <x> <y> <power> | ANCHOR | FIRE <tx> <ty>] [FIRE <tx> <ty>] [MSG <text>]`

---

> [!NOTE]
> **Points à mentionner en commentaire à 5DN1L sur CodinGame** :
> 1. **Coffres & écran de fin** : confirmer la correction du bug d'interpolation/ID des coffres à la réapparition (`Curve.IMMEDIATE` + nouveaux `chestId`) et la correction du score tie-break dans `onEnd()` (`"454 Gold (+4 aboard)"`).
> 2. **Expert Rules & clarifications** : signaler l'ajout des formules complètes du Vortex et des Canons dans la nouvelle section *Expert Rules*, ainsi que toutes les précisions d'ordre de résolution, de protocole et de contraintes.
