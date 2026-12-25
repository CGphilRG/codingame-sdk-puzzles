Merci pour la mise à jour et les explications. Les problèmes restants concernent les graphismes et l'IA par défaut.

## Affichage

* La partie de démonstration au lancement utilise encore les anciennes couleurs pour les pentagrammes neutres. Merci de mettre la démo à jour.

* Les pentagrammes contrôlés par les bleus et les pentagrammes neutres sont désormais bien distincts, ce qui est une bonne chose. Cependant, la couleur des pentagrammes neutres est assez proche de celle de la grille. Un arrière-plan plus sombre pourrait-il aider ? Ou bien des icônes de pentagramme plus opaques permettraient-elles d'éviter que la couleur de fond ne transparaisse autant ?

## Tests en jeu

* J'ai lancé une partie dans chaque ligue :

Wood 3 : https://www.codingame.com/replay/950268621  
Wood 2 : https://www.codingame.com/replay/950269017  
Wood 1 : https://www.codingame.com/replay/950269514

Comme indiqué lors de mon dernier retour, la partie peut facilement se retrouver bloquée lorsque les deux IA par défaut cherchent à capturer le pentagramme central. Le problème apparaît toujours dans les parties d'exemple Wood 3 et Wood 2.

Dans la partie d'exemple Wood 1, la situation semble légèrement meilleure : certains sbires se sont d'abord dirigés vers un autre pentagramme neutre. Ils ont toutefois semblé abandonner cet objectif pour se rediriger vers le Sanctum central.

Que penseriez-vous des changements suivants pour l'IA par défaut ?

1. Attribuer une cible à chaque sbire et le laisser la poursuivre jusqu'à ce que la situation change. Parmi les cibles possibles :
   - Capturer un pentagramme neutre.
   - Capturer un pentagramme ennemi.
   - Protéger un pentagramme allié.
   - Attaquer le Sanctum ennemi.

   Cela devrait empêcher les sbires de changer constamment de direction et aider à répartir leurs déplacements sur le plateau.

2. Si un sbire ne parvient pas à progresser vers sa cible parce que d'autres sbires lui bloquent le passage, lui permettre de temps en temps de reconsidérer son objectif.

3. Augmenter les chances qu'un sbire vise un pentagramme qui n'est pas au centre en début de partie (par exemple, 50 %), puis réduire progressivement cette probabilité jusqu'à 20 % au fil de la partie.

J'espère que ces changements permettront d'atteindre trois objectifs :

- Éviter l'immobilisme stratégique : si les deux joueurs se concentrent sur le pentagramme central, les autres pentagrammes restent inoccupés, ce qui limite les gains de gemmes, les lieux d'invocation et les itinéraires alternatifs.

- Éviter l'immobilisme des déplacements : si les deux joueurs convergent sans cesse vers les mêmes cases, des blocages se créent et deviennent de plus en plus difficiles à résoudre à mesure que le plateau se remplit.

- Apporter davantage de variété et d'imprévisibilité au comportement de l'IA par défaut.

Merci encore.
