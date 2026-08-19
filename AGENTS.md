# AI-Mazesolver

A small Python program that solves a text maze with DFS/BFS and renders a colored PNG of the maze and solution path. See `README.md` for the basic run command.

## Cursor Cloud specific instructions

- This is a single-service CLI app (no web server, no database). Dependencies: `pillow` only (`requirements.txt`).
- The update script installs `pillow` into a `.venv` virtualenv at the repo root. Run scripts with `.venv/bin/python`.
- Two entry points exist:
  - `python maze.py <maze.txt>` — prompts on stdin `Enter which search you want BFS/DFS ?` (type `BFS` or `DFS`). In a non-interactive shell, pipe input, e.g. `echo "BFS" | .venv/bin/python maze.py maze2.txt`. Note: if the input is neither `BFS` nor `DFS`, no frontier is created and it raises `UnboundLocalError`.
  - `python temp.py <maze.txt>` — same solver but hardcoded to DFS, no prompt.
- Both entry points write the rendered solution to `maze.png` in the current directory (overwrites any existing `maze.png`).
- Maze inputs (`maze1.txt`, `maze2.txt`, `maze3.txt`) must contain exactly one `A` (start) and one `B` (goal); `#` (or any non-space) is a wall.
- There is no lint config and no automated test suite in this repo.
