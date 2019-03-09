## Submarine

> As a player, I want to be able to place a submarine so that gameplay is more varied.

- 4th ship placed
- The furthest tile to the right is the captain's quarters
- The captain's quarters is armored, so two hits must be allowed
- Same captain's quarters sink rules apply here
- When vertical, the image below would be rotated clockwise 90 degrees **OR** flipped over y=x
- Opponent will also place submarine

> As a player, I want to sometimes place my submarine submerged to that I can win more easily.

- Submerged ships can only be hit by the "space laser" from below requirement
- Opponent will randomly decided submerged or surface submarine

![](https://cs361fall2018.github.io/images/submarine.png)

## Space Laser

> As a player, I want to hit submerged ships so that I can sink submerged ships.

- New type of attack can hit submerged ships
- Previous, normal attacks cannot hit submerged ships
- Attacks on a board automatically switch to laser once a ship is sank on that board
- A square can have ≤ 2 normal (missile) attacks, per captain's quarters rule
- A square can have ≤ 2 space laser attacks, per captain's quarters rule
- When calculating if a ship is sank, use both missile and laser attacks
- Ex. submarine captain's quarters laser'ed twice sinks ship
- Ex. submarine captain's quarters under a destroyer's captain quarters laser'ed twice sinks both ships

## Movement

> As a player, I want to move my ships so that the game is more varied.

- Moves are only usable after two opponent ships are sank
- No more than two moves are allowed
- Moves affect all ships once if they do not violate placement rules
- Moves do not change the positions of any attacks
- After moving, sunk ships should be recalculated (in case player moved a ship out of being sunk or into being sunk)
- Yeah this does not make sense, I know