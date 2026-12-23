I find the statement extremely difficult to follow and understand. It contains fragmented descriptions of implementation details without an obvious logical flow.

I'd suggest restructuring the statement to explain the game in a more player-friendly way. For example:

1. Overview: The player's role, opponents, objective, game duration

2. Board: Zones, connections, capacities (preferably presented in a table instead of as bullet points)

3. Units: Types, characteristics

4. Order of events: What happens during each round

5. Combat and movement: Mechanics, rules

6. Overlord economy: Gems management

7. Actions: Available actions, effects

8. The usual: Victory Conditions, Defeat Conditions, Input, Output, Constraints, Credit

* I've used the word "units", but "entities" would also work. I'm guessing this is what you mean by "models".

* I'm also not sure whether "tile" and "zone" refer to the same thing. If they don't, their distinction needs to be made clear.

Zone description and input
* Zones, Line of Sight & Hindrance: Please remove "(nNorth, nEast, nSouth, nWest; -1 means a blocked wall)".

* For the input, consider using coordinates only (without zone IDs) to identify zones and use 1s and 0s for connectivity. For example, instead of:

10 4 1 0 4 11 16 -1

provide:

4 1 0 1 1 1 0
or
4 1 0 1110

Here, 1 and 0 to indicate the presence and absence of a path in each direction, respectively.

I prefer the latter format (a 4-bit binary representation), as it reduces the number of variables.

Scoring
* How many distinct scores are realistically achievable?

* How well do the weights in the current scoring formula distinguish different performances?

Constraints
* Please list one constraint per line.

Cases
* Some cases are currently used as both test cases and validators. Please revise them so that each case serves as either a test case or a validator, and create a similar case to pair with it.

Some of the above points probably apply to your other optimization puzzle as well.

There are still potential concerns about having too many variables and insufficient descriptions. However, after restructuring the statement, it will become much easier to identify which mechanics are genuinely too complicated, which variables are redundant, and which information can be hidden from the player without compromising strategic decisions. That should be the next step, but I'd suggest leaving it until the restructuring is complete.

Thanks.