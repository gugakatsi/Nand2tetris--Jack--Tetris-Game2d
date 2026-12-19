# Jack Tetris

A Tetris implementation written in Jack, targeting the Hack computer architecture from the Nand2Tetris course.

Developed in 2025 as an exploration of game development, computer architecture, algorithms, and software design within the constraints of a minimal programming language and computing platform.

The game uses the Jack operating system APIs for graphics, keyboard input, and memory allocation without relying on an external game engine.

## Features

- Classic 10 × 20 Tetris board
- Seven tetromino types
- Piece movement and rotation
- Gravity and collision detection
- Piece locking and line clearing
- Seven-bag randomization
- Fisher–Yates shuffling
- Linear congruential random number generator
- Next-piece preview
- Scoring and level progression
- Increasing gameplay difficulty
- Game-over and retry screens
- Player action queue
- Scene-based game architecture

## Architecture

The implementation is divided into independent classes responsible for application orchestration, gameplay, rendering, input, and game rules.

| Module | Responsibility |
|---|---|
| `Game` | Game loop and scene management |
| `MainScene` | Gameplay orchestration |
| `RetryScene` | Game-over screen and results |
| `Grid` | Board representation, collisions, and line clearing |
| `Block` | Tetromino movement and rendering |
| `BlockFactory` | Tetromino definitions and rotations |
| `BagRandom` | Seven-bag randomization |
| `Scores` | Scoring and level progression |
| `NextShapeLabel` | Upcoming piece preview |
| `EventEmitter` | Experimental event distribution |
| `InputHandler` | Experimental keyboard input abstraction |

## Technology Stack

- Jack programming language
- Hack computer architecture
- Nand2Tetris virtual machine
- Jack OS APIs

## Running the Game

Requires the Nand2Tetris software tools.

1. Compile the `Tetris` directory using the Jack Compiler.
2. Open the Nand2Tetris VM Emulator.
3. Load the compiled Tetris directory.
4. Run the program.

## Controls

| Key | Action |
|---|---|
| Left Arrow | Move left |
| Right Arrow | Move right |
| Up Arrow | Rotate piece |
| R | Restart from the game-over screen |

## Project Goals

- Explore game development on a constrained computing platform.
- Implement game mechanics without a conventional game engine.
- Practice explicit memory management.
- Implement randomization and shuffling algorithms.
- Explore modular game architecture in a language without inheritance or interfaces.
- Understand the relationship between high-level programs, virtual machine instructions, and computer hardware.

## Project Status

The original implementation is preserved as a record of that learning experience. Some gameplay mechanics, memory management routines, and experimental architectural components remain incomplete.
