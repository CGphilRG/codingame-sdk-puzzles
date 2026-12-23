Merci ! Merci également pour votre réponse et pour avoir intégré mes commentaires précédents à votre contribution !

Modifications textuelles
* De manière générale, je recommande d'éviter les parenthèses autant que possible, car elles peuvent donner l'impression que l'information est secondaire ou moins importante. Les suggestions ci-dessous visent aussi à améliorer la clarté, la cohérence et la précision, ainsi qu'à faciliter la lecture et l'interprétation des règles.

- Introduction de la ligue et welcome_fr.html (pour Wood 2 uniquement)
  - ponts => ponts permettant d'isoler les unités ennemies

- Règles
  - Veuillez retirer « width×height ».
  - gouffre (impassable => gouffre, impassable
  - sur une case 0, et toute unité qui finit sur une case 0 est éliminée). => dessus.
  - Pilier indestructible (obstacle impassable). => Pilier, impassable et indestructible par <action>BOMB</action>.

- Mouvement simultané
  - le déplacement de l'unité est bloqué => l'unité tente d'entrer sur une case occupée
  - les unités bloquées restent sur place => les mouvements sont annulés

- Poussée tactique
  - positions (vérifiant => positions, en vérifiant que
  - unité, c.-à-d. => unité (c.-à-d.
  - distance 1), et chaque => distance 1). Chaque
  - Enregistrée => Validée
  - (tx, ty) — alliée => (tx, ty), qu'elle
  - supprimer « (pousser une unité alliée peut la déplacer d'une case supplémentaire au cours du même tour) »
  - — est => , est
  - direction. => direction. Pousser une unité alliée peut donc la déplacer d'une case supplémentaire au cours du même tour.
  - exécutée (et si => exécutée. Si
  - 4). => 4.

 - Effondrement de l'anneau Chrono-Storm
   - remplacez le premier paragraphe par :

L'anneau extérieur de l'arène, défini par la profondeur par rapport au bord <var>k</var>, se dégrade par vagues successives à intervalles de <const>20</const> tours.<br>Un anneau de profondeur par rapport au bord <var>k</var> est constitué de toutes les cases pour lesquelles <const>min(<var>x</var>, <var>width</var> - 1 - <var>x</var>, <var>y</var>, <var>height</var> - 1 - <var>y</var>) = <var>k</var></const>.<br>La dégradation commence à <var>k</var> = <const>0</const> au tour <const>20</const>, puis <var>k</var> augmente de <const>1</const> à chaque vague, jusqu'à <const><var>k</var> = min(<var>width</var>, <var>height</var>) / 2 - 2</const>, arrondi à l'entier inférieur.<br>Les arènes de hauteur <const>9</const>, <const>11</const> et <const>13</const> comportent respectivement <const>3</const>, <const>4</const> et <const>5</const> vagues, préservant un sanctuaire central d'au moins <const>3</const>×<const>3</const> cases.<br>Sur l'anneau affecté :

  Pour l'énoncé Wood 3, veuillez aussi remplacer « 4 and 5 » par « and 4 », et « 11 and 13 » par « and 13 ».

Autres questions et suggestions

Poussée tactique
* Veuillez préciser si « unit ID order » désigne l'identifiant de l'unité pousseuse ou celui de l'unité cible ?

* S'il s'agit de l'identifiant de la cible, que se passe-t-il lorsqu'une unité est POUSSÉE par plusieurs unités dans des directions différentes ?

Ordre de résolution d'un tour
* Une même case peut-elle être affectée à la fois par BOMB et par Chrono-Storm au cours du même tour ? (Il est facultatif d'ajouter cette précision à l'énoncé.)

* La dernière phrase de l'étape 3 (BOMB) décrit ce qui se passe lorsque l'intégrité d'une case atteint 0. Le même comportement s'applique aux cases endommagées par Chrono-Storm à l'étape 4. Veuillez déplacer cette phrase dans une nouvelle étape immédiatement après l'étape 4, en faisant référence aux étapes 3 et 4.

* À quel moment le temps de recharge diminue-t-il ? S'il diminue après la dernière étape, veuillez ajouter une nouvelle étape qui le décrit. Précisez aussi si le temps de recharge diminue au cours du même tour où il vient d'être réinitialisé.

Actions inexécutables
* Veuillez déplacer cette section afin qu'elle constitue une section autonome.

* Pour Wood 3 : veuillez inclure les tentatives d'utiliser BOMB ou PUSH.

* Pour Wood 2 : veuillez inclure les tentatives d'utiliser PUSH.

* Pour BOMB et PUSH, veuillez retirer « (does not trigger cooldown) ». Il suffit d'indiquer que l'action est ignorée et de préciser les circonstances dans lesquelles le temps de recharge est déclenché, ce que vous avez déjà fait.

* Veuillez retirer « Pushing a unit into a pillar (#) or another unit is valid (as described above, the target stays in place and its cooldown increases by 2). »

* Que se passe-t-il si plusieurs commandes utilisant le même mot-clé (MOVE, BOMB ou PUSH) sont envoyées pour la même unité au cours d'un même tour ? Veuillez préciser ceci dans « Actions inexécutables » ou dans une autre section appropriée.

* Que se passe-t-il si les commandes BOMB et PUSH sont toutes deux envoyées pour la même unité au cours d'un même tour ? Veuillez préciser ceci dans « Actions inexécutables » ou dans une autre section appropriée.

Protocole du jeu
* Veuillez renommer cette section « Game Protocol » en « Protocole du jeu ».

Entrée pour un tour de jeu
* Veuillez remplacer « an indestructible pillar » par « a pillar ».

* (Facultatif) Envisagez de fournir les scores actuels des deux joueurs en entrée.

Contraintes
* Veuillez remplacer la première contrainte par trois contraintes distinctes, une par ligne :
  - width ∈ {9, 11, 13}
  - height ∈ {9, 11, 13}
  - width ≥ height

  Utilisez la mise en forme applicable.
  Pour les ligues précédentes, utilisez les nombres correspondants.

* Veuillez remplacer les contraintes sur unitCount et beaconCount par :

Les deux joueurs commencent avec <const>2</const>, <const>3</const> ou <const>4</const> unités selon la taille de l'arène.
<var>beaconCount</var> commence à <const>5</const>, <const>7</const> ou <const>9</const> selon la taille de l'arène.

  Pour les ligues précédentes, utilisez les nombres correspondants.

Stub
* Veuillez supprimer « indestructible ».

Tests en jeu
* Le texte au-dessus et en dessous du plateau utilise un style avec contour, ce qui le rend difficile à lire sur les couleurs d'arrière-plan actuelles.

* Veuillez retirer « Indestructible » des infobulles.

* Je ne vois aucun message dans le visualiseur lorsque j'inclus MSG dans la sortie.

* Gestion incohérente des commandes contenant trop de paramètres :
  - WAIT 4 est invalide.
  - MOVE 4 4 4 est invalide.
  - WAIT BOMB 4 4 4 est acceptée et exécutée.

  Veuillez faire en sorte que l'arbitre rejette systématiquement les commandes BOMB et PUSH contenant trop de paramètres.

* Lorsque mon unité se trouve en (0, 4) et que je produis « WAIT PUSH -1 4 », aucun message n'apparaît dans la console. En revanche, lorsque j'envoie la même sortie avec mon unité en (2, 3), la console affiche : « Unit 1 PUSH target (-1,4) is not adjacent. »

* Dans ce replay : https://www.codingame.com/replay/939565667 , vers la fin de la partie, toutes les unités utilisent BOMB contre les unités adverses, mais le visualiseur affiche une seule icône d'explosion.

* Lorsqu'un effondrement d'anneau détruit une unité, le message d'événement Chrono-Storm devrait logiquement apparaître avant celui de destruction de l'unité. Actuellement, les messages apparaissent dans l'ordre inverse. Par exemple :

Default's Unit 5 fell into void (arena ring collapse)!
Chrono-Storm degrades outer ring (depth k=1)!

* Dans ce replay : https://www.codingame.com/replay/939572625 , la partie se termine au tour 81 alors que les deux équipes ont encore des unités survivantes. Pourquoi le match s'arrête-t-il prématurément ?

Merci encore.
