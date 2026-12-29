Nous approchons de la finalisation de la contribution !

La mise à jour de l'IA semble excellente. Dans certaines parties, les unités tournent simplement en rond, capturant tour à tour les Chrono-Balises des adversaires. C'est très amusant et cela me fait sourire 😁

Le seul problème restant concerne Poussée tactique.

Votre formulation révisée précise si les actions spéciales survivent aux effets d'une PUSH, mais elle n'explique pas suffisamment comment s'effectue l'exécution séquentielle des PUSH lorsque l'unité pousseuse elle-même a été déplacée, par exemple dans une situation de PUSH mutuel.

La validation est une condition préalable à l'exécution d'une PUSH ; elle ne décrit pas comment une PUSH déjà validée est ensuite exécutée.

Pourriez-vous vérifier l'interprétation suivante et, si elle est correcte, vous en servir pour restructurer la section Poussée tactique ?

Remarque 1 : La première partie reste inchangée jusqu'à « mis à 2 ». Certaines parties restantes peuvent ressembler à la version actuelle, mais il existe quelques différences.

Remarque 2 : Les poussées entre unités adjacentes ne constituent plus un cas particulier et ne sont donc pas mentionnées séparément.
-----
Toutes les commandes PUSH… mis à 2.

Pour chaque PUSH valide visant une unité, la cible et les coordonnées de sa destination sont déterminées pendant la validation :
* La cible est l'unité alliée ou adverse située en (tx, ty).
* La destination se trouve à une case au-delà de la cible, dans la direction allant de l'unité pousseuse vers la cible.

Les poussées validées sont ensuite exécutées dans l'ordre des identifiants des unités pousseuses (unités du joueur 0, puis unités du joueur 1). Cependant :
* Si une unité active a été éliminée avant l'exécution de sa propre action spéciale (PUSH, ou BOMB à l'étape suivante), cette action est annulée.
* Si la cible a été éliminée avant l'exécution de la PUSH, la PUSH est annulée.

Chaque PUSH agit sur sa cible et utilise sa destination déterminée pendant la validation, même si l'unité pousseuse ou la cible a depuis bougé. Il existe trois résultats possibles :
* Si elle est poussée dans un pilier (#) ou sur une autre unité, la cible reste à sa place et son temps de recharge augmente de 2.
* Si elle est poussée dans le vide (0) ou hors de la grille, la cible est éliminée. Si elle appartenait à l'adversaire, l'unité pousseuse obtient un bonus de +15 points !
* Sinon, la cible est déplacée vers sa destination.
-----

Merci.
