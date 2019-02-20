## 1: As a Player I want to place my fleet so that I can play

"Each player positions their fleet on their own grid"

## 2: As a Player I want a grid of what is known of my opponent's fleet so that I can identify them

"The other grid shows what is known so far about the opponent's fleet."

## 3: As a Player I want to take turns so that my opponent can play

"The players take turns to shoot at their opponent's fleet by telling them the coordinates they are attacking"

## 4: As a Player I want the 3 kinds ships so that I can place them on my grid

"Each player has the following 3 ships in their fleet, which take up the specified number of adjacent spaces on the grid: 
- Minesweeper [][]
- Destroyer [][][]
- Battleship [][][][]


## 5: As a player, I want to be able to click cells on the board so that it makes an attack at that location. 
    1: Click a cell to select location.
    2: Confirm action.
      1. Continue: Sends to next step.
      2. Cancel: Sends to first step.
    3: Check if attack hit or missed.
    4: Update board.
      1. If miss display a miss in that cell.
      2. If hit display a hit in that cell.
    5: Next players turn.

## Captain's Quarters

> As a player, I want to sink a ship by hitting a special square so that gameplay is more varied.

- For minesweepers ■□, the ship is sunk immediately.
- For the other ships □■□ and □□■□, the first attack appears as a miss.
- For the other ships □■□ and □□■□, the ship is sunk after two hits.

## Sonar Pulse

> As a player, I want to reveal regions of the enemy board so that gameplay is more varied.

> As a player, I want to toggle between sonar and attack modes so that I can use sonar pulse whenever it is allowed.

> As a player, I want to see an indicator of whether I am placing sonar pulse or attack so that accidents are less likely.

- Press keyboard S to enter or exit sonar mode and exit once sonar is placed.
- Squares surrounding the clicked target are revealed, like the diagram below.
- If a square is part of a ship, it is shown as occupied.
- If a square is free, it is shown as empty.
- No other information is revealed.
- It can only be used after sinking the first enemy ship.
- It can only be used twice in total.
- Additional: Revealed squares must remain for the whole game.

![](https://cs361fall2018.github.io/images/sonar-pulse.png)

