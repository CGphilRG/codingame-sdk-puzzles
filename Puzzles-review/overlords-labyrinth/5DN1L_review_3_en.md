I think we're nearly there!

Rules
* Please format "height" and "width" using <var>.

Turn Resolution Order & Scoring
* Simultaneous Attacks, first point

  - Please add ", ignoring thin walls" after "≤ Range", and then remove "and ignoring thin walls" from inside the brackets.

  - (No statement change is required.) If multiple minions attack the enemy Sanctum during the same turn and collectively reduce its HP to 0, is the score awarded always 2 × the sum of their ATK values, even if this exceeds the Sanctum's remaining HP at the beginning of the turn? In other words, is the score independent of the actual damage needed to destroy the Sanctum, with no cap based on its remaining HP?

Output for One Game Turn
* Please change "on your HUD" to "in the viewer".

* Please add "and cannot contain semicolons" after "up to 28 characters".

* Please format the example using <action> instead of <code>.

Viewer
* The new Sanctum looks distinct from an ordinary Pentagram, which is good. However, a neutral Pentagram still looks like a Blue-controlled Pentagram. (This concerns RPG SPRITES mode only; Geometric Debug mode looks fine.)

* The team-coloured circle that surrounds each minion is only partially visible, making it difficult to see which team it belongs to, especially when playing in non-fullscreen mode.

Consider ways to make the team colour more visible, e.g. by slightly reducing the minion size so that the entire circle is visible.

Referee
* Please make the following changes in all console and game-end messages:

  - Capitalise "pentagram" and "gems" as "Pentagram" and "Gems" respectively.

  - Change "dmg" to "damage".

  - Change "pts" to "points".

* Why are there two different "SUMMON ignored" messages: "Pentagram occupied", and "Pentagram still occupied"?

* Is the referee's handling consistent with the statement, which specifies that all SUMMON commands are resolved only after all ACTIVATE commands have been resolved?

Play-testing
* I ran several games in Wood 1 with two copies of the default AI playing against each other. It appears that, after several turns, the game can easily get stuck, because both players repeatedly try to move to the same tile (the central Sanctum), causing their movements to be cancelled due to the collision rules. Here's an example game: https://www.codingame.com/replay/946987899

Perhaps you could give a minion a chance (say 20%) of choosing a different neutral Pentagram as its destination instead. This also helps introduce some randomness and unpredictability into the default AI's behaviour.

Thanks again.

P.S. In case you missed, I've also reviewed Chrono-Tactics and Proving Grounds of Nerdna.