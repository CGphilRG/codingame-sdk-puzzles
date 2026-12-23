## Ligue
* Il ne semble pas possible de configurer les noms des ligues dans un puzzle communautaire ; nous sommes donc limités aux niveaux ou divisions de la ligue Wood. Dans ce cas, je suggère de modifier les noms (Wood 2, Wood 1, Bronze+) dans l'énoncé et le stub afin d'éviter toute confusion.

* `leagueLevel` : pour éviter toute confusion, envisagez d'utiliser 3 pour Wood 3, 2 pour Wood 2 et 1 pour Wood 1, plutôt que 1, 2 et 3 respectivement.

## Toutes les sections
* Veuillez formater les paramètres des actions avec la balise <var>, séparément du nom de l'action. Exemple : <action>MOVE</action> <var>x</var> <var>y</var>.

* Des abréviations courantes dans les jeux vidéo sont utilisées. Même si j'en comprends le sens, l'énoncé devrait les définir brièvement. Veuillez donc apporter les modifications suivantes :

  - « RPG » => « Role-Playing Game (RPG) » à sa *première* occurrence.

  - « HP » => « Hit Points (HP) » à sa *première* occurrence.

  - « ATK » => « damage » à *chaque* occurrence.

  - « AoE » => « Area of Effect (AoE) » à son unique occurrence.

## Règles
* Veuillez remplacer « symmetric » par « rotational symmetric ».

* Veuillez expliquer le système de coordonnées : <var>x</var> augmente vers la droite, <var>y</var> augmente vers le bas et <const>(0, 0)</const> correspond au coin supérieur gauche.

## Classes de héros et capacités
* Si c'est exact, veuillez ajouter le texte suivant au début de la section :

Toutes les portées et distances mentionnées dans cette section sont mesurées selon la distance de Manhattan, sans tenir compte des obstacles.

Cela préciserait la métrique utilisée pour les portées des capacités, qui n'est actuellement pas définie. Vous pourriez ensuite remplacer les occurrences suivantes de « Manhattan distance » par « distance », par souci de concision.

* Si SLASH et GUARD sont limités aux héros adjacents horizontalement ou verticalement, veuillez ajouter « orthogonally » avant les deux occurrences de « adjacent ».

* Veuillez retirer « with heroId = targetId » (toutes les définitions de paramètres apparaîtront dans la section Sortie).

* Veuillez remplacer toutes les occurrences de « score » par « points ».

* CLERIC : HEAL peut-il cibler le Cleric lui-même ? Veuillez préciser en ajoutant « (or self) » ou « (not self) » après « friendly hero ».

* Wood 1 : veuillez retirer le formatage indiquant une nouvelle ligue pour MAGE et CLERIC.

## Ordre de résolution d'un tour
* Tous les effets de SLASH et FIREBALL sont-ils appliqués et les points attribués avant l'élimination de la cible ? Par exemple, si un héros ayant 1 PV est visé à la fois par SLASH et FIREBALL pendant le même tour, combien de points sont attribués ?

* HEAL attribue-t-il tout de même des points si la cible a déjà atteint son maximum de PV ?

* Si HEAL prend effet avant ou après les attaques, veuillez en faire une étape distincte, ou regrouper HEAL avec GUARD si cela convient. La présentation actuelle ne permet pas de savoir ce qui se passe lorsqu'un héros est attaqué et soigné pendant le même tour. Par exemple, ses PV peuvent-ils atteindre 0 ou moins avant d'être restaurés, ou est-il éliminé avant de pouvoir être soigné ?

* Veuillez ajouter « (c'est-à-dire réduire les PV du héros à <const>0</const> ou moins) » après « Eliminating an opposing hero ».

* Que se passe-t-il lorsque plusieurs héros attaquent le même Undead Guardian pendant le même tour et infligent ensemble suffisamment de dégâts pour le tuer ? Tous les héros ayant contribué aux dégâts sont-ils considérés comme ayant porté le coup fatal et reçoivent-ils 10 points ?

* Je suppose que les Relic Chests ne peuvent pas apparaître à proximité les uns des autres, n'est-ce pas ? Sinon, un héros pourrait être adjacent à plusieurs coffres et attaquer plusieurs Undead Guardians pendant le même tour.

* Un héros déjà présent sur la case d'un Relic Chest le récupère-t-il immédiatement lorsque les PV de son Undead Guardian atteignent 0 ?

* Simple curiosité : les Undead Guardians ne ripostent pas lorsqu'ils sont attaqués, n'est-ce pas ?

## Nouvelle section après « Ordre de résolution d'un tour »
* Veuillez préciser :
  - Les commandes invalides sont celles qui ne respectent pas la syntaxe requise.
  - Les commandes inexécutables sont des commandes valides qui ne peuvent pas être exécutées parce que leurs conditions ne sont pas remplies (par exemple, la capacité est en recharge ou la cible est hors de portée).

Veuillez ensuite expliquer comment elles sont traitées. Par exemple, une commande invalide fait-elle perdre la partie au joueur, tandis qu'une commande inexécutable est simplement ignorée ?

## Entrée du jeu
* Veuillez renommer cette section « Game Protocol », puisqu'elle couvre à la fois l'entrée et la sortie.

## Entrée pour un tour de jeu
* Veuillez préciser que `hp` est un entier.

* Veuillez remplacer « the hero's special ability is ready » par « the hero is ready to use an ability », puisque FIGHTER possède deux capacités et que la formulation d'origine laisse penser que chaque héros n'en a qu'une.

* `relicValue` : veuillez retirer « victory », car ce mot pourrait laisser penser que la collecte d'un coffre entraîne la victoire.

## Sortie pour un tour de jeu
* Veuillez réécrire cette section dans un style similaire à celle de Chrono-Tactics, en séparant WAIT et en donnant une brève description de chaque action, par exemple :
  - SLASH targetId pour frapper le héros ennemi dont le `heroId` est `targetId`. FIGHTER uniquement.

Il n'est pas nécessaire de répéter ici les informations sur la portée et le temps de recharge.

## Contraintes
* `relicCount` peut-il être égal à 0 ? Si ce n'est pas le cas, veuillez modifier la plage en conséquence dans l'énoncé de toutes les ligues. Sinon, sans Relic Chests, le jeu devient essentiellement un jeu de combat 😆

## Nouvelle section à la fin, si nécessaire
* Si le concept du jeu est basé sur un jeu existant ou une autre source, veuillez mentionner et créditer le créateur ou la source d'origine.

## Stub
* `row` : veuillez remplacer « boulder » par « pillar » pour rester cohérent avec l'énoncé.

* `cooldown` : veuillez remplacer « special spell is ready » par « hero can use an ability ».

* `relicValue` : veuillez remplacer « Victory points » par « Points ».

* Veuillez inclure WAIT dans la syntaxe de sortie.

* Veuillez placer GUARD plus tôt dans la syntaxe de sortie afin que l'ordre des capacités corresponde à celui de leur présentation dans l'énoncé.

## Affichage
* Le numéro du tour (affiché sous le titre du jeu), écrit en jaune sur un fond jaune maïs, est difficile à lire.

## Image de couverture
* Veuillez ajouter une image de couverture à votre jeu (ainsi qu'à vos quatre autres jeux).

Merci.
