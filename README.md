# Asteroids

A recreation of the classic 1979 arcade game *Asteroids*, built from scratch using Python and [Pygame](https://www.pygame.org/).

---

## Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Controls](#controls)
- [Project Architecture](#project-architecture)
- [Requirements](#requirements)
- [Installation and Running](#installation-and-running)
- [Planned Improvements](#planned-improvements)
- [Credits and Acknowledgments](#credits-and-acknowledgments)

---

## About the Project

This project was developed as part of the [Boot.dev](https://www.boot.dev) backend development curriculum to master object-oriented programming (OOP), 2D vector mathematics, and real-time game engine fundamentals.

Players pilot a triangular spaceship in an asteroid field. The objective is to survive as long as possible by shooting asteroids, which split into smaller fragments upon impact before being destroyed completely.

---

## Features

- **Frame-Rate Independent Physics:** Utilizes `dt` (delta time) across all movement updates to guarantee consistent game speed across different hardware.
- **2D Vector Mathematics:** Implements directional heading, velocity calculations, and rotational vectors using Pygame's `Vector2`.
- **Circular Collision Detection:** Efficient radius-based bounding circle checks between shots, asteroids, and the player ship.
- **Dynamic Asteroid Splitting:** Large asteroids break down into two smaller, faster child asteroids when hit, following randomized deflection angles.
- **Object Management:** Group-based sprite organization with `updatable` and `drawable` containers for scalable rendering and state updates.

---

## Controls

| Key | Action |
| :--- | :--- |
| **A** or **Left Arrow** | Rotate Counter-Clockwise |
| **D** or **Right Arrow** | Rotate Clockwise |
| **W** or **Up Arrow** | Thrust / Accelerate Forward |
| **S** or **Down Arrow** | Reverse / Move Backward |
| **Spacebar** | Fire Shot |

---

## Project Architecture

```text
├── constants.py      # Global configuration (screen dimensions, speeds, radii)
├── main.py           # Entry point and core game loop initialization
├── circleshape.py    # Base class inheriting from pygame.sprite.Sprite
├── player.py         # Player ship mechanics, input handling, and cooldowns
├── asteroid.py       # Asteroid object behavior, drawing, and split logic
├── asteroidfield.py  # Procedural asteroid spawner along the viewport perimeter
└── shot.py           # Projectile physics, lifetime, and rendering
