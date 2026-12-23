Toutes les modifications issues des remarques de **5DN1L** sur **Chrono-Tactics** ont été implémentées, testées localement et poussées sur GitHub (`0565bc9`). Le build CodinGame **`1651`** est en cours de compilation ; je vous fais le récapitulatif complet dès qu'il est enregistré.

Toutes les remarques de **5DN1L** sur **Chrono-Tactics** ont été appliquées, testées (`15/15` seeds simulées + compilation des 4 `Boss.java`), poussées sur GitHub (`0565bc9`) et publiées sur CodinGame (**Build `1651` → `ready`**, **v10**, preview IDE : https://www.codingame.com/ide/demo/160565706ec1b3064e2be42d9cc50401b0ae417) :

### 1. Viewer & Referee ([Referee.java](file:///Users/display/PycharmProjects/Fall-Challenge-2026/chrono-tactics-sdk/src/main/java/com/codingame/game/Referee.java))
- **Lisibilité du compteur de tours** : texte passé en blanc (`0xffffff`) avec contour noir de `4px` (identique au titre).
- **`leagueLevel` aligné sur les divisions Wood** : envoie désormais **`3`** pour *Wood 3*, **`2`** pour *Wood 2* et **`1`** pour *Wood 1*.
- **Numéro du tour (`turn`) en entrée** : envoyé sur la ligne 1 de chaque tour (`1` à `120`) ; les 4 `Boss.java`, `Agent1.java` et `Agent2.java` ont été mis à jour en conséquence.
- **Sécurité anti-auto-bonus sur `PUSH`** : pousser une unité alliée dans le vide n'octroie plus le bonus `+15` (réservé à l'élimination d'une unité adverse).

### 2. Énoncés ([statement_en.html.tpl](file:///Users/display/PycharmProjects/Fall-Challenge-2026/chrono-tactics-sdk/config/statement_en.html.tpl) & [statement_fr.html.tpl](file:///Users/display/PycharmProjects/Fall-Challenge-2026/chrono-tactics-sdk/config/statement_fr.html.tpl) + `level1/2/3`)
- **Noms des ligues & introductions** : renommés en **Wood 3 / Wood 2 / Wood 1** (*Bois 3 / Bois 2 / Bois 1*) et retrait de `tx ty` dans les bandeaux d'introduction.
- **Terminologie uniforme** : `tile` utilisé de façon 100 % cohérente en anglais (0 occurrence de `cell`) et `case` en français.
- **Objectif & Règles** :
  - Retrait de *crumbling* en Wood 3 et précision que les valeurs d'intégrité `1–3` n'y ont aucun effet et qu'une unité ne se déplace jamais volontairement sur le vide (`0`) ou un pilier (`#`).
  - *Rotationally symmetric* (*symétrie centrale*) + définition explicite du repère (`x` vers la droite, `y` vers le bas, `(0, 0)` en haut à gauche).
- **Ordre de résolution** :
  - Formatage `<var>` systématique (`<action>MOVE</action> <var>x</var> <var>y</var>`, etc.).
  - **`PUSH`** : ajout de *to the acting unit*, *in the pushing direction*, précision que les poussées d'alliés sont autorisées, et clarification de la résolution en 2 phases (validation & passage des `cooldown` à `2` avant exécution en ordre d'ID, expliquant le cas de poussée mutuelle pouvant monter un `cooldown` à `4`).
  - **`BOMB`** : ajout de *acting unit's* avant la distance de Manhattan et précision que les bombardements multiples sur une même case sont cumulatifs.
  - **Chrono-Storm** : définition explicite de l'anneau actif par distance de Tchebychev `max(|x - 5|, |y - 5|) = r` (`r = 5, 4, 3, 2` aux tours `20, 40, 60, 80`) et séparation claire entre dalles (`1–3`) et piliers (`#`) sans parenthèses.
  - **Chrono-Beacons** : précision que le contrôle est conservé même après le départ de l'unité, jusqu'à capture adverse ou effondrement de la case.
  - **Actions inexécutables** : paragraphe dédié précisant qu'elles sont ignorées (sans défaite), et que seules les commandes mal formées / non reconnues ou timeouts entraînent la défaite.
- **Entrées, Sorties & Contraintes** :
  - `cooldown` précisé comme toujours `0` en Wood 3 (actions spéciales indisponibles).
  - `WAIT` séparé dans sa propre puce, retrait de *optionally followed by* en Wood 3, ajout de la ligne d'introduction des actions spéciales en Wood 2/1, descriptions concises par action, et déplacement de l'exemple **avant** `MSG`.
  - Contraintes exactes par ligue : Wood 3 (`unitCount = 2`, `beaconCount = 7`), Wood 2 (`1 ≤ unitCount ≤ 4`, `0 ≤ beaconCount ≤ 7`), Wood 1 (`1 ≤ unitCount ≤ 6`, `0 ≤ beaconCount ≤ 7`).
  - Section **Source Code & Credits** ajoutée à la fin.

### 3. Stub ([stub.txt](file:///Users/display/PycharmProjects/Fall-Challenge-2026/chrono-tactics-sdk/config/stub.txt))
- Ajout de `read turn:int`, mise à jour du commentaire `leagueLevel` (`3=Wood 3, 2=Wood 2, 1=Wood 1`) et révision du motif de sortie :
  `[MOVE <x> <y> | WAIT] [BOMB <tx> <ty> | PUSH <tx> <ty>] [MSG <text>]`

---

> [!NOTE]
> **Deux questions ouvertes de 5DN1L auxquelles vous pourrez répondre directement en commentaire sur CodinGame** :
> 1. **Lien de profil GitHub** : l'organisation `codingame-team` affiche éventuellement votre profil personnel dans ses membres publics si votre appartenance est publique sur GitHub (à passer en *Private* dans les réglages de l'org GitHub si ce n'est pas souhaité).
> 2. **Visibilité du code des Boss après approbation** : si vous souhaitez garder le code des Boss privé une fois le puzzle approuvé, il suffira de retirer `config/**/Boss.java` du dépôt public (ou de passer les Boss sur un dépôt privé).
> 3. **Tailles de grille variables** : vous pouvez préciser que la grille reste fixée à `11×11` pour l'équilibrage de la symétrie et des anneaux Chrono-Storm.