Nous approchons de la finalisation de la contribution !

En réponse à votre commentaire :
> Fin prématurée anticipée supprimée dans les ligues Bois 2 et Bois 1 (il s'agissait d'un contrôle mathématique anticipé du score qui ignorait les bonus d'élimination des escouades ; il est désormais limité à la ligue Bois 3).

Je ne trouve aucune règle dans l'énoncé permettant à la partie de se terminer prématurément alors que les deux joueurs ont encore des unités survivantes. Veuillez soit documenter la règle de fin anticipée pour Bois 3, avec sa condition précise, soit supprimer également ce comportement en Bois 3.

Poussée tactique
* Remplacer « même tour : » par « même tour. »

* Remplacer « Comme toutes les poussées sont validées avant l'application des effets, si » par « Si ».

* La règle selon laquelle les poussées sont exécutées séquentiellement (dans l'ordre des identifiants des unités poussantes) semble contredire la règle concernant les poussées d'unités adjacentes, puisque cette dernière semble supposer une résolution simultanée. Par exemple, si au cours du même tour, A pousse B, B pousse A, et que la poussée de A est exécutée en premier, il semble que deux issues soient possibles :

  - B est déplacé : A et B ne sont plus adjacents. La PUSH de B, précédemment validée, peut-elle encore être exécutée ?

  - B reste à sa place mais est étourdi : la PUSH de B, précédemment validée, peut-elle encore être exécutée ? Je comprends que l'étourdissement augmente uniquement le temps de recharge et n'a pas d'autre effet.

* Pendant l'étape 3, une unité peut-elle être éliminée avant d'exécuter son action spéciale PUSH ou BOMB ? Dans ce cas, l'action spéciale est-elle toujours exécutée, ou annulée lors de l'élimination ?

Effondrement de l'anneau Chrono-Storm
* Puisque la contrainte « largeur ≥ hauteur » est déjà spécifiée, `min(width, height)` est toujours égal à `height`. La formule peut donc être simplifiée en conséquence.

Capture des balises & Score
* Il peut arriver qu'une unité se déplace sur une Chrono-Beacon neutre puis soit éliminée ou poussée par une autre unité au cours du même tour, ou qu'une unité se déplace sur une Chrono-Beacon contrôlée par l'adversaire puis soit éliminée ou poussée.

La capture de la balise et le transfert de propriété sont-ils déterminés à partir de l'état du plateau à la fin du tour ? Si oui, veuillez ajouter « À la fin de chaque tour » avant « Une unité se tenant ». Dans le cas contraire, veuillez préciser les règles exactes.

Actions inexécutables
* Dans le paragraphe d'introduction :

  - Remplacer « commandes en double ou à la fois BOMB et PUSH » par « commandes de mouvement multiples ou actions spéciales multiples ».

  - Retirer les parenthèses.

  - Déplacer « Les actions syntaxiquement valides mais inexécutables ne provoquent pas la défaite : » pour en faire le deuxième paragraphe de cette section.

Entrée pour un tour de jeu
* (Facultatif) Pensez à fournir les scores actuels des deux joueurs en entrée. (Il est également possible de préférer laisser les joueurs gérer eux-mêmes leurs scores.)

Section « Source Code » de l'énoncé
* Remplacer « , viewer and starter bots » par « and viewer » si aucun code source de bots de démarrage ne sera fourni sur GitHub.

Viewer
* Les parties de démonstration de la séquence d'ouverture dans le viewer utilisent encore les anciennes polices. Veuillez les mettre à jour.

* Le cadre noir derrière le texte « CHRONO-STORM COMPLETE (INNTER SANCTUARY SAFE) » est trop étroit, ce qui fait apparaître une partie du texte à l'extérieur du cadre.

Arbitre
* `formatErrorMessage` est utilisé inutilement pour le message « MOVE out of bounds ignored », qui apparaît donc en rouge dans la console. (À titre de comparaison, le message « PUSH is out of bounds » n'apparaît pas en rouge.)

* `formatSuccessMessage` est utilisé pour le message « Chrono-Storm degrades outer ring », qui apparaît donc en vert dans la console. Comme il ne s'agit pas d'un message de réussite, il ne devrait pas être formaté ainsi.

Tests de jeu
* J'ai lancé plusieurs parties dans chaque ligue avec deux copies de l'IA par défaut confrontées l'une à l'autre. Quelques parties sont restées bloquées dans le même état (jusqu'au tour 120 en Bois 3 et Bois 2, ou jusqu'à ce que l'effondrement de l'anneau Chrono-Storm modifie l'état en Bois 1).

  Bois 3 : https://www.codingame.com/replay/956022527
  Bois 2 : https://www.codingame.com/replay/956022864
  Bois 1 : https://www.codingame.com/replay/956015162

  La raison semble être que, même lorsque les unités n'avaient pas la même destination MOVE, l'arbitre déterminait que leurs premiers déplacements le long des chemins praticables les plus courts les feraient entrer sur la même case ou échanger leurs positions. Par conséquent, leurs mouvements étaient annulés et ils ne bougeaient simplement pas.

  Il s'agit simplement d'une observation, mais il pourrait être utile d'envisager une modification du comportement de l'IA par défaut afin d'éviter ces impasses de déplacement, sans changer la manière dont l'arbitre calcule les chemins praticables les plus courts.

Merci.
