Thank you for rewriting the statement completely. It's easier to understand now, and I have a better idea of how to restructure it further.

In general, it'd be better to use lists and tables wherever they improve readability and understanding. Tables are particularly useful when presenting elements that share the same properties.

All sections
* Consider changing "extract" and "extraction" to "escape".

* Please change all instances of "wt" to "weight".

Overview
* Please standardise the game title and the one in the statement. Two versions are used:
  - Ironblood: Captive's Raid - Heroes
  - Captives Raid: Heroes

* Please replace "—maximizing speed, remaining stamina gems, kills, and looted chests" with ", maximizing the score (see the formula in <i>Victory Conditions</i>)".

Board: Zones vs. River Tiles
* Please rename the heading to "Board".

* Please remove "Do not confuse Zones with River Tiles:".

* Please move the point on River Tile to the "Overlord Economy" section.

* Please move the point on LoS from section 5 to this section. Also remove "(zoneType = 1)" to avoid repetition.

Units & Characteristics
* If the starting Heroes' archetypes are provided in the initialization input and can vary between test cases, please clarify this in the introductory paragraph here.

* Please add "Tier" after "Melee / Ranged".

* Please change "Max Carry" to "Max Weight".

* Please split "Skill & Starter Item" into separate "Skill" and "Starter Item" columns.

* The starter items are mentioned only once in the statement. What purpose do they serve during gameplay?

* Does the weight of starter items count towards a Hero's Max Weight? Does it contradict the starting encumbrance, which is always maxWeight - 2?

* Please move the explanation on encumbrance to this section.

  - Consider replacing "encumbrance" with "current weight" for easier understanding, or retaining "encumbrance" but adding a definition.

  - Please rewrite "(-1 free move, -2 at maxWeight; Captive = wt 3)" as complete sentences and as two separate points.

* Overlord Units: Please present the data in a new table under the "Overlord Economy" section.

Sections 4 to 7
* Please restructure these sections as follows:

4. Hero Actions [use a list; use <var> and <const> to format text where needed]
   - STANCE heroId stance
     + Set the stance of heroId before taking other actions. (The default stance is ACTIVE.)
     + stance can be ACTIVE or REST.
     + ACTIVE recovers… [copy original wording]
     + REST recovers… [copy original wording, but state that recovered gems are transferred from fatigue to reserve]
     + No cost
   - MOVE heroId zoneId
     + Move heroId to a neighboring, connected and unsaturated zone (zoneId).
     + Cost, in movement points:
       * SCOUT: hindrance
       * Other units: 1 + hindrance
       where hindrance is the number of awake enemies in the Hero's origin zone.
     + Movement points are deducted from freeMove first, then from reserve gems.
   
- MELEE heroId enemyId gems
     + Spend gems from heroId to strike enemyId in the same zone.
     + Refer to the combat mechanics in Section 5.
   - RANGED heroId enemyId gems
     + Spend gems from heroId to shoot enemyId within LoS.
     + Refer to the combat mechanics in Section 5.
   - MANIP heroId
     + Search an unsearched Hut to pick up the Captive or open a Chest. [Note: I've removed "ground item" here as poiKind is either Hut or Chest. Correct me if wrong.]
     + Cost: 1 gem
   - DROP heroId
     + heroId drops the heaviest carried item to reduce carrying weight, or detonates an Orbe explosif.
     + No cost
   - WAIT
     + End the turn without further Hero actions.
     + No cost

5. Gems & Combat
   - Gems (Stamina Gems)
     + Each Hero has a gem pool divided into:
       * reserve: Spendable gems.
       * fatigue: Spent gems that can be recovered.
       * wounds: Permanently lost gems.
     + Unblocked enemy damage moves gems to wounds, taking them from reserve first, then fatigue.
     + When a Hero has 0 remaining gems, they die and drop the Captive (if carried) in their zone.
   - Exertion Limits
     + Per turn, each Hero may spend at most the following amounts of gems:
       * 2 on MOVE.
       * 2 on MANIP.
       * exertMelee on MELEE.
       * exertRanged on RANGED.
   - Combat
     + The amount of gems spent and the weapon tier determine the value of hits:
       |Weapon Tier|hits|
       |Yellow (1)|gems + (1 if gems ≥ 3)
       [add Orange and Red rows here]
     + Damage dealt = max(0, hits − target armor).

6. Chests
   Opening a Chest yields the following loot:
   |Loot|Weight|Effect|
   [add one item per row here]
   [Please clarify how the player knows which item is obtained when a Chest is opened.]

7. Overlord Units and Economy
   [Overlord unit stats in a table.]
   [River tiles and dredging.]
   [Overlord's gems.]

8. Order of Events
   [Retain the current steps.]
   [Talk about invalid actions here; also, I don't understand what "invalid preconditions" mean.]

   Step 1
   - Please remove "recovering stamina gems from fatigue to reserve)", as this is moved to the new Section 4.
  
   - Does "ordered" mean "commanded", or "executed in the order submitted"?

9. Viewer
   [Talk about RENDER MODE.]

Input section, Stub & Game code
* Please replace "NESW bits" with "four binary digits represent North, East, South and West, respectively".

* Consider renaming the variable "aliveModels" to "aliveUnits".

* Please replace the variable "slumbering" with "hindrance", i.e. slumbering = 0 becomes hindrance = 1, and slumbering = 1 becomes hindrance = 0.

* Please separate the description of activeEnemyCount from that of the enemy variables.

* Please separate the description of poiCount from that of the POI variables.

Some of the above points also apply to the Overlord version of the puzzle.

We aren't quite at the simplification stage yet, as several aspects of the game mechanics still need clarification.

Thanks.