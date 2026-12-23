Thank you for taking the time to reply and implement my suggestions! I've reviewed the updated contribution and have the following points:

Rules
* Please replace the current paragraph with the three paragraphs below:

The battle unfolds in a rotationally symmetric <const>11</const>×<const>11</const> labyrinth bounded by outer walls on all four sides. Coordinates follow the standard grid convention: <var>x</var> increases to the right, <var>y</var> increases downwards, and <const>(0, 0)</const> is the top-left corner.

The labyrinth is anchored by <const>5</const> Summoning Pentagrams, <const>2</const> of which also serve as Overlord Sanctums. Each Sanctum has <const>40</const> Hit Points (HP), and they are located at <const>(1, 5)<const> and <const>(9, 5)</const>.

Every tile is walkable, including both Sanctums. Tile edges may contain <b>thin walls</b> that block <b>movement only</b>; combat range is determined by Manhattan distance and ignores thin walls.

(Notes:

1. I've assumed both Sanctums must also be Pentagrams.

2. I've removed the explanation of wall encoding, as it's more relevant to the Input section.)

Energy Gems & Minion Legions
* Since both players' commands are resolved simultaneously, "(and Player 0 before Player 1)" can be removed, correct?

* Please start two new paragraphs, starting with:
  - Commands on a turn's output line
  - Here, ATK

* Please make these wording changes:

  (introduction)
  - multiple SUMMON and ACTIVATE commands => multiple commands
  - while you have Gems => as long as you have enough Gems to cover their costs

  (SUMMON)
  - Add a new paragraph:

Attempting to summon multiple minions onto the same Pentagram in one turn summons only the first and ignores the rest.

  (ACTIVATE)
  - Remove "(HOUND, GUARD or WRAITH)".
  - unblocked-wall => movement
  - Replace the final sentence ("At most… in place") with two new paragraphs:

Minions summoned during the current turn cannot be activated until the following turn.

If two minions attempt to enter the same tile or swap positions, or if a minion attempts to enter a tile occupied by a stationary minion, the movements are cancelled.

End-of-Turn Combat & Scoring
* Please rename the section to "Turn Resolution Order & Scoring".

* Please add a first step describing the (simultaneous?) resolution of both Overlords' SUMMON and ACTIVATE commands.

* Pentagram Capture: Please replace the current paragraph with:

A minion standing on a Pentagram at the end of the previous phase captures it for its owner; merely passing through it does not. Once captured, the Pentagram remains under that owner's control even after the minion moves away or dies, until an enemy minion stands on it, transferring ownership.

* Simultaneous Attacks:
  - (Wood 3 only) Please add "and ignoring thin walls" after "when standing on it".

  - Please replace:

simultaneously (using pre-combat HP before any removals, so kill order never prevents a minion from attacking). Minions do not require an ACTIVATE command to attack:

with:

simultaneously; all minions remain able to attack even if they would be killed during this phase, as all removals occur in the next phase.

  - Please change "awards" to "the minion's owner is awarded".

* Removals: Please replace "awards +5 points to the opposing Overlord" with "the enemy Overlord is awarded +5 points per removal".

* Please change both occurrences of "player" to "Overlord".

* Pentagram Control Points: Please add "per turn" after "+2 points".

Invalid & Unexecutable Commands
* Please change "-1 score" to "the score becomes -1".

* (Wood 2 & Wood 1 only) Please remove "WRAITH in Wood 3".

* Do ignored commands consume Gems when the reason for ignoring them is something other than insufficient Gems?

And in Wood 1 only, does an ignored ACTIVATE command still consume the activation allowance (ignored e.g. because of insufficient Gems)?

If both answers are "no", please state that ignored commands consume neither Gems nor activation allowance, in addition to incurring no penalty. Otherwise, please clarify the behaviour.

Defeat Conditions
* Please remove the first point.

Initialization Input
* Please change "cell's" to "tile's".

Input for One Game Turn
* (Optional) Consider providing both Overlords' current scores as input.

Output for One Game Turn
* SUMMON: Please remove "(attempting… rest)".

* WAIT: Please change "end your turn without spending Gems" to "do nothing (ignored if other commands are submitted)".

* Please change "while you have Gems" to "as long as you have enough Gems to cover their costs".

* Please reformat the example to match the formatting used in your other games.

* (Optional) There's no MSG command.

Viewer (all optional)
* A Red-controlled Pentagram / Sanctum is shown in red. A Blue-controlled Pentagram / Sanctum is supposedly shown in blue, but its colour looks very similar to that of a neutral Pentagram, which is pink. Ignoring colour, a Sanctum looks the same as an ordinary Pentagram.

Consider changing the colours to make the ownership states more distinguishable, and using a similar but different icon for Sanctums.

* A Sanctum's tooltip currently displays "Pentagram" only. Consider expanding it to explicitly identify it as a Sanctum too.

* Consider adding an HP bar for each Sanctum.

Play-testing
* Consider adding these messages:

  - (console and viewer's timeline) important events.

  - (console) a command is unexecutable and ignored.

  - (console) an invalid command.

* You mentioned that you were exploring whether to introduce smaller or larger labyrinths, and ways to place Pentagrams fairly. How did that go?

* Are there any plans for random Sanctum locations?

Thanks again.