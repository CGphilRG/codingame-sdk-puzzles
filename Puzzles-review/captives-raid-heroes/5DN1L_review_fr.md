Merci d’avoir entièrement réécrit l’énoncé. Il est désormais plus facile à comprendre, et j’ai une meilleure idée de la manière de poursuivre sa restructuration.

En général, il serait préférable d’utiliser des listes et des tableaux partout où cela améliore la lisibilité et la compréhension. Les tableaux sont particulièrement utiles pour présenter des éléments partageant les mêmes propriétés.

Toutes les sections
* Pensez à remplacer « extract » et « extraction » par « escape ».

* Remplacez toutes les occurrences de « wt » par « weight ».

Vue d’ensemble
* Veuillez harmoniser le titre du jeu avec celui utilisé dans l’énoncé. Deux versions sont actuellement employées :
  - Ironblood: Captive’s Raid - Heroes
  - Captives Raid: Heroes

* Remplacez « —maximizing speed, remaining stamina gems, kills, and looted chests » par «, maximizing the score (see the formula in <i>Victory Conditions</i>) ».

Plateau : zones contre cases de rivière
* Renommez le titre « Board ».

* Supprimez « Do not confuse Zones with River Tiles: ».

* Déplacez l’explication sur les cases de rivière vers la section « Overlord Economy ».

* Déplacez le point sur la ligne de vue de la section 5 vers cette section. Supprimez également « (zoneType = 1) » pour éviter les répétitions.

Unités et caractéristiques
* Si les archétypes des Héros de départ sont fournis dans l’entrée d’initialisation et peuvent varier d’un cas de test à l’autre, veuillez le préciser dans le paragraphe introductif de cette section.

* Ajoutez « Tier » après « Melee / Ranged ».

* Remplacez « Max Carry » par « Max Weight ».

* Séparez « Skill & Starter Item » en deux colonnes distinctes : « Skill » et « Starter Item ».

* Les objets de départ ne sont mentionnés qu’une seule fois dans l’énoncé. À quoi servent-ils pendant la partie ?

* Le poids des objets de départ compte-t-il dans le poids maximal du Héros ? Est-ce en contradiction avec l’encombrement initial, qui vaut toujours maxWeight - 2 ?

* Déplacez l’explication sur l’encombrement dans cette section.

  - Vous pouvez remplacer « encumbrance » par « current weight », plus facile à comprendre, ou conserver « encumbrance » en ajoutant une définition.

  - Réécrivez « (-1 free move, -2 at maxWeight; Captive = wt 3) » sous forme de phrases complètes et en deux points distincts.

* Unités de l’Overlord : présentez les données dans un nouveau tableau sous la section « Overlord Economy ».

Sections 4 à 7
* Veuillez restructurer ces sections comme suit :

4. Hero Actions [utilisez une liste ; utilisez <var> et <const> pour mettre le texte en forme si nécessaire]
   - STANCE heroId stance
     + Définit la posture de heroId avant toute autre action. (La posture par défaut est ACTIVE.)
     + stance peut prendre la valeur ACTIVE ou REST.
     + ACTIVE permet de récupérer… [reprendre le texte original]
     + REST permet de récupérer… [reprendre le texte original, mais préciser que les gemmes récupérées passent de la fatigue à la réserve]
     + Aucun coût
   - MOVE heroId zoneId
     + Déplace heroId vers une zone voisine, connectée et non saturée (zoneId).
     + Coût en points de mouvement :
       * SCOUT : gêne
       * Autres unités : 1 + gêne
       où la gêne correspond au nombre d’ennemis éveillés dans la zone d’origine du Héros.
     + Les points de mouvement sont d’abord déduits de freeMove, puis des gemmes de réserve.
   
   - MELEE heroId enemyId gems
     + Dépense des gemmes de heroId pour frapper enemyId dans la même zone.
     + Consultez les mécaniques de combat de la section 5.
   - RANGED heroId enemyId gems
     + Dépense des gemmes de heroId pour tirer sur enemyId dans sa ligne de vue.
     + Consultez les mécaniques de combat de la section 5.
   - MANIP heroId
     + Fouille une Cabane non fouillée pour récupérer le Captif ou ouvrir un Coffre. [Remarque : j’ai supprimé « ground item », car poiKind vaut soit Hut soit Chest. Corrigez-moi si je me trompe.]
     + Coût : 1 gemme
   - DROP heroId
     + heroId lâche l’objet le plus lourd qu’il transporte pour réduire son poids, ou fait exploser un Orbe explosif.
     + Aucun coût
   - WAIT
     + Termine le tour sans effectuer d’autres actions de Héros.
     + Aucun coût

5. Gems & Combat
   - Gems (Stamina Gems)
     + Chaque Héros possède un ensemble de gemmes divisé en :
       * reserve : gemmes dépensables.
       * fatigue : gemmes dépensées pouvant être récupérées.
       * wounds : gemmes définitivement perdues.
     + Les dégâts ennemis non bloqués déplacent des gemmes vers wounds, en prenant d’abord celles de reserve, puis celles de fatigue.
     + Lorsqu’un Héros ne possède plus aucune gemme restante, il meurt et lâche le Captif (s’il en transporte un) dans sa zone.
   - Limites d’effort
     + Chaque tour, chaque Héros ne peut pas dépenser plus que les quantités suivantes :
       * 2 pour MOVE.
       * 2 pour MANIP.
       * exertMelee pour MELEE.
       * exertRanged pour RANGED.
   - Combat
     + La quantité de gemmes dépensée et le niveau de l’arme déterminent le nombre de coups réussis :
       |Tier d’arme|coups|
       |Jaune (1)|gemmes + (1 si gemmes ≥ 3)
       [ajoutez ici les lignes Orange et Rouge]
     + Dégâts infligés = max(0, coups − armure de la cible).

6. Coffres
   L’ouverture d’un Coffre produit le butin suivant :
   |Butin|Poids|Effet|
   [ajoutez une ligne par objet ici]
   [Veuillez préciser comment le joueur sait quel objet est obtenu à l’ouverture d’un Coffre.]

7. Overlord Units and Economy
   [Statistiques des unités de l’Overlord sous forme de tableau.]
   [Cases de rivière et dragage.]
   [Gemmes de l’Overlord.]

8. Order of Events
   [Conservez les étapes actuelles.]
   [Parlez des actions invalides ici ; je ne comprends pas non plus ce que signifie « invalid preconditions ».]

   Étape 1
   - Supprimez « recovering stamina gems from fatigue to reserve) », cette mécanique ayant été déplacée vers la nouvelle section 4.
  
   - « ordered » signifie-t-il « commanded » ou « executed in the order submitted » ?

9. Viewer
   [Parlez du RENDER MODE.]

Section Input, Stub & code du jeu
* Remplacez « NESW bits » par « les quatre chiffres binaires représentent respectivement le Nord, l’Est, le Sud et l’Ouest ».

* Pensez à renommer la variable « aliveModels » en « aliveUnits ».

* Remplacez la variable « slumbering » par « hindrance », c’est-à-dire slumbering = 0 devient hindrance = 1, et slumbering = 1 devient hindrance = 0.

* Séparez la description de activeEnemyCount de celle des variables ennemies.

* Séparez la description de poiCount de celle des variables POI.

Certains des points ci-dessus s’appliquent également à la version Overlord du puzzle.

Nous ne sommes pas tout à fait encore à l’étape de simplification, car plusieurs aspects des mécaniques du jeu nécessitent encore des clarifications.

Merci.