# Revue de 5DN1L — Overlord's Labyrinth

## Ligue
* Il ne semble pas possible de configurer les noms des ligues dans un puzzle communautaire ; nous sommes donc limités aux niveaux ou divisions de la ligue Wood. Dans ce cas, je suggère de modifier les noms (Wood 2, Wood 1, Bronze+) dans l'énoncé et le stub afin d'éviter toute confusion.
* `leagueLevel` : pour éviter toute confusion, envisagez d'utiliser `3` pour Wood 3, `2` pour Wood 2 et `1` pour Wood 1, plutôt que `1`, `2` et `3` respectivement.
  La formule des Gems (`5 + leagueLevel + …`) devrait également être adaptée en `9 - leagueLevel + …` dans l'énoncé et le moteur du jeu.

## Toutes les sections
* Veuillez formater les paramètres des actions avec la balise `<var>`, séparément du nom de l'action. Exemple : `<action>SUMMON</action> <var>pentagramId</var> <var>TYPE</var>`.

## Règles
* Veuillez remplacer « symmetric » par « rotational symmetric ».
* Les murs fins bloquent-ils les déplacements et les attaques, ou affectent-ils uniquement les déplacements ?
* Un serviteur peut-il marcher sur l'un ou l'autre des Sanctums ?
* Le labyrinthe est-il toujours délimité par des murs sur ses quatre côtés ?
* Veuillez expliquer le système de coordonnées : `<var>x</var>` augmente vers la droite, `<var>y</var>` augmente vers le bas et `<const>(0, 0)</const>` correspond au coin supérieur gauche.
* Veuillez remplacer la première occurrence de « HP » par « Hit Points (HP) ».

## Gemmes d'énergie et légions de serviteurs
* Veuillez formater `leagueLevel` avec la balise `<var>`.
* Veuillez retirer le formatage `<const>` de « controlledPentagrams ».
* Veuillez remplacer « controlledPentagrams » par « number of Pentagrams they control ».
* Veuillez faire de « unspent Gems do not carry over » une phrase distincte, ajouter « turns » après « over » et retirer les crochets.
* Veuillez préciser que « ATK » correspond aux dégâts infligés par attaque à un serviteur ennemi ou au Sanctum adverse.
* Comment un Pentagram est-il capturé exactement : en marchant dessus ou en terminant son déplacement dessus ? Suffit-il de le traverser sans s'y arrêter ?
* Un serviteur conserve-t-il le contrôle après s'être éloigné ? Si un serviteur meurt alors qu'il se trouve sur un Pentagram, cela affecte-t-il son propriétaire ?
* Un serviteur peut-il capturer un Pentagram contrôlé par l'adversaire ?
* Plusieurs serviteurs peuvent-ils occuper la même case ? Que se passe-t-il si plusieurs serviteurs tentent de se déplacer sur la même case au cours du même tour ?
* Les serviteurs peuvent-ils traverser d'autres serviteurs ?
* Pour confirmer : un serviteur ne fait rien, même s'il est adjacent au Sanctum adverse, à moins qu'une commande `ACTIVATE` lui soit donnée, c'est bien cela ?
* Si un serviteur peut se tenir sur un Sanctum adverse, cela compte-t-il comme être adjacent à celui-ci pour `ACTIVATE` ?
* Si `ACTIVATE` exige qu'un serviteur soit adjacent horizontalement ou verticalement à sa cible, veuillez ajouter « orthogonally » avant « adjacent ».
* `ACTIVATE` s'applique-t-il aussi aux `WRAITH` ? Si oui, un `WRAITH` doit-il être adjacent orthogonalement au Sanctum adverse pour l'attaquer ?
* Wood 1 :
  - Veuillez retirer le formatage indiquant une nouvelle ligue pour `WRAITH`.
  - Veuillez ajouter « cost » avant « 1 Gem for 1st ».
* Veuillez préciser si les commandes sont traitées séquentiellement, dans l'ordre où elles apparaissent en sortie.

## Combat et score de fin de tour
* Veuillez préciser ce qui constitue un serviteur actif. S'agit-il de tout serviteur vivant, ou doit-il avoir été activé pendant le tour en cours ? Un serviteur invoqué pendant le tour en cours est-il immédiatement considéré comme actif ?
  *(Remarque de la personne qui a fait la revue : « Je suppose que l'intention est de désigner un serviteur vivant invoqué lors d'un tour précédent, ce qui correspond à l'utilisation de “active minions” dans la section “Input for One Game Turn”. »)*
* Que signifie « weakest enemy minion » : le serviteur ayant le moins de PV actuels ou le moins de PV maximum ? Comment les égalités sont-elles départagées ?
* Pour confirmer : les attaques sont résolues simultanément avant le retrait des serviteurs tués, de sorte que l'ordre de traitement des serviteurs n'affecte pas le résultat final du combat. En particulier, un serviteur ne peut pas être tué avant d'avoir attaqué pendant la même phase de combat. Est-ce exact ?
* Le moteur gère-t-il le cas où les deux Sanctums sont détruits pendant le même tour, afin que la partie ne se termine pas prématurément avant la résolution des deux résultats ?

## Nouvelle section après « Combat et score de fin de tour »
* Veuillez préciser :
  - Les commandes invalides sont celles qui ne respectent pas la syntaxe requise.
  - Les commandes inexécutables sont des commandes valides qui ne peuvent pas être exécutées parce que leurs conditions ne sont pas remplies (par exemple, le joueur n'a pas assez de Gems).
* Veuillez ensuite expliquer comment elles sont traitées. Par exemple, une commande invalide fait-elle perdre la partie au joueur, tandis qu'une commande inexécutable est simplement ignorée ?

## Entrée du jeu
* Veuillez renommer cette section « Game Protocol », puisqu'elle couvre à la fois l'entrée et la sortie.

## Entrée pour un tour de jeu et stub
* Le labyrinthe ne semble pas changer pendant une partie. Si c'est bien le cas, il pourrait être fourni dans l'entrée d'initialisation plutôt que répété à chaque tour.
* `Next pentagramCount lines` : veuillez ajouter des descriptions pour les variables, en suivant le même format que celles de « Next minionCount lines ».
* Veuillez remplacer « on the board » par « in the labyrinth », ou simplement supprimer cette expression, puisque l'emplacement est déjà évident.

## Sortie pour un tour de jeu
* Veuillez remplacer « (or WAIT) » par « , or WAIT ».
* Veuillez réécrire cette section dans un style similaire à celle de Chrono-Tactics, en donnant une brève description de chaque action, par exemple :
  - `SUMMON pentagramId TYPE` pour invoquer un serviteur de type `TYPE` (`HOUND` ou `GUARD`) sur `pentagramId`.
* Un joueur peut-il émettre plusieurs commandes `SUMMON` ou `ACTIVATE` (sur différents serviteurs) pendant le même tour ? (Dans la dernière ligue, le même serviteur peut être activé deux fois par tour, mais c'est une mécanique distincte.)
* Le moteur vérifie-t-il si plusieurs serviteurs sont invoqués sur le même Pentagram pendant un tour ? Que se passe-t-il dans ce cas ?

## Contraintes
* Pourquoi y a-t-il une contrainte sur `minionCount` ? Si le nombre de serviteurs est théoriquement illimité et limité uniquement par les Gems disponibles, cette contrainte pourrait être supprimée.

## Stub
* Veuillez inclure `WAIT` dans la syntaxe de sortie.

## Affichage
* Le numéro du tour (affiché sous le titre du jeu), écrit en jaune sur un fond jaune maïs, est difficile à lire.

## Partie d'exemple
* J'ai joué une partie entre deux instances de l'IA par défaut en Wood 1 : elle s'est terminée après 13 tours, ce qui m'a semblé assez rapide et court. Est-ce intentionnel ?
* Prévoyez-vous d'introduire des labyrinthes plus petits ou plus grands, ou de randomiser l'emplacement des Sanctums ?
