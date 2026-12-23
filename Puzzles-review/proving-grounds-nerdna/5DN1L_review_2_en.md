Thank you for addressing all the points and deploying the updated version! I had another look and noted the points below:

Rules
* Please change "rotational" to "rotationally".

* Please replace "Indestructible dungeon pillar (impassable obstacle)" with "Impassable and indestructible dungeon pillar".

Hero Classes & Abilities
* This section currently mixes class statistics, class-specific abilities, and a universal ability (SLASH). This makes SLASH look like a Fighter-specific ability, even though all three classes can use it.

I'd suggest separating the section into two lists: one describing the hero classes, and another describing the available abilities. Use a sublist for each class and ability. I considered using tables, but they might take up too much space.

Hero Classes
------------
All heroes can use SLASH. Additionally, each hero can use one ability specific to its class.

* FIGHTER
  - Frontline warrior
  - Max Hit Points (HP): 36
  - Base damage: 9
  - Abilities: SLASH, GUARD
* MAGE
  - Arcane spellcaster
  - Max HP: 22
  - Base damage: 4
  - Abilities: SLASH, FIREBALL
(CLERIC follows the same pattern as MAGE.)

Hero Abilities
--------------
All ranges and distances mentioned in this section are measured using Manhattan distance, ignoring obstacles.

* SLASH targetId
  - Strikes an enemy hero within range, dealing damage equal to the user's base damage.
  - Cooldown: None
  - Range: 1
  - Award: +3 points
* GUARD allyId
  - Fighter only. Protects the Fighter and a friendly hero within range (or self) for the current turn, reducing damage taken by each guarded hero by 3 per hit, to a minimum of 1 damage per hit.
  - Cooldown: None
  - Range: ≤ 1
  - Award: None
* FIREBALL tx ty (MAHALITO)
  - Mage only. Hurls a fireball that deals 8 Area of Effect (AoE) damage to all enemy heroes and Undead Guardians within distance ≤ 1 of the target tile.
  - Cooldown: 2
  - Range: ≤ 3
  - Award: +4 points per enemy hero hit
* HEAL allyId (DIOS)
  - Cleric only. Restores up to 10 HP to a living friendly hero (or self), capped at Max HP.
  - Cooldown: 2
  - Range: ≤ 3
  - Award: +2 points if at least 1 HP is restored

* Note that +10 is kept in the Undead Guardians step and not mentioned under FIREBALL, as it's not FIREBALL-specific; it can also be contributed by SLASH or automatic adjacent damage.

Turn Resolution Order
* Cooldown Tick & Simultaneous Movement: Please replace the final sentence with:
If two heroes attempt to enter the same tile or swap positions, or if a hero attempts to enter a tile occupied by a stationary hero, the movements are cancelled.

* Combat: Please replace "hit points" with "points awarded".

* Undead Guardians & Relic Chests

  - Please move the paragraph describing Relic Chest spawning positions to a new paragraph before "Hero Classes & Abilities".

  - Please add "during the turn" before "when a Guardian's HP".
  
  - Please change the text as follows:
    + Any => All
    + deals its => deal their
    + (reduced to 1 if guarded by => , reduced to 1 by
    + GUARD; heroes => GUARD. Heroes
    + the +15 elimination bonus => +15 points
    + opponent). => opponent.
    + standing on => standing on or first moving onto

Input for One Game Turn
* (Optional) Consider providing both players' current scores as input.

Output for One Game Turn
* SLASH: Please change "an" to "the".

* (Optional) There's no MSG command.

Constraints
* Please replace the second and third constraints with the following:

Every player starts with 3 heroes (one of each class).
relicCount always starts at 5.

  Adjust the starting hero count for the lower leagues accordingly.

Play-testing
* Consider displaying a console message whenever a command is unexecutable and ignored.

* Currently, console messages appear for Relic Chest-related point gains only. Consider displaying messages for other scoring events as well.

* Currently, console messages appear for Undead Guardian retaliation only. Consider removing them, or displaying messages for other attacking events as well.

* Here's a Wood 1 replay between two default boss AIs: https://www.codingame.com/replay/940054520 . I noticed the following:

  - At the beginning, both teams' mages cast FIREBALL at Undead Guardians, but the viewer displays the fireball effect for the lower-right mage only.

  - Around turns 2 to 4, a slash animation appeared to travel across the grid from (8, 8) to (6, 2). I've noticed similar behaviour in other replays.

  - Two examples in the replay suggest that Undead Guardians are relatively easy to defeat, even without coordinating multiple heroes from the same team:

    1. Mages can defeat an Undead Guardian in just two turns once adjacent to it:

       Turn 1: FIREBALL (8 damage) + automatic adjacent damage (4 damage) = 12 damage
       Turn 2: automatic adjacent damage = 4 damage
       Total: 16 damage against a Guardian with 14 HP, while the mage receives only 4 retaliation damage.

   2. In a single turn, fighters from both teams automatically dealt 9 damage each to the same Undead Guardian, killing it before it could retaliate. Both players contributed to the kill.

  - For many turns, all heroes were very keen to MOVE 5 5, while the Fighters didn't even use SLASH or GUARD once. (Fighters did use these abilities in another replay, though.)

* Heroes seem to start at the same positions on every map.

* Just to confirm: does the referee handle this scenario correctly? A living hero moves onto an unguarded Relic Chest but is eliminated during the combat phase of the same turn, before chest collection takes place. The hero should therefore receive no relic points.

* (Optional) Are there any plans to introduce grids with different dimensions and/or variable number of starting Relic Chests and/or variable starting positions of heroes?

Thanks again.