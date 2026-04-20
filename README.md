# TicTacToe-App

Console-based Tic-Tac-Toe game (Human vs Computer) — Java.

---

## How to Run

```bash
javac src/TicTacToe.java
java -cp src TicTacToe
```

---

## Use Cases

| UC | Branch | Goal |
|----|--------|------|
| UC1 | [`uc1-display-board`](https://github.com/Aaditya-Anand11/TicTacToe-App/tree/uc1-display-board) | Display empty 3×3 board |
| UC2 | [`uc2-toss`](https://github.com/Aaditya-Anand11/TicTacToe-App/tree/uc2-toss) | Toss to decide first player and assign symbols |
| UC3 | [`uc3-user-input`](https://github.com/Aaditya-Anand11/TicTacToe-App/tree/uc3-user-input) | Accept user slot input (1–9) |
| UC4 | [`uc4-slot-to-index`](https://github.com/Aaditya-Anand11/TicTacToe-App/tree/uc4-slot-to-index) | Convert slot number to board row/col index |
| UC5 | [`uc5-validate-move`](https://github.com/Aaditya-Anand11/TicTacToe-App/tree/uc5-validate-move) | Validate move (bounds + empty cell) + full game |

---

## UC1 — Display Empty Board

**Goal:** Display an empty 3×3 Tic-Tac-Toe board on the console.

**Flow:** `User runs program → initBoard() → printBoard()`

**Key Concepts:** 2D Array, Initialization Logic, Nested Loops, Console Output

**Methods:**
| Method | Description |
|--------|-------------|
| `initBoard()` | Fills all 9 cells with `'-'` |
| `printBoard()` | Prints board with nested loops |

**Sample Output:**
```
| - | - | - |
| - | - | - |
| - | - | - |
```

---

## UC2 — Toss to Decide First Player and Symbol

**Goal:** Randomly decide who plays first and assign X or O.

**Flow:** `Game starts → toss() → assign X/O → set playerTurn`

**Key Concepts:** Random Number Generation, Conditional Logic, Game State Variables

**Methods:**
| Method | Description |
|--------|-------------|
| `toss()` | `Random.nextInt(2)` decides first player, assigns symbols |

---

## UC3 — Accept User Slot Input (1–9)

**Goal:** Allow the user to enter a valid slot number between 1 and 9.

**Flow:** `User enters slot → Scanner reads input → validate range → return slot`

**Key Concepts:** User Input Handling, Method Creation, Separation of Concerns

**Methods:**
| Method | Description |
|--------|-------------|
| `getUserSlot()` | Reads integer input, re-prompts if invalid (non-int or out of range) |

---

## UC4 — Convert Slot (1–9) to Board Index

**Goal:** Convert user-entered slot into row and column indices for the 2D array.

**Flow:** `Slot entered → slotToIndex() → row & col generated`

**Key Concepts:** Zero-based Indexing, Division and Modulo, Utility Methods

**Formula:**
```
row = (slot - 1) / 3
col = (slot - 1) % 3
```

**Slot → Index Mapping:**
```
 1 | 2 | 3        [0][0] | [0][1] | [0][2]
 4 | 5 | 6   →   [1][0] | [1][1] | [1][2]
 7 | 8 | 9        [2][0] | [2][1] | [2][2]
```

---

## UC5 — Validate User Move

**Goal:** Ensure the move is within bounds and the cell is not already taken.

**Flow:** `Row & col received → isValidMove() → accepted or rejected`

**Key Concepts:** Conditional Logic, Boundary Checking, Defensive Programming

**Methods:**
| Method | Description |
|--------|-------------|
| `isValidMove(row, col)` | `true` if row/col are 0–2 **and** `board[row][col] == '-'` |

---

## All Methods Summary

| Method | UC | Description |
|--------|----|-------------|
| `initBoard()` | UC1 | Initialize 3×3 board with `'-'` |
| `printBoard()` | UC1 | Print board with nested loops |
| `toss()` | UC2 | Randomly assign X/O and first turn |
| `getUserSlot()` | UC3 | Read valid slot input (1–9) |
| `slotToIndex(slot)` | UC4 | Convert slot → row/col |
| `isValidMove(row, col)` | UC5 | Check bounds and empty cell |
