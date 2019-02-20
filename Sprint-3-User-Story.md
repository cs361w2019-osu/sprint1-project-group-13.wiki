## Captain's Quarters

> As a player, I want to sink a ship by hitting a special square so that gameplay is more varied.

- For minesweepers ■□, the ship is sunk immediately.
- For the other ships □■□ and □□■□, the first attack appears as a miss.
- For the other ships □■□ and □□■□, the ship is sunk after two hits.
- For vertical ships, the special square is similarly the 1st, 2nd, or 3rd square down.

## Sonar Pulse

> As a player, I want to reveal regions of the enemy board so that gameplay is more varied.

> As a player, I want to toggle between sonar and attack modes so that I can use sonar pulse whenever it is allowed.

> As a player, I want to see an indicator of whether I am placing sonar pulse or attack so that accidents are less likely.

- Press keyboard S to enter or exit sonar mode and exit once sonar is placed.
- Text area shows what clicking will do next, sonar or attack.
- Squares surrounding the clicked target are revealed, like the diagram below.
- If a square is part of a ship, it is shown as occupied, otherwise it is shown as empty.
- No other information is revealed.
- It can only be used after sinking any enemy ship, otherwise it is an invalid action.
- It can only be used twice in total, otherwise it is an invalid action.
- Decision: Revealed squares must remain for the whole game.

![](https://cs361fall2018.github.io/images/sonar-pulse.png)