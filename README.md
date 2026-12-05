# Adversarial Search — Connect Four (Minimax + Alpha-Beta Pruning)

A Jupyter notebook that builds a Connect Four game environment and an AI opponent using
**depth-limited minimax with alpha-beta pruning** and a hand-written **heuristic evaluation function**.

## What's inside

| Step | Description |
|---|---|
| 1-2 | 6×7 environment, state description, formal game functions (`PLAYER`, `ACTIONS`, `RESULT`, `TERMINAL`, `UTILITY`) |
| 3 | Heuristic evaluation (window scoring + center-column bonus) |
| 4 | Human vs Human (click a column) |
| 5 | Depth-limited Minimax + Alpha-Beta pruning (center-first move ordering) |
| 6 | Verification: alpha-beta returns the same value/move as plain minimax with ~5-30× fewer nodes; tactical tests; AI self-play |
| 7 | Human vs AI (click a column; you play Red, AI plays Yellow) |

## Installation

Requires **Python 3.9+**.

1. Clone the repository:
   ```bash
   git clone https://github.com/ishan9890/IA.git

   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```
   *(Conda alternative: `conda create -n connect4 python=3.11 && conda activate connect4`)*
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `connect_four_minimax.ipynb` and choose **Kernel → Restart & Run All**
   (about 30 seconds; the plain-minimax comparison in Step 6 is the slowest part).

## Usage

- **Human vs Human / Human vs AI:** click a column on the board to drop a piece. Run the small "RESET" cell below each game to start over.
- **AI strength:** change `AI_DEPTH` in Step 7 (default 5; higher = stronger but slower).
- The notebook falls back to the static `inline` backend if `ipympl` is missing, so it still runs top to bottom; only the click-to-play boards need the interactive backend.
- In JupyterLab, if the board does not respond to clicks, make sure `ipympl` is installed in the same environment as the kernel.

## Files

- `connect_four_minimax.ipynb`: the notebook (saved with outputs)
- `requirements.txt`: Python dependencies
- `README.md`: this file