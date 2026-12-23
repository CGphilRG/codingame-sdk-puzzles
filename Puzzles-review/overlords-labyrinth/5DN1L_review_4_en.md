Thank you for the update and explanation. The remaining issues are with the graphics and the default AI.

Viewer
* The opening demo game still uses the old colours for neutral Pentagrams. Please update the demo.

* Blue-controlled and neutral Pentagrams now look distinct, which is good. However, the neutral Pentagrams are quite similar in colour to the grid background. Perhaps using a darker background would help? Or, making the Pentagram icons more opaque could prevent the background colour from showing through so much.

Play-testing
* I ran one game in each league:

Wood 3: https://www.codingame.com/replay/950268621
Wood 2: https://www.codingame.com/replay/950269017
Wood 1: https://www.codingame.com/replay/950269514

As mentioned last time, the game can easily get stuck when both default AI players aim to capture the central Pentagram. The issue still appears in the Wood 3 and Wood 2 sample games.

For the Wood 1 sample game, the situation seems slightly better, as some minions initially aimed for a different neutral Pentagram. However, they seemed to abandon that destination and redirect towards the central Sanctum.

How about making these changes to the default AI?

1. Assign each minion a target and have it continue pursuing that target until circumstances change. Possible targets include:
   - Capturing a neutral Pentagram.
   - Capturing an enemy Pentagram.
   - Protecting an own Pentagram.
   - Attacking the enemy Sanctum.

   This should prevent minions from repeatedly changing direction and help distribute their movements across the board.

2. If a minion repeatedly cannot make progress towards its target because other minions are blocking its path, occasionally let it reconsider its target.

3. Give minions a higher chance of targeting a non-central Pentagram early in the game (e.g. 50%), gradually reducing this probability to 20% as the game progresses.

Hopefully, these changes will help achieve three objectives:

- Avoid strategic stagnation: Both players concentrating on the central Pentagram leaves other Pentagrams uncaptured, limiting Gem income, summoning locations and alternative routes.

- Avoid movement stagnation: Both players repeatedly converging on the same tiles creates blockages that become increasingly difficult to resolve as the board fills up.

- Introduce more randomness and unpredictability into the default AI's behaviour.

Thanks again.