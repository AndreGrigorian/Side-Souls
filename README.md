# Side Souls

Side Souls is a 2D, pixel-art action game inspired by the Dark Souls series. Developed in Unity using C#, the project explores procedural level generation, enemy AI, and dynamic game environments.

The game was developed by a five-person team as part of a software engineering course at California State University, Northridge (CSUN) in Summer 2024.

## Features

- **Procedural Level Generation:** Randomized generation of interconnected level segments, creating dynamically changing environments.
- **Dynamic Level Loading:** Generation and removal of level segments based on player position.
- **Enemy AI and Pathfinding:** Enemy navigation and movement logic within the game environment.
- **Modular Level Design:** Reusable Unity prefabs for constructing interconnected environments.
- **2D Pixel-Art Environment:** Retro-inspired visuals and Souls-like game design.

## Technical Implementation

### Procedural Level Generation

The level generation system constructs environments at runtime using a collection of predefined segment prefabs.

Each segment contains entry and exit points that allow adjacent segments to be positioned and connected automatically.

The system implements:

- Randomized level segment selection.
- Automatic entry and exit point alignment.
- Player-position-based segment generation.
- Active segment tracking.
- Dynamic segment removal to reduce unnecessary instantiated objects.
- Forward progression and backtracking logic.

This modular approach allows additional level segments to be introduced without redesigning the core generation system.

### Enemy AI

Enemy behavior incorporates pathfinding and navigation logic to enable movement within the game environment.

### Collaborative Development

The project was developed using Agile software development practices within a five-person team.

Development practices included:

- Git-based version control.
- Feature branching and code integration.
- Code reviews and merge conflict resolution.
- Jira task management and progress tracking.
- Regular team meetings and development presentations.

## Tech Stack

| Technology | Purpose |
|------------|---------|
| C# | Gameplay programming and system logic |
| Unity | Game engine and development environment |
| Visual Studio | C# development and debugging |
| Git | Version control |
| GitHub | Repository hosting and collaboration |
| Jira | Agile project management |

## Getting Started

### Requirements

- Unity Hub
- Unity 2022.3.31f1
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/debbyn222/Side-Souls.git
   ```

2. Open Unity Hub.
3. Select **Add Project from Disk**.
4. Select the cloned Side-Souls directory.
5. Open the project using Unity 2022.3.31f1.
6. Open a game scene and enter Play Mode.

## Project Structure

```text
Side-Souls/
├── Assets/
├── Packages/
├── ProjectSettings/
├── .vscode/
├── .gitignore
└── README.md
```

## Project Status

Side Souls is an academic game development prototype created to explore game programming, procedural generation, and collaborative software engineering.

The project is not a commercially released game.

## Acknowledgments

Developed as part of a software engineering course at California State University, Northridge.

Inspired by the Dark Souls series developed by FromSoftware.
