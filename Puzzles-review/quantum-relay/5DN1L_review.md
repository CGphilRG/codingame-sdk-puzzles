Merci pour vos gentils mots dans le commentaire sur Chrono-Tactics. Je suis ravi de voir que des modifications similaires ont été apportées à Quantum et Corsairs ; je n'aurai donc pas à répéter mes remarques, ce qui est une bonne chose 😆

Comme je prévois de relire les énoncés des trois contributions avant de faire des tests de jeu, je vais laisser Chrono-Tactics de côté pour le moment et y revenir plus tard.

Passons aux commentaires sur cette contribution :

## Ordre de résolution d'un tour
* Déplacement des drones

  - Veuillez préciser que le déplacement se fait en ligne droite et que les drones et les pulsars n'entrent jamais en collision (si j'ai bien compris).

  - Des drones, qu'ils soient de la même équipe ou d'équipes adverses, et/ou des pulsars peuvent-ils occuper les mêmes coordonnées ?

* Liens du relais laser

  - Veuillez préciser si les faisceaux laser suivent des lignes droites. C'est important pour déterminer si les faisceaux se croisent et interfèrent les uns avec les autres.

  - Veuillez préciser si un lien valide ne dure que pendant le tour où LINK est émis, ou s'il persiste lors des tours suivants jusqu'à ce que le drone ne soit plus à portée de la cible.

  - Des drones de la même équipe peuvent-ils relier la même cible ?

* Interférence des faisceaux quantiques

  - Dans « Normal vs Normal (or Overcharged vs Overcharged) », veuillez retirer les parenthèses et ajouter une virgule avant « or ».

  - Veuillez remplacer « Overcharged beam retains 6 bandwidth » par « Overcharged beam's bandwidth is halved to 6 ».

* Récolte et transfert d'énergie

  - Si des drones d'équipes adverses se trouvent tous deux à moins de 200 unités du même pulsar, récoltent-ils l'énergie simultanément, dans la limite de leurs bandes passantes respectives ? Si oui, que se passe-t-il lorsque l'énergie restante du pulsar est inférieure à la somme de leurs bandes passantes ?

  - « Pulsars regenerate 3 to 5 energy » : veuillez préciser si chaque pulsar possède un taux de régénération fixe, différent de celui des autres pulsars.

## Déroulement général
* J'ai joué une partie aléatoire entre deux copies du bot par défaut en Wood 1. J'ai eu l'impression qu'une fois les drones positionnés et les chemins de relais nécessaires établis, ils pouvaient simplement rester en place jusqu'à la fin de la partie, sans qu'il soit vraiment nécessaire d'interagir avec l'adversaire.

  - Les distances entre les pulsars, combinées au nombre limité de drones, semblent amener les joueurs à établir des chemins de relais qui croisent rarement ceux de l'adversaire, ce qui rend l'interférence des faisceaux quantiques moins pertinente.

  - L'énergie des pulsars ne semble jamais s'épuiser ; les joueurs ont donc peu de raisons de redéployer leurs drones ailleurs.

  - Donner aux différents pulsars des caractéristiques de régénération d'énergie distinctes pourrait rendre le jeu plus intéressant. Par exemple, certains pourraient commencer avec plus ou moins d'énergie, tout en ayant un taux de régénération plus élevé ou plus faible et plus ou moins stable (plage plus ou moins large). (Le commentaire du stub par défaut décrit l'énergie des pulsars comme instable. Cela fait peut-être référence à une propriété physique, mais la quantité elle-même me semble assez stable.)

  Il est possible que je me sois fait une fausse impression en n'observant qu'une seule partie. Qu'en pensez-vous ?

## Entrée pour un tour de jeu
* Envisagez d'inclure le taux de régénération d'énergie de chaque pulsar dans les données du tour.

Merci encore.
