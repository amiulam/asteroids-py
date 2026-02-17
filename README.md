# Asteroids Python Game

A simple classic arcade-style Asteroids game built with Python and Pygame

## Features

- **Classic Asteroids Gameplay**: Control a triangular spaceship in a dangerous asteroid field
- **Dynamic Asteroid Field**: Asteroids spawn continuously from all screen edges
- **Splitting Mechanics**: Large asteroids break into smaller pieces when shot
- **Collision Detection**: Precise circle-based collision between game objects
- **Smooth Controls**: Responsive keyboard controls for rotation, movement, and shooting
- **60 FPS Gameplay**: Smooth animations at 60 frames per second
- **Event Logging**: Tracks game events like asteroid splits and player hits

## Installation

### Prerequisites

- Python 3.13 or higher
- pip (Python package manager)

### Setup

1. Clone or download this repository
2. Navigate to the project directory:

```bash
cd asteroids-py
```

3. Install dependencies using uv or pip:

**Using uv (recommended):**

```bash
uv sync
```

**Using pip:**

```bash
pip install pygame==2.6.1
```

## How to Run

Run the game using Python:

```bash
python main.py
```

Or if using uv:

```bash
uv run python main.py
```

## Game Controls

| Key              | Action                         |
| ---------------- | ------------------------------ |
| **A**            | Rotate left                    |
| **D**            | Rotate right                   |
| **W**            | Move forward (thrust)          |
| **S**            | Move backward (reverse thrust) |
| **SPACE**        | Fire laser shot                |
| **Close window** | Exit game                      |

## Dependencies

- **pygame==2.6.1**: Game development library for Python
- **Python>=3.13**: Required Python version

## Development

### Adding New Features

The game is designed with extensibility in mind:

1. Add new game object types by extending `CircleShape`
2. Modify `constants.py` to adjust game balance
3. Add new sprite groups in `main.py` for additional object categories
4. Extend the collision logic for new interaction types

### Logging

The game includes logging functionality that records:

- Game state changes
- Asteroid splits
- Player hits
- Shot impacts

Logs are saved to `game_events.jsonl` and `game_state.jsonl`.

## License

This project is open source and available for educational purposes.

## Acknowledgments

- Guided project from [boot.dev](https://boot.dev)
- Inspired by the classic Asteroids arcade game (Atari, 1979)
- Built with Pygame - a popular Python game development library
