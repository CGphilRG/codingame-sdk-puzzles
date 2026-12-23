# Revue 2 de 5DN1L — Overlord's Labyrinth

Merci d'avoir pris le temps de répondre et d'intégrer mes suggestions ! J'ai examiné la contribution mise à jour et voici les points qui restent :

## Règles
* Remplacez le paragraphe actuel par les trois paragraphes suivants :

La bataille se déroule dans un <const>labyrinthe 11</const>×<const>11</const> à symétrie de rotation, délimité par des murs extérieurs sur ses quatre côtés. Les coordonnées suivent la convention habituelle d'une grille : <var>x</var> augmente vers la droite, <var>y</var> augmente vers le bas et <const>(0, 0)</const> est le coin supérieur gauche.

Le labyrinthe est doté de <const>5</const> Pentagrammes d'invocation, dont <const>2</const> servent également de Sanctums d'Overlord. Chaque Sanctum possède <const>40</const> points de vie (HP) et se trouve en <const>(1, 5)</const> et <const>(9, 5)</const>.

Toutes les cases sont praticables, y compris les deux Sanctums. Les bords des cases peuvent contenir des <b>murs fins</b> qui bloquent uniquement les <b>déplacements</b> ; la portée de combat est déterminée par la distance de Manhattan et ignore les murs fins.

(Notes :

1. J'ai supposé que les deux Sanctums doivent également être des Pentagrammes.

2. J'ai retiré l'explication de l'encodage des murs, car elle est davantage adaptée à la section Input.)

## Gemmes d'énergie et légions de serviteurs
* Les commandes des deux joueurs étant résolues simultanément, peut-on supprimer « (and Player 0 before Player 1) » ?

* Commencez deux nouveaux paragraphes par :
  - Commands on a turn's output line
  - Here, ATK

* Apportez les modifications suivantes :

  (introduction)
  - multiple SUMMON and ACTIVATE commands => multiple commands
  - while you have Gems => as long as you have enough Gems to cover their costs

  (SUMMON)
  - Ajoutez un nouveau paragraphe :

Attempting to summon multiple minions onto the same Pentagram in one turn summons only the first and ignores the rest.

  (ACTIVATE)
  - Retirez « (HOUND, GUARD or WRAITH) ».
  - Remplacez « unblocked-wall » par « movement ».
  - Remplacez la dernière phrase (« At most… in place ») par les deux nouveaux paragraphes suivants :

Minions summoned during the current turn cannot be activated until the following turn.

If two minions attempt to enter the same tile or swap positions, or if a minion attempts to enter a tile occupied by a stationary minion, the movements are cancelled.

## Combat et score de fin de tour
* Renommez cette section « Turn Resolution Order & Scoring ».

* Ajoutez une première étape décrivant la résolution (simultanée ?) des commandes `SUMMON` et `ACTIVATE` des deux Overlords.

* Capture des Pentagrammes : remplacez le paragraphe actuel par :

A minion standing on a Pentagram at the end of the previous phase captures it for its owner; merely passing through it does not. Once captured, the Pentagram remains under that owner's control even after the minion moves away or dies, until an enemy minion stands on it, transferring ownership.

* Attaques simultanées :
  - (Wood 3 uniquement) Ajoutez « and ignoring thin walls » après « when standing on it ».

  - Remplacez :

simultaneously (using pre-combat HP before any removals, so kill order never prevents a minion from attacking). Minions do not require an ACTIVATE command to attack:

par :

simultaneously; all minions remain able to attack even if they would be killed during this phase, as all removals occur in the next phase.

  - Remplacez « awards » par « the minion's owner is awarded ».

* Suppressions : remplacez « awards +5 points to the opposing Overlord » par « the enemy Overlord is awarded +5 points per removal ».

* Remplacez les deux occurrences de « player » par « Overlord ».

* Points de contrôle des Pentagrammes : ajoutez « per turn » après « +2 points ».

## Invalid & Unexecutable Commands
* Remplacez « -1 score » par « the score becomes -1 ».

* (Wood 2 & Wood 1 uniquement) Retirez « WRAITH in Wood 3 ».

* Les commandes ignorées consomment-elles des Gemmes lorsque la raison de l'ignorance est autre qu'une quantité insuffisante de Gemmes ?

Et en Wood 1 uniquement, une commande `ACTIVATE` ignorée consume-t-elle aussi la limite d'activations (si elle est ignorée, par exemple, faute de Gemmes suffisantes) ?

Si les deux réponses sont « non », veuillez préciser que les commandes ignorées ne consomment ni Gemmes ni limite d'activations, en plus de n'entraîner aucune pénalité. Sinon, veuillez clarifier le comportement.

## Defeat Conditions
* Retirez le premier point.

## Initialization Input
* Remplacez « cell's » par « tile's ».

## Input for One Game Turn
* (Facultatif) Envisagez de fournir les scores actuels des deux Overlords en entrée.

## Output for One Game Turn
* SUMMON : retirez « (attempting… rest) ».

* WAIT : remplacez « end your turn without spending Gems » par « do nothing (ignored if other commands are submitted) ».

* Remplacez « while you have Gems » par « as long as you have enough Gems to cover their costs ».

* Reformatez l'exemple pour qu'il corresponde au format utilisé dans vos autres jeux.

* (Facultatif) Il n'y a pas de commande MSG.

## Affichage (facultatif)
* Un Pentagramme / Sanctum contrôlé par le camp rouge est affiché en rouge. Un Pentagramme / Sanctum contrôlé par le camp bleu est censé être bleu, mais sa couleur ressemble beaucoup à celle d'un Pentagramme neutre, rose. En dehors de la couleur, un Sanctum ressemble à un Pentagramme ordinaire.

Envisagez de modifier les couleurs afin de mieux distinguer les états de contrôle, et d'utiliser une icône similaire mais différente pour les Sanctums.

* L'info-bulle d'un Sanctum affiche actuellement seulement « Pentagramme ». Envisagez de la compléter pour identifier explicitement qu'il s'agit aussi d'un Sanctum.

* Envisagez d'ajouter une barre de points de vie pour chaque Sanctum.

## Tests en jeu
* Envisagez d'ajouter les messages suivants :

  - (console et chronologie du viewer) les événements importants.

  - (console) lorsqu'une commande est inexécutable et ignorée.

  - (console) lorsqu'une commande est invalide.

* Vous avez mentionné que vous étudiez la possibilité d'introduire des labyrinthes plus petits ou plus grands, ainsi que des moyens de placer équitablement les Pentagrammes. Où en êtes-vous ?

* Prévoyez-vous de rendre aléatoire l'emplacement des Sanctums ?

Merci encore.
