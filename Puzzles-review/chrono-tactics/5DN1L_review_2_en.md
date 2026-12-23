You're welcome! And thank you for your reply and for incorporating my previous comments into your contribution!

Changes to text
* In general, I suggest avoiding brackets wherever possible, as they tend to make information appear secondary or less important. The suggestions below also aim to improve clarity, consistency and precision, and to make the rules easier to read and interpret.

- League introduction & welcome_en.html (both Wood 2 only)
  - bridges => bridges to isolate enemy units

- Rules
  - Please remove "width×height".
  - abyss (impassable => abyss, impassable
  - onto a 0 tile, and any unit ending up on a 0 tile is eliminated). => onto it.
  - Indestructible pillar (impassable obstacle). => Pillar, impassable and indestructible by <action>BOMB</action>.

- Simultaneous Movement
  - unit's step is blocked => unit attempts to enter a tile occupied
  - blocked units stay in place => the movements are cancelled

- Tactical Push
  - positions (checking => positions, checking that
  - unit, i.e. => unit (i.e.
  - distance 1), and every => distance 1). Every
  - Recorded => Validated
  - (tx, ty) — friendly => (tx, ty), whether
  - delete "(pushing a friendly unit can move it an extra tile in the same turn)"
  - — is => , is
  - direction. => direction. Pushing a friendly unit can therefore move it an extra tile in the same turn.
  - executed (and if => executed. If
  - 4). => 4.

 - Chrono-Storm Ring Collapse
   - replace the first paragraph with:

The outermost ring of the arena, defined by the edge-depth <var>k</var>, degrades in successive waves at <const>20</const>-turn intervals.<br>A ring at edge-depth <var>k</var> consists of all tiles where <const>min(<var>x</var>, <var>width</var> - 1 - <var>x</var>, <var>y</var>, <var>height</var> - 1 - <var>y</var>) = <var>k</var></const>.<br>Degradation begins at <var>k</var> = <const>0</const> on turn <const>20</const>, with <var>k</var> increasing by <const>1</const> per wave, up to <const><var>k</var> = min(<var>width</var>, <var>height</var>) / 2 - 2</const>, rounded down.<br>This results in <const>3</const>, <const>4</const> and <const>5</const> waves on arenas of heights <const>9</const>, <const>11</const> and <const>13</const>, respectively, preserving a central sanctuary of at least <const>3</const>×<const>3</const> tiles.<br>On the affected ring:

  For the Wood 3 statement, please also change "4 and 5" to "and 4", and "11 and 13" to "and 13".

Other questions and suggestions

Tactical Push
* Please clarify whether "unit ID order" refers to the ID of the pushing unit or the ID of the target unit?

* If it refers to the target unit, what happens when a unit is PUSHed by multiple units in different directions?

Turn Resolution Order
* Can the same tile be affected by both BOMB and Chrono-Storm during the same turn? (It's optional to add the clarification to the statement.)

* The final sentence of Step 3 (BOMB) describes what happens when tile integrity reaches 0. The same behaviour applies to tiles damaged by Chrono-Storm in Step 4. Please move this sentence into a new step immediately after Step 4, referencing both Steps 3 and 4.

* When does cooldown decrease? If it decreases after the final step, please add a new step describing this. Also clarify whether cooldown decreases during the same turn in which it is newly set.

Unexecutable Actions
* Please move this section into its own standalone section.

* For Wood 3: Please include attempts to use BOMB or PUSH.

* For Wood 2: Please include attempts to use PUSH.

* For both BOMB and PUSH, please remove "(does not trigger cooldown)". It should be sufficient to state that the action is ignored and specify the circumstances in which cooldown is triggered, which you've already done.

* Please remove "Pushing a unit into a pillar (#) or another unit is valid (as described above, the target stays in place and its cooldown increases by 2)."

* What happens if multiple commands using the same keyword (MOVE, BOMB or PUSH) are submitted for the same unit during one turn? Please clarify this under "Unexecutable Actions" or in another appropriate section.

* What happens if both BOMB and PUSH commands are submitted for the same unit during one turn? Please clarify this under "Unexecutable Actions" or in another appropriate section.

Game Input & Output
* Please rename this section to "Game Protocol".

Input for One Game Turn
* Please change "an indestructible pillar" to "a pillar".

* (Optional) Consider providing both players' current scores as input.

Constraints
* Please replace the first constraint with three separate constraints, one per line:
  - width ∈ {9, 11, 13}
  - height ∈ {9, 11, 13}
  - width ≥ height

  Include the applicable formatting.
  For earlier leagues, use the corresponding numbers.

* Please replace the constraints on unitCount and beaconCount with:

Both players start with <const>2</const>, <const>3</const> or <const>4</const> units depending on arena size.
<var>beaconCount</var> starts at <const>5</const>, <const>7</const> or <const>9</const> depending on arena size.

  For earlier leagues, use the corresponding numbers.

Stub
* Please delete "indestructible".

Play-testing
* The text above and below the board uses an outlined style, which makes it difficult to read against the current background colours.

* Please remove "Indestructible" in the tooltips.

* I don't see any messages in the viewer when I include MSG in the output.

* Inconsistent handling of commands with too many parameters:
  - WAIT 4 is invalid.
  - MOVE 4 4 4 is invalid.
  - WAIT BOMB 4 4 4 is accepted and executed.

  Please make the referee consistently reject BOMB and PUSH commands that contain too many parameters.

* When my unit is at (0, 4) and I output "WAIT PUSH -1 4", no message appears in the console. However, when I submit the same output with my unit at (2, 3), the console displays: "Unit 1 PUSH target (-1,4) is not adjacent."

* In this replay: https://www.codingame.com/replay/939565667 , near the end of the game, all units BOMB the opponent's units, but the viewer displays a single explosion icon only.

* When an arena ring collapse destroys a unit, the Chrono-Storm event message should logically appear before the unit destruction message. Currently, the messages appear in the opposite order. For example:

Default's Unit 5 fell into void (arena ring collapse)!
Chrono-Storm degrades outer ring (depth k=1)!

* In this replay: https://www.codingame.com/replay/939572625 , the game ends on turn 81 even though both teams still have surviving units. Why does the match terminate prematurely?

Thanks again.