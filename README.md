## Original Cannon.py

How to run the game: python3 cannon.py

## List of changes for this file:

- The game speed and ball movement were increased to make the game feel faster and more challenging.
- The game no longer ends when a target leaves the screen; instead, each target resets to the right side of the window and keeps moving.

## Change 1

The speed of the game loop was increased. The `ontimer(move, 20)` call was changed to `ontimer(move, 50)`, which increases the interval between game updates, making the ball and targets move faster across the screen. This makes the game more challenging as the player has less time to react.

**Author:** Alejandro Rodriguez Brito

## Change 2

The `move` function was modified so that when a target goes out of the screen boundaries, instead of calling `return` (which ended the game), the target is now repositioned to the right side of the window at `target.x = 200` and a random y position between -150 and 150. This allows the game to continue indefinitely without stopping when a target leaves the playing area.

**Author:** Eduardo Arteaga Camacho
