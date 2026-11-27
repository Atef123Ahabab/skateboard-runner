# Skateboard Game - Prehistoric Runner

A 2D endless runner game built using Python and OpenGL (PyOpenGL) for the CSE423 Computer Graphics course. The player controls a skateboarder navigating through a prehistoric environment, dodging obstacles, collecting life tokens, and surviving as long as possible as the difficulty increases.

## Features

- **Player Mechanics (Naimur)**: Skateboard character with animation, lane-based movement, jumping, sliding, and gradual speed acceleration.
- **Obstacles & Collisions (Sami)**: Procedurally generated obstacles (boxes, barriers, cones) and collectible heart tokens using AABB collision detection.
- **Scoring & Progression (Tithi)**: Distance-based scoring, level progression, and dynamic difficulty scaling. Includes a "Bonus Zone" multiplier system.
- **Environment & Camera (Atef)**: Dynamic camera system (1st/3rd person toggle), camera shake effects, parallax prehistoric background (mountains, volcano, dinosaurs), and day/night weather transitions.

## Prerequisites

Make sure you have Python installed. You will need to install the PyOpenGL libraries to run this project.

```bash
pip install PyOpenGL PyOpenGL_accelerate