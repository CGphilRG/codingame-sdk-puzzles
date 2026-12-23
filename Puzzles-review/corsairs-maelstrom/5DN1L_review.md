## Généralités
* Voir la rediffusion en Wood 3 : https://www.codingame.com/... . Certains comportements ne sont pas clairs :
  - Pourquoi certains coffres au trésor disparaissent-ils au cours des premiers tours ?
  - Pourquoi certains coffres se déplacent-ils ?
  - Pourquoi la quantité d'or contenue dans certains coffres change-t-elle ?

  La section Input et le commentaire du stub décrivent les coffres comme « active », mais on ne sait pas clairement comment un coffre devient inactif.

  Veuillez clarifier ces comportements dans l'énoncé et/ou corriger le code du jeu si nécessaire.

* Dans la même rediffusion, l'écran de fin affiche « 454 Gold (+4 aboard) ». D'après les conditions de victoire, l'« or à bord » ne semble pas contribuer au score final. Pourquoi cette quantité est-elle affichée ?

## Introduction à la ligue 3 et règles
* L'expression « variable cargo mass » n'est pas claire.

## Ordre de résolution d'un tour
* Le vortex Maelstrom

  - « a counter-clockwise swirl and inward suction vector are added to every ship's velocity each turn » : serait-il possible d'ajouter les formules correspondantes dans une nouvelle section « Expert Rules » ?

  - Veuillez préciser si, lorsqu'un navire naufragé réapparaît, ses deux composantes de vitesse `vx` et `vy` sont réinitialisées à 0.

  - Veuillez inclure le mot « currents » ici, afin qu'il soit clair que les « currents » mentionnés sous « Kinematics & Water Drag » font référence aux effets du vortex.

* Canons

  - « blasted away from the impact point » : serait-il possible d'ajouter les formules correspondantes dans une nouvelle section « Expert Rules » ?

  - Que signifie « plundered directly » ? En quoi cela diffère-t-il du cas où un ennemi n'est pas touché ?

* Pillage et livraison

  - « passing » et « entering » signifient-ils qu'un navire collecte ou livre de l'or s'il passe à la distance requise à n'importe quel moment de sa trajectoire pendant le tour, ou seule sa position finale est prise en compte ?

  - Veuillez préciser ce qui se passe lorsque plusieurs navires passent à moins de 85 unités du même coffre au trésor pendant le même tour. Plusieurs navires peuvent-ils en collecter l'or ?

  - Un navire peut-il collecter de l'or et le livrer à son port d'attache pendant le même tour ?

* Avant le paragraphe sur les actions inexécutables, veuillez préciser ce qui se passe lorsqu'un navire atteint la limite du secteur. S'arrête-t-il à cette limite ?

## Conditions de victoire
* Veuillez retirer « (with a strictly higher score than your opponent) », puisque le jeu ne définit pas de notion distincte de score.

## Entrée d'initialisation
* Wood 3 uniquement : veuillez ajouter ce qui suit :
Le Maelstrom n'a aucun effet dans la ligue actuelle.

## Sortie pour un tour de jeu
* Veuillez ajouter « (<action>SAIL</action> or <action>ANCHOR</action>) » après « one movement command ».

* Veuillez ajouter « , or a standalone cannot shot » à la fin du premier paragraphe.

* Veuillez remplacer le paragraphe du milieu (« A SAIL or… standalone): ») par :

A cannot shot is issued using the following syntax:

## Contraintes
* La borne inférieure de `chestCount` est indiquée comme étant 0. Cela signifie-t-il que tous les coffres au trésor peuvent être collectés pendant une partie ? Il serait peut-être plus utile d'indiquer la contrainte sur le nombre *initial* de coffres.

* Veuillez ajouter une contrainte sur `gold`.

Merci.
