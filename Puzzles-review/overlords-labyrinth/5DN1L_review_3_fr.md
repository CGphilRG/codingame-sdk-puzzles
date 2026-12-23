Nous y sommes presque !

Règles
* Veuillez mettre « height » et « width » en forme avec <var>.

Ordre de résolution d'un tour et score
* Attaques simultanées, premier point

  - Veuillez ajouter «, ignorant les murs fins» après «≤ Range», puis retirer «and ignoring thin walls» des parenthèses.

  - (Aucune modification de l'énoncé n'est requise.) Si plusieurs serviteurs attaquent le Sanctum adverse au cours du même tour et ramènent collectivement ses PV à 0, le score accordé est-il toujours égal à 2 × la somme de leurs valeurs ATK, même si cela dépasse les PV restants du Sanctum au début du tour ? Autrement dit, le score est-il indépendant des dégâts réellement nécessaires pour détruire le Sanctum, sans être limité par ses PV restants ?

Sortie pour un tour de jeu
* Veuillez remplacer « on your HUD » par « in the viewer ».

* Veuillez ajouter « and cannot contain semicolons » après « up to 28 characters ».

* Veuillez mettre l'exemple en forme avec <action> au lieu de <code>.

Visualiseur
* Le nouveau Sanctum se distingue bien d'un Pentagramme ordinaire, ce qui est positif. En revanche, un Pentagramme neutre ressemble encore à un Pentagramme contrôlé par l'équipe bleue. (Cela concerne uniquement le mode RPG SPRITES ; le mode Geometric Debug est correct.)

* Le cercle aux couleurs de l'équipe qui entoure chaque serviteur n'est que partiellement visible, ce qui rend difficile l'identification de l'équipe, surtout lorsque le jeu n'est pas affiché en plein écran.

Envisagez des moyens de rendre la couleur de l'équipe plus visible, par exemple en réduisant légèrement la taille du serviteur afin que le cercle entier soit visible.

Arbitre
* Veuillez apporter les modifications suivantes à tous les messages de la console et de fin de partie :

  - Mettre « pentagram » et « gems » en majuscule initiale : « Pentagram » et « Gems ».

  - Remplacer « dmg » par « damage ».

  - Remplacer « pts » par « points ».

* Pourquoi existe-t-il deux messages « SUMMON ignored » différents : « Pentagram occupied » et « Pentagram still occupied » ?

* La gestion de l'arbitre est-elle cohérente avec l'énoncé, qui précise que toutes les commandes SUMMON ne sont résolues qu'après la résolution de toutes les commandes ACTIVATE ?

Tests en jeu
* J'ai lancé plusieurs parties en Wood 1 avec deux copies de l'IA par défaut l'une contre l'autre. Il semble que, après plusieurs tours, la partie puisse facilement être bloquée, car les deux joueurs essaient constamment de rejoindre la même case (le Sanctum central), ce qui annule leurs mouvements à cause des règles de collision. Voici une partie illustrative : https://www.codingame.com/replay/946987899

Vous pourriez donner à un serviteur une chance (par exemple 20 %) de choisir comme destination un autre Pentagramme neutre. Cela permettrait aussi d'ajouter un peu d'aléatoire et d'imprévisibilité au comportement de l'IA par défaut.

Merci encore.

P.-S. Au cas où vous les auriez manquées, j'ai aussi passé en revue Chrono-Tactics et Proving Grounds of Nerdna.
