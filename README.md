# ♟️ Chess Engine in C++

A chess engine built from scratch using **C++**, focusing on bitboard representation, efficient attack generation and modular move generation.

The goal of this project is to develop a functional chess engine while exploring low-level chess programming concepts, C++ architecture and algorithmic optimization.

## Current Features

### 1. Board Representation
- Implemented a `Board` class to manage the chess position.
- Uses **64-bit bitboards (`uint64_t`)** to represent piece positions.
- Maintains separate bitboards for both colors and all six piece types.
- Uses strongly typed enums for:
  - `Color` – White and Black.
  - `PieceType` – Pawn, Rook, Knight, Bishop, Queen and King.
  - `Square` – All 64 chessboard squares.
- Implements piece placement, removal and movement.
- Supports white, black and combined occupancy calculations.

### 2. Attack Generation

Implemented attack generation using bitwise operations and board coordinates.

| Piece | Implementation |
|---|---|
| Pawn | Pawn attack generation |
| Knight | Offset-based attack generation |
| Bishop | Sliding diagonal attacks |
| Rook | Sliding horizontal and vertical attacks |
| Queen | Combination of bishop and rook attacks |
| King | Adjacent-square attack generation |

**Sliding piece generation** uses directional traversal, stopping at board boundaries and occupied squares.

Friendly pieces block movement, while enemy-occupied squares are included as potential capture destinations.

### 3. Move Generation

Implemented a modular move generation system using a dedicated `moveGen` namespace.

- Uses `std::vector<Move>` to store generated moves dynamically.
- Passes the current board through a `const Board&` reference.
- Determines friendly and enemy occupancy based on the side to move.
- Reuses attack-generation functions to calculate possible destinations.
- Converts set bits in attack bitboards into individual `Move` objects.
- Implemented knight move generation.

### 4. Move Structure

Created a dedicated `Move` structure to represent individual chess moves.

Each move stores:
- Source square
- Destination square
- Moving piece type
- Capture flag
- Promotion flag
- Castling flag
- En passant flag

### 5. Board State Management

The board maintains additional game-state information:

- Side to move
- En passant target square
- Castling rights
- Half-move clock
- Full-move number

## 🛠️ Tech Stack

- **Language:** C++
- **Build System:** CMake
- **Data Structures:** Bitboards, Arrays, STL Vectors
- **Core Concepts:** Object-Oriented Programming, Namespaces, Enums, Bitwise Operations, References and Const Correctness

## Project Structure

```text
ChessEngine/
│
├── src/
│   ├── Board.cpp
│   ├── Attacks.cpp
│   ├── MoveGen.cpp
│   └── main.cpp
│
├── include/
│   ├── Board.h
│   ├── Attacks.h
│   ├── Move.h
│   └── MoveGen.h
│
├── CMakeLists.txt
│
└── README.md
```

*Note: Update the directory layout to match the actual project structure if your headers and source files are organized differently.*

## ⚙️ Building the Project

The project uses CMake.

```bash
cmake -S . -B build
cmake --build build
```

Run the generated executable from the build directory according to your platform and CMake configuration.

## Development Approach

The engine is being developed incrementally:

1. Establish bitboard-based board representation.
2. Implement and test attack generation for individual pieces.
3. Build modular move generation.
4. Implement move execution and board-state updates.
5. Filter pseudo-legal moves to obtain legal moves.
6. Add search algorithms and position evaluation.
7. Integrate a graphical user interface.


---

**Status:** Under Development 
The project is under development and not yet finished.
Built as a learning project to understand chess programming, C++ development and efficient algorithm design.
