# Skateboard Runner - Subway Style & Time Travel

A fully playable 3D perspective endless runner built with Python and OpenGL (PyOpenGL). The game features a Subway Surfers-style 3-lane track, fully animated 3D wireframe obstacles, and a dynamic background engine that shifts between 6 different historical eras as you level up.

## 🚀 Features

- **Perspective 3D Rendering**: A true 3D lane runner built entirely with custom line-drawing algorithms. The road and obstacles use mathematical perspective projection to create depth.
- **Dynamic Time-Travel Backgrounds**: The environment seamlessly shifts every 3 levels through 6 distinct eras:
  - 🦕 **Dinosaur**: Volcanoes and ferns.
  - 🌋 **Lava**: Dark caves and glowing lava pits.
  - 💾 **Digital**: Neon grids and a cyberpunk sun.
  - 🗿 **Stone**: Massive grey pillars.
  - ❄️ **Ice**: Pale blue sky and icebergs.
  - 🏙️ **Modern**: Skyscrapers with glowing windows.
- **Custom Animation Engine**: Built from scratch to mimic CSS/GSAP behaviors:
  - **Screen Shake**: Violent decay-based camera shake on collision.
  - **Player Tilt**: The skater leans into turns when switching lanes.
  - **Moving Track**: Scrolling track slats that speed up with the player.
- **Advanced Physics**: Coyote time, jump buffering, and variable gravity for ultra-responsive controls.

## 🎮 Controls

| Key | Action |
|-----|--------|
| `A` or `←` | Move Left |
| `D` or `→` | Move Right |
| `W`, `↑`, or `Space` | Jump |
| `S` or `↓` | Slide |
| `P` | Pause / Resume |
| `R` | Restart Game |
| `ESC` | Quit |

## 🛠️ Project Structure

The project is highly modular. Each file has a single responsibility:

- **`main_game.py`**: The entry point. Contains the 3D projection math, DDA rendering engine, and the main display/update loops.
- **`config.py`**: Central configuration for window size, physics constants, speeds, and colors.
- **`player.py`**: Handles the skateboarder's physics (gravity, jumping, sliding), lane movement, and 2D character rendering.
- **`obstacles.py`**: Manages the spawning, movement, and collision detection of 3D obstacles (Ramps, Rails, Boxes).
- **`scoring.py`**: Tracks distance, multipliers, and handles the level-up progression loop.
- **`environment.py`**: Handles general environmental states, camera toggles, and background eras.

## ⚙️ Prerequisites & Installation

Make sure you have Python 3 installed. Then install the required PyOpenGL libraries:

```bash
pip install PyOpenGL PyOpenGL_accelerate