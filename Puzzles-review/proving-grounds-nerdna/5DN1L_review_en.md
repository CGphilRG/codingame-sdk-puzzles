League
* There doesn't seem to be a way to configure league names in a community puzzle, meaning we're limited to levels or divisions within the Wood league. In that case, I'd suggest updating the names (Wood 2, Wood 1, Bronze+) in the statement and the stub to avoid confusion.

* `leagueLevel`: To avoid confusion, consider using 3 for Wood 3, 2 for Wood 2, and 1 for Wood 1, rather than 1, 2 and 3 respectively.

All sections
* Please format action parameters using the <var> tag, separately from the action name. Example: <action>MOVE</action> <var>x</var> <var>y</var>.

* Some common gaming abbreviations are used. While I understand their meaning, the statement should briefly define them. Therefore, please make the following changes:

  - "RPG" => "Role-Playing Game (RPG)" on its *first* occurrence.

  - "HP" => "Hit Points (HP)" on its *first* occurrence.

  - "ATK" => "damage" on *all* occurrences.

  - "AoE" => "Area of Effect (AoE)" on its single occurrence.

Rules
* Please change "symmetric" to "rotational symmetric".

* Please explain the coordinate system: <var>x</var> increases to the right, <var>y</var> increases downwards, and <const>(0, 0)</const> is the top-left corner.

Hero Classes & Abilities
* If correct, please add the following to the start of the section:

All ranges and distances mentioned in this section are measured using Manhattan distance, ignoring obstacles.

This would clarify the distance metric used for ability ranges, which is currently undefined. You can then replace subsequent occurrences of "Manhattan distance" with simply "distance" for brevity.

* If SLASH and GUARD are limited to horizontally or vertically adjacent heroes, please add "orthogonally" before both occurrences of "adjacent".

* Please remove "with heroId = targetId" (all parameter definitions will appear in the Output section).

* Please replace all occurrences of "score" with "points".

* CLERIC: Can HEAL target the Cleric itself? Please clarify by adding "(or self)" or "(not self)" after "friendly hero".

* Wood 1: Please remove the new-league indicator formatting for MAGE and CLERIC.

Turn Resolution Order
* Are all SLASH and FIREBALL effects applied and points awarded before the target is eliminated? For example, if a hero wit 1 HP is targeted by both SLASH and FIREBALL in the same turn, how many points are awarded?

* Does HEAL still award points if the target is already at max HP?

* If HEAL takes effect before or after attacks, please separate HEAL into its own step, or group HEAL with GUARD if appropriate. The current grouping makes it unclear what happens when a hero is attacked and healed in the same turn. For example, can its HP reach 0 or below and then be restored, or is it eliminated before it can be healed?

* Please add "(i.e. reducing the hero's HP to <const>0</cosnt> or below)" after "Eliminating an opposing hero".

* What happens when multiple heroes attack the same Undead Guardian in the same turn and collectively deal enough damage to kill it? Are all heroes that contributed damage considered to have dealt the killing blow and awarded 10 points?

* I assume Relic Chests cannot appear close to one another, right? Otherwise, a hero could be adjacent to multiple chests and attack multiple Undead Guardians in the same turn.

* Does a hero already standing on a Relic Chest's tile collect it immediately when its Undead Guardian's HP reaches 0?

* Just curious: Undead Guardians don't fight back when attacked, right?

New section after "Turn Resolution Order"
* Please specify:
- Invalid commands are commands that do not follow the required syntax.
- Unexecutable commands are valid commands that cannot be executed because their conditions are not met (e.g. the ability is on cooldown or the target is out of range).

Then clarify how they're handled. For example, does an invalid command cause the player to lose the game, while an unexecutable command is simply ignored?

Game Input
* Please rename this section to "Game Protocol", since it covers both input and output.

Input for One Game Turn
* Please specify that hp is an integer.

* Please change "the hero's special ability is ready" to "the hero is ready to use an ability", since FIGHTER has two abilities and the original wording suggests that every hero has only one.

* relicValue: Please remove "victory", as the word might suggest that collecting a chest results in victory.

Output for One Game Turn
* Please rewrite this section in a similar style to the one in Chrono-Tactics, separating WAIT and providing a brief description of each action, such as:
  • SLASH targetId to strike an enemy hero whose heroId is targetId. Fighter only.

There's no need to repeat the range and cooldown information here.

Constraints
* Can `relicCount` be 0? If not, please update the range accordingly in the statement for all leagues. Otherwise, with no Relic Chests available, the game effectively becomes a fighting game 😆

New section at the end, if needed
* If the game concept is based on an existing game or another source, please acknowledge and credit the original creator or source.

Stub
* row: Please change "boulder" to "pillar" for consistency with the statement.

* cooldown: Please change "special spell is ready" to "hero can use an ability".

* relicValue: Please change "Victory points" to "Points".

* Please include WAIT in the output syntax.

* Please move GUARD earlier in the output syntax so that the ability order matches the order in which the abilities are introduced in the statement.

Viewer
* The turn number (displayed below the game title), with its yellow text against the maize background, is difficult to read.

Cover picture
* Please upload a cover picture for your game (and your other four games as well).

Thanks.
