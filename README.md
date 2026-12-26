# SHIVAM's CHESS

A personal chess review and practice page for the Chess.com account `shivamisplaying`. It runs entirely in the browser: the page downloads the account's public games from Chess.com and analyses them with Stockfish, which also runs in the browser. There is no server and no login.

Live page (GitHub Pages): https://shivamgupta-yo.github.io/shivam-chess/

This README was written on 26 December 2026 from the code in this repository (commit `e0868b7`, 20 December 2026) and from the notes of the sessions in which the page was built (17 to 20 December 2026).

## What the page does

The page has four tabs.

### Review

- Takes the 10 most recent games in the selected time control and analyses every position with Stockfish, showing the top 3 engine lines.
- Engine depth can be set to 14, 16, 18 (default) or 20. "Go deeper" re-analyses the current position to depth 24.
- Each move is labelled book, best, good, inaccuracy, mistake or blunder. The label comes from how much the move lowered the player's winning chances (an expected-score value computed from the engine evaluation). Book moves are those that stay inside the embedded opening list.
- Shows an accuracy percentage per side and per phase (opening, middlegame, endgame), an evaluation graph, and up to 3 turning points per game.
- Move notes give a reason for a move. Each reason is re-checked on the board by separate code before it is shown, and is left out if the check fails.
- Controls: step through moves, auto-play, flip the board, jump to the next mistake, play on from any position against the engine, and a focus mode. Keyboard: left and right arrows, Home, End, `f` to flip, space for auto-play, Escape to leave a side line.

### Openings

- Report: the openings played most often, grouped by opening family and colour (up to 6 per colour), with results.
- Master games: for a selected position, the moves played in master games and their results, taken from the Lichess masters opening explorer (`explorer.lichess.ovh/masters`).
- Opponents' replies: what opponents played against these openings.
- Traps: 8 named opening traps with move orders taken from Wikipedia (Queen's Gambit Accepted rook trap, Rubinstein Trap, Elephant Trap, Lasker Trap, Englund Gambit trap, Kieninger Trap, Magnus Smith Trap, Siberian Trap). All 8 are listed, sorted by how often the player's own games started that way. Each trap can be watched move by move, practised from the side that sets it or the side that avoids it, and links to its Wikipedia article.

### Practice

- Puzzles: built from the player's own mistakes, blunders and missed wins in the reviewed games. Each puzzle position is checked again at depth 20 before an answer is graded, and puzzles that fail this check are dropped.
- Guess the move: replay a reviewed game and guess each move before it is shown.
- Opening drill: the player's own opening moves as flash cards, repeated with spaced repetition (review intervals of 0, 1, 3, 7, 14 and 30 days).
- Play the engine: four levels (Easy, Medium, Hard, Full strength), from the starting position or from a position in a game.

### Patterns

- Scans the last 25, 50, 100 (default) or 200 games of one time control at a lower depth (10) and keeps going in the background while the page is open.
- Accuracy by phase for the player and for opponents, and which phase holds most mistakes.
- Time trouble: mistake rate with little time left (under 20% of the base time) compared with more time, plus a clickable scatter plot of moves by clock time and loss.
- Game-by-game table (result, accuracy per phase, blunders, clock at the end). Clicking a game opens it in Review.
- Estimated FIDE rating, added on 20 December 2026. For every block of 10 games, the score and the opponents' average rating give a performance rating (FIDE Rating Regulations, table 8.1(a)). This is converted to a FIDE estimate with the ChessGoals Chess.com-to-FIDE comparison (the code says "updated July 2026"). Below Chess.com blitz 1,100 the survey has no data, so the code extends the trend and never goes under 1,400; such values are marked. The page shows its own note on how far to trust the estimate. This is a rough estimate, not an official rating.

## How it works

- Games: the page calls the Chess.com public API (`api.chess.com/pub/player/shivamisplaying/games/archives`, then the monthly archives), one request at a time, and keeps the latest 200 standard chess games. If the browser blocks the direct request, it retries the same address as a script request. The list is cached in the browser for 10 minutes; "Get latest games" fetches again.
- Engine: Stockfish.js 19 lite, single-threaded (`stockfish-19-lite-single.js` and `stockfish-19-lite-single.wasm`, from https://github.com/nmrugg/stockfish.js). The page first runs it as a Web Worker. If that fails, it tries a Blob worker and then the main thread, and remembers which way worked.
- Chess rules and PGN parsing: chess.js (Jeff Hlywa, BSD licence), included inside `index.html`.
- Opening names: a list of about 3,860 named opening lines with ECO codes, included inside `index.html`.
- Everything else (styles, piece images, code) is inside `index.html`. Fonts load from Google Fonts.

## What is stored in the browser

All results stay in the browser's `localStorage`, under keys starting with `cr1:`. Nothing is sent anywhere except the requests to Chess.com, Lichess and Google Fonts.

| Key | Contents |
|---|---|
| `cr1:gl` | Cached game list and when it was fetched |
| `cr1:a:<depth>:<game>` | Review analysis of a game at a given depth |
| `cr1:q:<game>` | Pattern-scan analysis of a game |
| `cr1:pz:...`, `cr1:s:...` | Puzzle checks and solved puzzles |
| `cr1:dr` | Opening drill progress |
| `cr1:m:<position>` | Cached Lichess master-game data |
| `cr1:depth`, `cr1:n`, `cr1:tc`, `cr1:lvl`, `cr1:engmode` | Settings: depth, number of games, time control, engine level, engine loading method |

Saved analysis for games that are no longer in the fetched list is deleted automatically. Analysis done on one computer or browser is not available on another. Clearing the browser's site data removes it.

On the first visit, analysing all 10 review games took about 20 minutes (build notes, 17 December 2026). Results are saved, so later visits only analyse new games.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page |
| `stockfish-19-lite-single.js` | Stockfish.js engine loader |
| `stockfish-19-lite-single.wasm` | Stockfish engine (WebAssembly) |
| `STOCKFISH-LICENSE.txt` | GNU GPL v3, the Stockfish licence |
| `README.md` | This file |

## Updating the page

1. In the repository, click Add file > Upload files, drop in the new file (usually `index.html`) and click Commit changes.
2. If a file arrives with the wrong ending after download (for example `index.txt`, `stockfish-19-lite-single.txt` or `.bin`), rename it back to the names in the table above. This happened on the first upload on 17 December 2026.
3. GitHub Pages republishes within a minute or two. If the old page still shows, press Ctrl+Shift+R.

To use the page for another Chess.com account, change `"user":"shivamisplaying"` in the `CFG` line near the top of the main script in `index.html`.

## History

- 17 December 2026: built and previewed as a Claude artifact. A Google Apps Script version was tried first and dropped, because the engine would not run inside the Apps Script page frame. The page was moved to GitHub Pages (this repository), where the engine and the game loading were both confirmed working on 17 December 2026.
- 17 December 2026: fix to the evaluation display.
- 20 December 2026: estimated FIDE rating added to the Patterns tab, with layout changes.

## Known limits

- The page reads only public Chess.com games, and only standard chess (variants are skipped).
- Analysis speed depends on the computer. The single-threaded lite engine is weaker and slower than full Stockfish.
- Labels and accuracy are engine estimates at the chosen depth; a deeper search can change them.
- The master-game panel depends on the Lichess explorer being reachable from the browser. If it does not answer, that panel stays empty and the rest of the page still works.
- The Patterns tab analyses at depth 10, which is shallower than Review.
- `index.html` still contains code for the dropped Apps Script version (`google.script.run`). It is not used because `CFG.direct` is `true`.

## Not confirmed when this README was written

- The Pages settings (branch and folder) could not be read from here. The build notes say Pages deploys from the `main` branch, root folder.
- The live page was not opened while writing this README.
- The source of the embedded opening-name list is not recorded in the code or in the build notes.

## Licence

Stockfish and Stockfish.js are under the GNU GPL v3 (see `STOCKFISH-LICENSE.txt`). Because this repository is public and serves the engine, the engine's source must stay available; it is at https://github.com/official-stockfish/Stockfish and https://github.com/nmrugg/stockfish.js. Chess pieces: Cburnett, CC BY-SA 3.0. Trap lines: Wikipedia. chess.js: BSD licence, Jeff Hlywa.
