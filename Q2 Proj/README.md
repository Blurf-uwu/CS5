# Q2 Proj — Stack ADT Applications

## Overview

`Q2 Proj` is a modular Python command-line application built around a custom **Stack Abstract Data Type (ADT)**. It demonstrates three classic stack-based algorithms—balanced parentheses checking, infix-to-prefix (Polish notation) expression conversion, and 2D maze solving with depth-first backtracking—wrapped in an interactive CLI menu and an automated `unittest` suite.

### Architecture & Module Dependencies

```
main.py  (CLI menu + unittest suite)
 ├── stack_adt.py       (Module 1: Stack ADT)
 ├── expr_processor.py  (Module 2: Parentheses checker & infix-to-prefix converter)
 │    └── stack_adt.py
 └── maze_solver.py     (Module 3: Stack-based 2D maze solver)
      └── stack_adt.py
```

### How to Run

From inside the `Q2 Proj` directory:

```bash
python main.py
```

---

## Individual File Purposes

### 1. `stack_adt.py` — Stack Abstract Data Type (Module 1)

**Purpose:** Provides the foundational LIFO (Last-In, First-Out) `Stack` class shared by every other module in the project.

- **`Stack` class** (backed by `self.items`, where the end of the list is the top of the stack):
  - `__init__()` — Initializes an empty stack.
  - `isEmpty()` — Returns `True` if the stack has no items, `False` otherwise.
  - `push(item)` — Pushes an item onto the top of the stack.
  - `pop()` — Removes and returns the top item; raises `IndexError` if the stack is empty (instead of returning `None`, so bugs surface immediately).
  - `peek()` — Returns the top item without removing it; raises `IndexError` if the stack is empty.
  - `size()` — Returns the number of items currently on the stack.
  - `__str__()` — Formats items from bottom to top separated by spaces for printing/debugging without exposing `self.items` directly.

---

### 2. `expr_processor.py` — Expression Validator & Infix-to-Prefix Converter (Module 2)

**Purpose:** Uses `Stack` from `stack_adt.py` to validate balanced parentheses, tokenize and syntax-check infix math expressions, and convert them into Polish (prefix) notation.

- **Constants:**
  - `PRECEDENCE = {"^": 3, "*": 2, "/": 2, "+": 1, "-": 1}` — Operator precedence table.
- **Functions:**
  - `parChecker(symbol_string)` — Scans left to right, pushing `'('` onto a `Stack` and popping on `')'`. Fails early (`False`) if `')'` appears when the stack is empty, and returns `True` only if the stack is empty at the end.
  - `tokenize(expr)` — Splits an expression string into tokens, grouping contiguous alphanumeric characters into multi-character operands (e.g., `"AB"`, `"10"`), skipping spaces/tabs, keeping operators and parentheses as separate tokens, and raising `ValueError` on unrecognized characters.
  - `check_infix(tokens)` — Validates infix token ordering using an `expect_operand` state flag to ensure operands, operators, and parentheses appear in valid positions (raising `ValueError` on empty or malformed expressions).
  - `infix_to_prefix(expr, show_steps=False)` — Validates parentheses (`parChecker`), tokenizes (`tokenize`), and checks infix syntax (`check_infix`). Converts to prefix notation via a right-to-left scan using a `Stack` (accounting for right-associativity of `^`), flushes remaining operators, and reverses the output list. When `show_steps=True`, prints a step-by-step trace table (`token`, `stack (bottom->top)`, `output`).

---

### 3. `maze_solver.py` — Stack-Based 2D Maze Solver (Module 3)

**Purpose:** Uses `Stack` from `stack_adt.py` to parse, validate, solve, and render 2D text-based mazes via iterative depth-first search (DFS) with backtracking.

- **Constants:**
  - Symbols: `WALL = "|"`, `START = "S"`, `EXIT = "E"`, `OPEN = "."`.
  - `DIRECTIONS` — Neighbor exploration order: `up` `(-1, 0)`, `right` `(0, 1)`, `down` `(1, 0)`, `left` `(0, -1)`.
  - `SAMPLE_MAZE` — Built-in 10×10 demo maze.
- **Functions:**
  - `make_grid(lines)` — Converts string rows into a 2D character grid (skipping blank lines). Raises `ValueError` on invalid characters, an empty grid, or if the maze does not contain exactly one `'S'` and one `'E'`.
  - `load_maze_from_file(filename)` — Reads a text file and passes its lines to `make_grid`.
  - `find_char(grid, target)` — Returns the `(row, col)` tuple of the first occurrence of `target`, or `None`.
  - `in_bounds(grid, r, c)` — Checks whether `(r, c)` is inside the grid (supporting rows of varying lengths).
  - `solve_maze(grid)` — Tracks the current path on a `Stack` of `(row, col)` tuples alongside `visited` and `walls_hit` lists and a `log` list. Moves to the first unvisited open/exit neighbor in `DIRECTIONS` order, logs unique wall collisions, and pops from the stack to backtrack out of dead ends. Returns `(found, path, log)`, reconstructing `path` from start to exit.
  - `maze_to_string(grid, path=None)` — Formats the grid as a printable string, marking open cells (`'.'`) on `path` with `'*'` if a path is provided.

---

### 4. `main.py` — Interactive CLI Menu & Test Suite (Module 4)

**Purpose:** Serves as the application entry point, combining an automated `unittest` suite with an interactive console menu.

- **Unit Tests (`unittest.TestCase` subclasses + `run_tests()`):**
  - `TestStack` — Tests empty state, `push`/`size`, LIFO `pop` order, non-destructive `peek`, `IndexError` on empty `pop`/`peek`, and tuple storage.
  - `TestParChecker` — Tests balanced expressions, strings without parentheses, missing closing parentheses, early failures, mismatched order, and MP4 test cases.
  - `TestTokenize` — Tests `tokenize` (multi-digit/letter operands, invalid characters) and `check_infix` (valid and invalid token sequences).
  - `TestInfixToPrefix` — Tests operator precedence, nested parentheses, left-associativity (`-`, `/`), right-associativity (`^`), multi-character operands, single operands, and error handling.
  - `TestMaze` — Tests solving `SAMPLE_MAZE`, backtrack and wall-collision logging, dead-end recovery, unsolvable mazes, adjacent start/exit, loop handling, invalid maze `ValueError`s, temporary file loading, and `maze_to_string` path marking.
  - `run_tests()` — Runs all five test classes with `TextTestRunner(verbosity=2)` and prints the pass count and percentage.
- **Interactive Menu (`print_menu()` and `main()`):**
  - `1` (`check_parens_menu`) — Checks if a user-entered expression has balanced parentheses.
  - `2` (`convert_menu`) — Converts a user-entered infix expression to prefix, with an optional step-by-step stack trace.
  - `3` (`sample_maze_menu`), `4` (`file_maze_menu`), `5` (`typed_maze_menu`) — Solves the built-in `SAMPLE_MAZE`, a maze loaded from a file, or a maze typed row-by-row via `run_maze(grid)`, optionally displaying the traversal log and printing the `*`-marked solution and coordinate path.
  - `6` (`run_tests`) — Executes the full unit test suite.
  - `0` — Exits the program (also catches `KeyboardInterrupt` and `EOFError` for clean exit).
