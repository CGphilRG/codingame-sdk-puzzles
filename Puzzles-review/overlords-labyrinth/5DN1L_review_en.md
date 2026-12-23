# 5DN1L Review — Overlord's Labyrinth

## League
* There doesn't seem to be a way to configure league names in a community puzzle, meaning we're limited to levels or divisions within the Wood league. In that case, I'd suggest updating the names (Wood 2, Wood 1, Bronze+) in the statement and the stub to avoid confusion.
* `leagueLevel`: To avoid confusion, consider using `3` for Wood 3, `2` for Wood 2, and `1` for Wood 1, rather than `1`, `2` and `3` respectively.
  The Gem formula (`5 + leagueLevel + …`) would also need to be adapted to `9 - leagueLevel + …` in both the statement and the game engine.

## All sections
* Please format action parameters using the `<var>` tag, separately from the action name. Example: `<action>SUMMON</action> <var>pentagramId</var> <var>TYPE</var>`.

## Rules
* Please change `"symmetric"` to `"rotational symmetric"`.
* Do thin walls block movement and attacks, or do they affect movement only?
* Can a minion step onto either Sanctum?
* Is the labyrinth always bounded by walls on all four sides?
* Please explain the coordinate system: `<var>x</var>` increases to the right, `<var>y</var>` increases downwards, and `<const>(0, 0)</const>` is the top-left corner.
* Please change the first occurrence of `"HP"` to `"Hit Points (HP)"`.

## Energy Gems & Minion Legions
* Please format `"leagueLevel"` using the `<var>` tag.
* Please remove the `<const>` formatting from `"controlledPentagrams"`.
* Please change `"controlledPentagrams"` to `"number of Pentagrams they control"`.
* Please make `"unspent Gems do not carry over"` a separate sentence, add `"turns"` after `"over"`, and remove the brackets.
* Please state that `"ATK"` is the damage dealt per attack against an enemy minion or the enemy Sanctum.
* How exactly is a Pentagram captured: by stepping onto it or by ending movement on it? Is passing through it (and not ending on it) sufficient?
* Does a minion retain control after moving away? If a minion dies while standing on a Pentagram, does that affect ownership?
* Can a minion capture an enemy-controlled Pentagram?
* Can multiple minions occupy the same tile? What happens if multiple minions attempt to move onto the same tile during the same turn?
* Can minions move through other minions?
* Just to confirm: a minion does nothing, even when adjacent to the enemy Sanctum, unless an `ACTIVATE` command is issued for it, correct?
* If a minion can stand on an enemy Sanctum, does that count as being adjacent to it for the purposes of `ACTIVATE`?
* If `ACTIVATE` requires a minion to be horizontally or vertically adjacent to its target, please add `"orthogonally"` before `"adjacent"`.
* Does `ACTIVATE` apply to `WRAITH`s as well? If so, must a `WRAITH` be orthogonally adjacent to the enemy Sanctum to attack it?
* Wood 1:
  - Please remove the new-league indicator formatting for `WRAITH`.
  - Please add `"cost"` before `"1 Gem for 1st"`.
* Please clarify whether commands are processed sequentially in the order they appear in the output.

## End-of-Turn Combat & Scoring
* Please clarify what constitutes an active minion. Does this mean any living minion, or must a minion have been activated during the current turn? Is a minion summoned during the current turn considered active immediately?
  *(Reviewer note: "I assume the intended meaning is a living minion that has already been summoned in previous turns, consistent with the use of 'active minions' in the 'Input for One Game Turn' section.")*
* What does `"weakest enemy minion"` mean: the minion with the lowest current HP or the lowest maximum HP? How are ties resolved?
* Just to confirm: attacks are resolved simultaneously before removing any killed minions, so the order in which minions are processed does not affect the final combat outcome. In particular, a minion cannot be killed before it gets to attack during the same combat phase. Correct?
* Does the referee handle the situation where both Sanctums are destroyed during the same turn, ensuring that the match is not terminated prematurely before both outcomes are resolved?

## New section after "End-of-Turn Combat & Scoring"
* Please specify:
  - Invalid commands are commands that do not follow the required syntax.
  - Unexecutable commands are valid commands that cannot be executed because their conditions are not met (e.g. not enough Gems for a command).
* Then clarify how they're handled. For example, does an invalid command cause the player to lose the game, while an unexecutable command is simply ignored?

## Game Input
* Please rename this section to `"Game Protocol"`, since it covers both input and output.

## Input for One Game Turn & Stub
* The labyrinth doesn't seem to change during a game. If that's the case, it could be provided in the Initialization Input rather than being repeated every turn.
* `Next pentagramCount lines`: Please add descriptions for the variables, following the same format as the descriptions in `"Next minionCount lines"`.
* Please change `"on the board"` to `"in the labyrinth"`, or simply remove the phrase, since the location is already understood.

## Output for One Game Turn
* Please change `"(or WAIT)"` to `", or WAIT"`.
* Please rewrite this section in a similar style to the one in Chrono-Tactics, providing a brief description of each action, such as:
  - `SUMMON pentagramId TYPE` to summon a minion of type `TYPE` (`HOUND` or `GUARD`) on `pentagramId`.
* Can a player issue multiple `SUMMON` or `ACTIVATE` commands (`ACTIVATE` different minions) in the same turn? (In the final league, the same minion can be activated twice per turn, but that's a separate mechanic.)
* Does the referee check whether multiple minions are summoned onto the same Pentagram during one turn? What happens in such a situation?

## Constraints
* Why is there a constraint on `minionCount`? If the number of minions is theoretically unlimited and limited only by the available Gems, the constraint could be removed.

## Stub
* Please include `WAIT` in the output syntax.

## Viewer
* The turn number (displayed below the game title), with its yellow text against the maize background, is difficult to read.

## Sample game
* I played a game between two instances of the default AI in Wood 1: the game ended after 13 turns, which felt rather quick and short. Is that intentional?
* Are there any plans to introduce smaller or larger labyrinths, or to randomise the Sanctum locations?
