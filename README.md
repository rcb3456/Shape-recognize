# 🎨 Shape Drawing Game

A simple, fun terminal + turtle-graphics game built with Python's `turtle` module. You're shown a target shape name, type it correctly, and watch it get drawn on screen. Guess wrong, and you lose a life — draw all the shapes correctly to win!

## How It Works

- The game shows you a **target shape** (e.g. `square`, `triangle`, `circle`, `star`).
- You type the name of the shape in the terminal.
- ✅ Correct guess → +10 points, shape gets drawn in a random colour, move to the next target.
- ❌ Wrong guess → lose a life, and whatever shape you *did* type gets drawn instead (so you can see your mistake).
- Type `quit` at any time to exit early.
- The game ends when you either:
  - Run out of **lives** (starts at 3) → **Game Over**
  - Correctly draw **all target shapes** → **You Win!**

## Requirements

- Python 3.x
- `turtle` module (included in the Python standard library — no extra installation needed)

> **Note:** `turtle` requires a graphical display. It won't run in a headless environment (e.g. some cloud IDEs, servers, or CI pipelines) without a virtual display.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/shape-drawing-game.git
   cd shape-drawing-game
   ```

2. Run the game:
   ```bash
   python shape_drawing_game.py
   ```

3. A game window will pop up, and the terminal will prompt you for input. Type the shape name shown on screen and press Enter.

## Gameplay Preview

```
Draw a: SQUARE
(Enter shape name or type 'quit' to exit)

Your target is 'square'. Enter the shape to draw: square
Correct! +10 points!
```

## Project Structure

```
shape-drawing-game/
├── shape_drawing_game.py   # Main game logic and entry point
└── README.md                # You're here!
```

## Code Overview

The game is built around a single `ShapeDrawingGame` class that manages:

| Component | Responsibility |
|---|---|
| `TARGET_SHAPES` | Ordered list of shapes the player must draw |
| `draw_square` / `draw_triangle` / `draw_circle` / `draw_star` | Individual drawing routines using `turtle` |
| `play_round()` | Handles one round: prompt, input, scoring, drawing |
| `run()` | Main game loop until lives run out or all shapes are drawn |
| `show_game_over()` / `show_win()` | End-of-game screens |

# Customisation Ideas

Want to extend the game? A few easy places to start:

- Add more shapes to `TARGET_SHAPES` (and a matching `draw_*` method)
- Adjust starting `lives` or points per correct answer in `__init__` / `play_round()`
- Add a timer per round for extra challenge
- Randomise shape order instead of going through `TARGET_SHAPES` sequentially

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

Pull requests are welcome! If you'd like to add new shapes, difficulty levels, or sound effects, feel free to open an issue first to discuss what you'd like to change.
