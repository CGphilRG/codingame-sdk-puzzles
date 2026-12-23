## Ligue
* Le numéro du tour (affiché sous le titre du jeu), écrit en gris clair sur un fond jaune maïs, est difficile à lire.

* Il ne semble pas possible de configurer les noms des ligues dans un puzzle communautaire ; nous sommes donc limités aux niveaux ou divisions de la ligue Wood. Dans ce cas, je suggère de modifier les noms (Wood 2, Wood 1, Bronze+) dans l'énoncé et le stub afin d'éviter toute confusion.

* « … débloquer la capacité BOMB/PUSH tx ty » : par souci de simplicité, veuillez retirer « tx ty » de la section d'introduction des ligues pour Wood 2 et Wood 1.

* `leagueLevel` : pour éviter toute confusion, envisagez d'utiliser 3 pour Wood 3, 2 pour Wood 2 et 1 pour Wood 1, plutôt que 1, 2 et 3 respectivement.

## Toutes les sections
* Veuillez utiliser systématiquement « cell » ou « tile », mais pas les deux.

## Objectif
* L'arène quadrillée s'effondre-t-elle en Wood 3 ? Si ce n'est pas le cas, veuillez retirer le mot « crumbling » de l'énoncé de cette ligue et préciser si les valeurs d'intégrité des cases ont un effet dans cette ligue. Je suppose que les unités ne peuvent pas se déplacer volontairement sur les cases du vide.

## Règles
* Veuillez remplacer « symmetric » par « rotational symmetric ».

* Veuillez expliquer le système de coordonnées : <var>x</var> augmente vers la droite, <var>y</var> augmente vers le bas et <const>(0, 0)</const> correspond au coin supérieur gauche.

## Ordre de résolution d'un tour
* PUSH

  - Veuillez ajouter « to the acting unit » après « adjacent ».

  - « any unit » : cela signifie-t-il qu'une unité peut pousser une autre unité de la même équipe ? Si oui, une unité peut ainsi être déplacée de deux cases au cours du même tour ; est-ce bien le comportement voulu ?

  - Veuillez remplacer « pushed 1 tile away in the same direction » par « pushed 1 tile away in the pushing direction ».

  - Deux unités peuvent-elles se pousser l'une l'autre au cours du même tour ? Si oui, le temps de recharge des deux unités peut-il passer à 4 ? Par ailleurs, si deux unités se poussent mutuellement, le temps de recharge de la première unité passe-t-il à 2 avant que l'action de la seconde soit traitée, ce qui pourrait empêcher la deuxième poussée ? Veuillez préciser l'ordre de résolution dans l'énoncé.

* BOMB

  - Veuillez ajouter « acting unit's » avant « Manhattan distance ».

  - Que se passe-t-il si plusieurs unités bombardent la même case au cours du même tour ? Les réductions d'intégrité se cumulent-elles ?

* Effondrement de l'anneau Chrono-Storm :

  - Veuillez définir « outermost active ring ».

  - « loses 1 integrity » et « turn into integrity 1 floor tiles » décrivent des comportements différents. Si la première formulation concerne les cases de sol et la seconde les piliers, veuillez distinguer clairement les deux règles et retirer les parenthèses, qui laissent penser qu'il s'agit d'un détail moins important.

* Une unité doit-elle rester sur un Chrono-Beacon capturé pour en conserver la propriété, ou celle-ci reste-t-elle inchangée après sa capture ? La propriété peut-elle changer si une unité adverse se place ensuite sur le beacon ? Veuillez préciser.

## Ordre de résolution temporelle / Sortie
* Veuillez formater `x`, `y`, `tx`, `ty` et `text` avec la balise <var> dans les syntaxes des actions (par exemple, « <action>MOVE</action> <var>x</var> <var>y</var> »).

* Que se passe-t-il lorsqu'une unité émet une action qui ne peut pas être exécutée ? Exemples :
  - MOVE vers une case du vide ou un pilier adjacent.
  - MOVE vers une case adjacente occupée par une unité alliée ou adverse.
  - MOVE en dehors de la grille.
  - PUSH d'une unité contre un pilier ou une autre unité.
  - BOMB sur un pilier ou une case du vide, ou visant une case hors de la portée autorisée.
  - PUSH ou BOMB alors que `cooldown` > 0.
  Si une action inexécutable est simplement ignorée, veuillez le préciser dans la section Ordre de résolution d'un tour. Si elle est considérée comme une commande invalide entraînant une défaite, veuillez l'ajouter à la section Conditions de défaite.

## Entrée pour un tour de jeu
* `cooldown` : veuillez préciser dans l'énoncé de Wood 3 que les actions spéciales ne sont pas disponibles.

* (Facultatif) Envisagez de fournir le numéro du tour en entrée.

## Sortie pour un tour de jeu
* Veuillez retirer « (or WAIT) », puis ajouter « WAIT » dans une puce distincte.

* Veuillez retirer « optionally followed by a special action » de l'énoncé de Wood 3.

* Veuillez retirer « optionally followed by: » des énoncés de toutes les ligues. Pour Wood 2 et Wood 1, ajoutez à la ligne suivante : « A <action>MOVE</action> or <action>WAIT</action> command is optionally followed by a special action: ».

* Veuillez placer l'exemple (MOVE 5 5 / MOVE 5 5 BOMB 6 5) avant l'explication de MSG. À son emplacement actuel, on pourrait croire que l'exemple illustre MSG.

* Veuillez ajouter une brève description des actions, par exemple :
  - MOVE x y pour déplacer l'unité vers les coordonnées cibles entières (x, y).
  - WAIT pour laisser l'unité immobile.
  - BOMB tx ty pour bombarder la case aux coordonnées cibles entières (tx, ty).
  - (et de même pour PUSH)

  Il n'est pas nécessaire de répéter ici les restrictions détaillées (par exemple la distance de Manhattan et les exigences de temps de recharge).

## Contraintes
* Si `unitCount` est fixe dans chaque ligue, veuillez remplacer la plage (1 à 6) par la valeur fixe utilisée dans chaque ligue.

* `beaconCount` peut-il être égal à 0 ? Si ce n'est pas le cas, veuillez modifier la plage (0 à 7) dans l'énoncé de toutes les ligues. Je ne vois pas quel serait l'objectif du jeu sans beacon, du moins en Wood 3 😆

* Simple curiosité : prévoyez-vous d'introduire des grilles de dimensions variables plutôt que de fixer leurs dimensions à 11 × 11 ?

## Code source
* Le site GitHub affiche un lien vers votre profil personnel. Veuillez le remplacer si ce n'est pas intentionnel.

* Le code source des boss des ligues restera-t-il accessible au public après l'approbation du jeu ?

## Nouvelle section à la fin, si nécessaire
* Si le concept du jeu est basé sur un jeu existant ou une autre source, veuillez mentionner et créditer le créateur ou la source d'origine.

## Stub
* Le commentaire décrivant les formats de sortie possibles classe WAIT avec BOMB et PUSH. Ne faudrait-il pas le modifier ainsi ?

  [MOVE <x> <y> | WAIT] [BOMB <tx> <ty> | PUSH <tx> <ty>] [MSG <text>]
