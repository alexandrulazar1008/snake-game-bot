# Snake AI Project 🐍

Hey! This is a project I'm working on. It's a classic Snake game built from scratch using Python and Pygame. But the main goal isn't just to play it myself—I'm building an AI bot to play it perfectly!

## What I've Done So Far
- Implemented the core game logic (snake movement, food generation, collision detection).
- Added a high score system that saves to a file.
- Basic UI with score tracking.

## The AI Part (Coming Soon!)
I'm currently taking a Data Structures & Algorithms class, so I want to apply what I'm learning here. The plan is to create a bot that finds the shortest path to the apple using graph traversal algorithms.

I'm looking into:
- **BFS (Breadth-First Search)**: To find the shortest path to the food.
- **A* Search**: Maybe for optimization later?
- **Hamiltonian Cycles**: If I want the snake to fill the entire screen without dying (so cool!).

## How to Run it
First, make sure you have pygame installed:
```bash
pip install pygame
```

Then run the game (make sure you are in the project root):
```bash
python src/main.py
```

## Controls
- **Arrow Keys**: Move the snake
- **Q**: Quit
- **C**: Play Again (when game over)
