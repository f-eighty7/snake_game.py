# Snake Game

A classic Snake game built with Python's built-in `turtle` module.

## Screenshot

![Snake Game](image.png)

## Gameplay

Control the snake using the arrow keys and eat the blue food to grow longer and increase your score. The game ends if the snake hits a wall or runs into its own tail.

## Controls

| Key | Action |
|-----|--------|
| `↑` | Move Up |
| `↓` | Move Down |
| `←` | Move Left |
| `→` | Move Right |

## Features

- Smooth snake movement with segment-following logic
- Randomly spawning food
- Live score tracking
- Wall and self-collision detection
- Game over screen

## Project Structure

```
snake_game/
├── main.py         # Game loop and collision detection
├── snake.py        # Snake class (movement, direction, growth)
├── food.py         # Food class (random placement)
└── scoreboard.py   # Scoreboard class (score display, game over)
```

## How to Run

Make sure you have Python 3 installed, then run:

```bash
python main.py
```

No external dependencies required — `turtle` is part of the Python standard library.
