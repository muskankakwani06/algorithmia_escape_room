# Algorithmia Escape Room

**An Interactive AI & Algorithm Visualization Platform (Gamified Learning Experience)**

**[View Live Demo](https://algorithmia-escape-room.vercel.app/)**

## Overview

**Algorithmia Escape Room** is a browser-based, interactive learning platform that transforms classical AI and pathfinding algorithms into an engaging, gamified experience.

Built with a Hogwarts-inspired theme, the application challenges users to unlock four algorithmic “doors,” each powered by a distinct algorithm. The system visualizes decision-making processes in real time, enabling users to intuitively understand how algorithms explore, evaluate, and optimize solutions.

**This project emphasizes:**
- Algorithm transparency through visualization
- Experiential learning via interaction
- Clean implementation using vanilla web technologies

---

## Key Features

### Algorithm Visualization
- Step-by-step and real-time execution.
- Node exploration and path construction displayed visually.
- Clear differentiation between visited, frontier, and optimal paths.

### Integrated Learning System
Built-in educational panels explaining:
- Algorithm intuition
- Time/space complexity
- Use-case scenarios

### Procedural Maze Generation
- Dynamically generated environments.
- Ensures non-repetitive problem spaces.
- Useful for testing algorithm performance variability.

### Performance-Based Scoring
Scores calculated based on:
- Path optimality
- Exploration efficiency
- Encourages algorithm comparison

### Custom Visual Agents
- Thematic agents (e.g., owl, wizard).
- Enhances engagement without affecting the underlying logic layer.

---

## Algorithm Modules

| Door | House | Algorithm | Core Concept |
| :---: | :--- | :--- | :--- |
| **I** | Gryffindor | `Breadth-First Search (BFS)` | Shortest path in unweighted graphs |
| **II** | Ravenclaw | `Depth-First Search (DFS)` | Deep traversal & backtracking |
| **III** | Hufflepuff | `A* Search` | Heuristic-driven optimal pathfinding |
| **IV** | Slytherin | `Minimax + Alpha-Beta Pruning` | Adversarial decision-making |

---

## User Controls

| Control | Function |
| :---: | :--- |
| **Play/Pause** | Run or halt algorithm execution |
| **Step** | Execute one iteration at a time |
| **New Maze** | Generate a fresh environment |
| **Learn** | Toggle algorithm explanation panel |

---

## Architecture & Design

The application follows a modular, separation-of-concerns architecture:

- **UI Layer:** Handles rendering and interaction.
- **Core Engine (`game.js`):** Manages state, routing, and control flow.
- **Algorithm Modules:** Independent implementations for scalability.
- **Visualization Layer:** HTML5 Canvas-based rendering engine.

---

## Project Structure

```text
algorithmia_escape_room/
├── index.html          # Main application entry point
├── css/
│   └── style.css       # Thematic styling, animations, and layout
└── js/
    ├── main.js         # Bootstraps the application on load
    ├── game.js         # Core logic, state management, and logic routing
    ├── bfs.js          # Door I: Gryffindor Logic
    ├── dfs.js          # Door II: Ravenclaw Logic
    ├── astar.js        # Door III: Hufflepuff Logic
    └── minimax.js      # Door IV: Slytherin Logic
```
