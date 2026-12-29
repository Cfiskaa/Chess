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

## Screen sizes

The layout adapts at three breakpoints:

| Width | Layout |
| --- | --- |
| Under 760px (phones) | Single column. Board fills the width, controls stacked. |
| 760 to 1079px (tablets) | Single column, wider. Board capped at 560px and centred. |
| 1080px and up (desktop) | Two columns: setup on the left, review on the right, with the board and the written analysis side by side. |
| 1400px and up | Same, with more room given to both columns. |

Nothing is hidden at any size - the smaller layouts stack the same content
rather than dropping it. On desktop the move text stays pinned beside the
board while you scroll, and the left and right arrow keys step through moves.

## Appearance

Open the "Appearance" panel to change things:

- **10 piece styles.** Two are real artwork sets (Cburnett and Staunty).
  Solid, Serif, Outline, Flat and High contrast are different treatments of
  the Unicode chess characters, so they share the same underlying shapes.
  Letters, Minimal shapes and Blocks are drawn by the page itself.
- **10 board themes:** Walnut, Forest, Ocean, Slate, Newsprint, Sand, Ice,
  Orchid, Coral and Midnight.
- **Your own colours.** Tick "Use my own colours" and set the light squares,
  dark squares, page background, board border, and both piece colours.
  Outlines flip automatically so pieces stay visible against whatever you pick.

Choices are saved in your browser and restored next visit. "Reset appearance"
puts everything back.

Note: the two artwork sets have their colours baked into the drawings, so the
piece-colour pickers do not affect them. Pick one of the other eight styles if
you want custom piece colours.

## Loading games from Chess.com

Type a Chess.com username and press Load. The page reads that account's
published games through Chess.com's public API, lists the 25 most recent, and
analyzes whichever one you pick, with the board already turned to that
player's side.

This only works for games that are public on Chess.com. The requests go from
your browser straight to Chess.com — nothing passes through any server of
mine. If the browser blocks the cross-site request you will see an error, and
pasting a PGN by hand still works.

## Credits

- Stockfish 10 compiled to WebAssembly: https://github.com/niklasf/stockfish.js (GPL-3.0)
- chess.js for move legality and PGN parsing: https://github.com/jhlywa/chess.js (BSD-2-Clause)
- Cburnett piece artwork by Wikipedia users Cburnett and Rfc1394,
  via cm-chessboard (CC BY-SA 3.0)
- Staunty piece artwork from Lichess, via cm-chessboard
  (CC BY-NC-SA 4.0 - non-commercial use only)
- Game data from the Chess.com Published Data API

Stockfish is licensed under the GPL v3. Because this page ships the
compiled engine, keep the licence file with it if you redistribute, and keep
the links above.

The Staunty pieces are licensed for non-commercial use only. Personal use and
a personal GitHub Pages site are fine. If you ever put this behind a paywall
or use it commercially, delete the Staunty entry from PIECE_STYLES in
index.html and the staunty paths from pieces.js.
