# Chess game review

A single-page chess analyzer. Paste a PGN, and Stockfish — compiled to
WebAssembly and running inside your own browser — grades every move and
shows the better move on the board.

Nothing is uploaded anywhere. There is no server, no account, no API key.

## Putting it on GitHub Pages

1. Create a new repository on github.com (public is fine).
2. Upload all five files to the root of the repository:
   - index.html
   - chess.js
   - stockfish.wasm.js
   - stockfish.wasm
   - stockfish.js
3. In the repository: Settings -> Pages -> under "Build and deployment"
   set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Wait about a minute. Your page appears at
   https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/

## Running it on your own computer

Opening index.html by double-clicking will NOT work. Browsers block
JavaScript modules loaded from file:// addresses. Serve it instead:

    cd into-this-folder
    python3 -m http.server 8000

then open http://localhost:8000

## Using it

Paste a PGN, pick a depth, press Analyze. Depth 12 is a good balance —
expect roughly 20 to 60 seconds for a full game. Depth 16 is noticeably
stronger and several times slower.

Once it finishes: the top buttons put White or Black at the bottom, and
every grade and explanation shown is about whichever side is at the bottom.
Previous and Next sit above the board, the slider jumps to any move, and the
grade and explanation appear underneath. The move played is highlighted in
its grade colour; when there was something better, those two squares are
highlighted in green.

Arrow keys step through the game.

## How moves are graded

Each position is searched once. A move's cost is the difference between
the best evaluation available and what the position was worth after the
move, measured in pawns.

| Grade | Meaning |
| --- | --- |
| Brilliant | A sound sacrifice in a position that is not already decided |
| Great | The only move that holds; every alternative gives ground |
| Best | The engine's first choice |
| Excellent | Within 0.25 pawns of the best move |
| Good | Gives up less than 0.6 pawns |
| Inaccuracy | 0.6 to 1.2 pawns |
| Mistake | 1.2 to 2.5 pawns |
| Blunder | More than 2.5 pawns |

These thresholds are a common convention, not an official standard, so a
label here may differ from what another site shows for the same move.

## Credits

- Stockfish 10 compiled to WebAssembly: https://github.com/niklasf/stockfish.js (GPL-3.0)
- chess.js for move legality and PGN parsing: https://github.com/jhlywa/chess.js (BSD-2-Clause)

Stockfish is licensed under the GPL v3. Because this page ships the
compiled engine, keep the Copying.txt / licence text with it if you
redistribute, and keep the links above.
