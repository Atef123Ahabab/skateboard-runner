# Skateboard Runner - Prehistoric Theme

A fully playable 2D perspective endless runner built with Python and OpenGL (PyOpenGL). The game features a 4-lane track, 2D obstacle generation, a dynamic camera system (1st/3rd person), and a parallax prehistoric background.

## 🚀 Features

- **2D Rendering Engine**: Built from scratch using custom geometric primitives and OpenGL.
- **Dynamic Camera System**: Toggle between standard Third-Person view and an action-packed First-Person view.
- **Prehistoric Environment**: Parallax scrolling background with mountains, volcanoes, and pterodactyls. The sky shifts from day to dusk to night as your score increases.
- **Weather Effects**: Dust storms and volcanic ash appear as the game gets harder.
- **Advanced Physics**: Jumping, sliding, and lane-switching with screen-shake collision feedback.

## 🎮 Controls

| Key | Action |
|-----|--------|
| `A` or `←` | Move Left |
| `D` or `→` | Move Right |
| `W`, `↑`, or `Space` | Jump |
| `S` or `↓` | Slide |
| `C` or `V` | Toggle Camera View |
| `P` | Pause / Resume |
| `R` | Restart Game |
| `ESC` | Quit |

## 🛠️ Project Structure

The project is modular. Each file handles a specific feature:

- **`main_game.py`**: The entry point. Contains the main display/update loops, background rendering, and camera math.
- **`config.py`**: Central configuration for window size, physics constants, and colors.
- **`player.py`**: Handles the skateboarders physics (gravity, jumping, sliding), lane movement, and character drawing.
- **`obstacles.py`**: Manages the spawning, movement, and collision detection of obstacles (Boxes, Barriers, Cones) and life tokens.
- **`scoring.py`**: Tracks distance, multipliers, zone bonuses, and level-up progression.
- **`environment.py`**: Handles game state, camera toggles, and weather/environment updates.

## ⚙️ Prerequisites & Installation

Make sure you have Python 3 installed. Then install the required PyOpenGL libraries:

```bash
pip install PyOpenGL PyOpenGL_accelerate
```

## 🎮 How to Run

```bash
python3 main_game.py
```
