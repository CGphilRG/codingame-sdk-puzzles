We're almost there!

The updated AI look great. In some games the units just dance in circles, capturing the enemies' Chrono-Beacons in turn. It's very cute and brings a smile to my face 😁

The only remaining issue is Tactical Push.

Your revised wording addresses whether special actions survive the effects of a PUSH, but it still doesn't adequately explain how sequential PUSH execution works when the pushing unit itself has been displaced, e.g. during a mutual PUSH situation.

Validation is a precondition for executing a PUSH, rather than an explanation of how an already-validated PUSH is subsequently executed.

Could you please verify the following interpretation and, if correct, use it to restructure the Tactical Push section?

Note 1: The first part remains unchanged, up to "set to 2". Some of the remaining parts may look the same as the current version, but there are some differences.

Note 2: Adjacent unit pushes are no longer treated as a special case and therefore are not mentioned separately.
-----
All PUSH commands… set to 2.

For each valid PUSH targeting a unit, the target and its destination coordinates are determined during validation:
* The target is the friendly or opposing unit on (tx, ty).
* The destination is 1 tile beyond the target, in the direction from the pushing unit to the target.

Validated pushes are then executed in pushing unit ID order (Player 0's units, then Player 1's units). However:
* If an acting unit has been eliminated before executing its own special action (PUSH, or BOMB in the next step), that action is cancelled.
* If the target has been eliminated before the PUSH is executed, the PUSH is cancelled.

Each PUSH acts on its target and uses its destination determined during validation, even if the pushing unit or target has since moved. There are three possible outcomes:
* If pushed into a pillar (#) or another unit, the target stays in place and its cooldown increases by 2.
* If pushed into the void (0) or outside the grid, the target is eliminated. If it belonged to the opponent, the pusher gains +15 bonus points!
* Otherwise, the target is moved to its destination.
-----

Thanks.