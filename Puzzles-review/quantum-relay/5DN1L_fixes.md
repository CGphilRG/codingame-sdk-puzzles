Toutes les remarques de **5DN1L** sur **Quantum Relay** ont été appliquées, testées (`8/8` tests JUnit 5 + `15/15` seeds simulées : `5-0` Wood 3, `5-0` Wood 2, `4-1` Wood 1), poussées sur GitHub (`7dfc28d`) et publiées sur CodinGame (**Build `1886` → `ready`**, **v12**, preview IDE : https://www.codingame.com/ide/demo/1605690daf156413f9393afba6e22199f0011bc) :

### 1. Gameplay, Viewer & Referee ([Pulsar.java](file:///Users/display/PycharmProjects/Fall-Challenge-2026/quantum-relay-sdk/src/main/java/com/codingame/game/Pulsar.java), [Referee.java](file:///Users/display/PycharmProjects/Fall-Challenge-2026/quantum-relay-sdk/src/main/java/com/codingame/game/Referee.java))
- **Rééquilibrage dynamique & Pulsars instables** :
  - Nouveaux réservoirs et placement contesté (`36/65` au centre, `30/60` pour la paire médiane rapprochée de l'axe central, `48/60` sur les flancs, avec espacement minimal garanti `>= 420` px entre Pulsars).
  - Ajout des **Quantum Flux Shifts** au début des tours `21`, `41`, `61` et `81` : permutation symétrique des taux `regenRate` (`2` à `6`) et pic de `+10` d'énergie sur les Pulsars en sursaut (`regenRate >= 5`), incitant les bots à surveiller l'épuisement et redéployer leurs drones.
- **Récolte simultanée 100 % symétrique (`resolveEnergyFlow()`)** : calcul par équipe de la demande acheminable sur chaque Pulsar ; si `demand0 + demand1 > energy`, attribution proportionnelle `floor(energy * teamDemand / (demand0 + demand1))` (reste indivisible conservé dans le Pulsar, récompensant `OVERCHARGE` en 2:1 sans biais premier joueur).
- **Entrée `regenRate`, Viewer & Bots** : ajout de `regenRate` en 5ᵉ entier par Pulsar en entrée de tour (`pulsarId px py energy regenRate`), affichage `<energy> (+<regenRate>)` dans le viewer, et mise à jour des `Boss.java` locaux ainsi que de [Agent1.java](file:///Users/display/PycharmProjects/Fall-Challenge-2026/quantum-relay-sdk/src/test/java/Agent1.java) / [Agent2.java](file:///Users/display/PycharmProjects/Fall-Challenge-2026/quantum-relay-sdk/src/test/java/Agent2.java).

### 2. Énoncés ([statement_en.html.tpl](file:///Users/display/PycharmProjects/Fall-Challenge-2026/quantum-relay-sdk/config/statement_en.html.tpl) & [statement_fr.html.tpl](file:///Users/display/PycharmProjects/Fall-Challenge-2026/quantum-relay-sdk/config/statement_fr.html.tpl) + `level1/2/3` + `welcome_*.html`)
- **Noms des ligues** : `welcome_*.html` mis à jour en **Wood 2 / Wood 1** (*Bois 2 / Bois 1*).
- **Mouvement & Collisions** : précision que les drones se déplacent en **ligne droite**, n'entrent jamais en collision avec d'autres drones, Pulsars ou Vaisseaux-Mères, et que plusieurs entités (alliées ou adverses) peuvent occuper exactement les mêmes coordonnées.
- **Liaisons Relais Laser (`LINK`)** : précision que les faisceaux sont des segments rectilignes, qu'une commande `LINK`/`OVERCHARGE` ne s'applique **que pour le tour courant** (documentation du repli auto-link si `LINK` est omis), et que plusieurs drones alliés peuvent se relier à une même cible en partageant sa bande passante sortante sans interférence entre alliés.
- **Quantum Beam Interference** :
  - Correction exacte de la ponctuation sans parenthèses : `Normal vs Normal, or Overcharged vs Overcharged:`.
  - Reformulation exacte : `while the Overcharged beam's bandwidth is halved to 6!` (et équivalent FR), avec précision sur les extrémités partagées et les croisements multiples.
- **Récolte, Protocole & Contraintes** : documentation de la récolte simultanée, des **Quantum Flux Shifts**, de `regenRate` dans l'entrée de tour, et des bornes `0 <= energy <= 65` et `2 <= regenRate <= 6`.

### 3. Stub ([stub.txt](file:///Users/display/PycharmProjects/Fall-Challenge-2026/quantum-relay-sdk/config/stub.txt))
- Ajout de `regenRate:int` sur la boucle de lecture des Pulsars (`loop pulsarCount read pulsarId:int px:int py:int energy:int regenRate:int`) et description associée dans `INPUT`.

---

> [!NOTE]
> **Réponse à partager avec 5DN1L sur son retour gameplay en Wood 1** :
> 1. **Impression sur la 1ʳᵉ partie** : confirmer que son constat était juste (réservoirs trop généreux et régénération statique favorisant les chaînes statiques sans contestation).
> 2. **Ajustements déployés** : présenter les Pulsars médians recentrés, la récolte simultanée symétrique, l'instabilité via les **Quantum Flux Shifts** (tours `21/41/61/81`), et l'ajout de `regenRate` en entrée pour encourager le redéploiement et les duels d'interférences en milieu/fin de partie.
