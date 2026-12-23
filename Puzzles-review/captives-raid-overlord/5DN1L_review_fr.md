Je trouve l’énoncé extrêmement difficile à suivre et à comprendre. Il contient des descriptions fragmentées de détails d’implémentation, sans véritable logique apparente.

Je suggérerais de restructurer l’énoncé afin d’expliquer le jeu de façon plus accessible aux joueurs. Par exemple :

1. Vue d’ensemble : rôle du joueur, adversaires, objectif, durée de la partie

2. Plateau : zones, connexions, capacités (de préférence présentées sous forme de tableau plutôt que de listes à puces)

3. Unités : types, caractéristiques

4. Ordre des événements : déroulement de chaque tour

5. Combat et déplacement : mécaniques, règles

6. Économie de l’Overlord : gestion des gemmes

7. Actions : actions disponibles, effets

8. Éléments habituels : conditions de victoire, conditions de défaite, entrée, sortie, contraintes, crédits

* J’ai utilisé le mot « units », mais « entities » fonctionnerait aussi. Je suppose que c’est ce que vous entendez par « models ».

* Je ne suis pas non plus certain que « tile » et « zone » désignent la même chose. Si ce n’est pas le cas, leur distinction doit être clairement expliquée.

Description des zones et entrée
* Zones, ligne de vue et obstruction : veuillez supprimer « (nNorth, nEast, nSouth, nWest; -1 means a blocked wall) ».

* Pour l’entrée, envisagez d’utiliser uniquement les coordonnées (sans identifiants de zone) pour identifier les zones, et des 1 et des 0 pour représenter les connexions. Par exemple, au lieu de :

10 4 1 0 4 11 16 -1

indiquez :

4 1 0 1 1 1 0
ou
4 1 0 1110

Ici, 1 et 0 indiquent respectivement la présence ou l’absence d’un chemin dans chaque direction.

Je préfère ce dernier format (représentation binaire sur 4 bits), car il réduit le nombre de variables.

Score
* Combien de scores distincts peut-on raisonnablement obtenir ?

* Dans quelle mesure les pondérations de la formule de score actuelle permettent-elles de distinguer les différentes performances ?

Contraintes
* Veuillez énumérer une contrainte par ligne.

Cas
* Certains cas sont actuellement utilisés à la fois comme cas de test et comme validateurs. Veuillez les modifier afin que chaque cas serve soit de cas de test, soit de validateur, puis créez un cas similaire pour le compléter.

Certains de ces points s’appliquent probablement également à votre autre puzzle d’optimisation.

Des risques subsistent concernant un trop grand nombre de variables et des descriptions insuffisantes. Toutefois, après restructuration de l’énoncé, il sera beaucoup plus facile d’identifier quelles mécaniques sont réellement trop complexes, quelles variables sont redondantes et quelles informations peuvent être masquées au joueur sans compromettre ses décisions stratégiques. Cela devrait être la prochaine étape, mais je recommande d’attendre la fin de la restructuration.

Merci.