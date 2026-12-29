We're getting closer to finalising the contribution!

Referring to your comment:
> Removed premature early-end termination in Wood 2 and Wood 1 (it was an early mathematical-score check that ignored squad-elimination bonuses; it is now restricted to Wood 3 only).

I can't find any rule in the statement that allows the game to end early while both players still have surviving units. Please either document the early-termination rule for Wood 3, including its precise condition, or remove this behaviour from Wood 3 as well.

Tactical Push
* Please change "same turn:" to "same turn."

* Please change "Because all pushes are validated before effects are applied, if" to "If".

* The rule that pushes are executed sequentially (based on pushing unit ID order) seems to contradict the rule on adjacent unit pushes, as the latter appear to assume simultaneous resolution. For example, if in the same turn, A pushes B, B pushes A, and A's push is executed first, there seem to be two possible outcomes:

  - B is displaced: A and B are no longer adjacent. Can B's previously validated PUSH still be executed?

  - B remains in place but gets stunned: Can B's previously validated PUSH still be executed? My understanding is that being stunned merely increases cooldown and has no other effects.

* During Step 3, is it possible for a unit to be eliminated before it executes its PUSH or BOMB special action? If so, is the special action still executed, or cancelled upon elimination?

Chrono-Storm Ring Collapse
* Since width ≥ height is already specified in the constraints, min(width, height) is always equal to height. The formula can be simplified accordingly.

Beacon Capture & Scoring
* There may be situations where a unit moves onto a neutral Chrono-Beacon but is subsequently eliminated or pushed away by another unit during the same turn, or where a unit moves onto an enemy-controlled Chrono-Beacon but is subsequently eliminated or pushed away.

Is beacon capture and ownership transfer determined based on the board state at the end of the turn? If so, please add "At the end of each turn" before "A unit standing". If not, please clarify the precise rules.

Unexecutable Actions
* In the introductory paragraph:

  - Please change "duplicate commands or both BOMB and PUSH" to "multiple movement commands or multiple special actions".

  - Please remove the brackets.

  - Please move "Syntactically valid actions that cannot be executed do not cause defeat:" to become the second paragraph of this section.

Input for One Game Turn
* (Optional) Consider providing both players' current scores as input. (It's fine if you prefer to let players keep track of scores themselves.)

"Source Code" section in the statement
* Please change ", viewer and starter bots" to "and viewer" if no starter bots source code will be provided on GitHub.

Viewer
* The demo games in the opening sequence in the viewer still use the old font styles. Please update them.

* The black box behind the text "CHRONO-STORM COMPLETE (INNTER SANCTUARY SAFE)" is too narrow, causing some of the text to appear outside the box.

Referee
* `formatErrorMessage` is unnecessarily used for the "MOVE out of bounds ignored" message, so it appears in red in the console. (In comparison, the "PUSH is out of bounds" message doesn't appear in red.)

* `formatSuccessMessage` is used for the "Chrono-Storm degrades outer ring" message, so it appears in green in the console. Since this isn't a success message, it shouldn't be formatted that way.

Playtesting
* I ran some games in every league, with two copies of the default AI playing against each other. A few games got stuck in the same state (until turn 120 in Wood 3 and Wood 2, or until Chrono-Storm Ring Collapse changed the state in Wood 1).

  Wood 3: https://www.codingame.com/replay/956022527
  Wood 2: https://www.codingame.com/replay/956022864
  Wood 1: https://www.codingame.com/replay/956015162

  The reason seems to be that, even though the units did not have the same target MOVE destination, the referee determined that their first steps along the shortest walkable paths would result in them entering the same tile or swapping positions. Consequently, their movements were cancelled, and they simply wouldn't move.

  This is just an observation, but it may be worth considering an update to the default AI's behaviour to avoid these movement deadlocks, without changing how the referee calculates the shortest walkable paths.

Thanks.