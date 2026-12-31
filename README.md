# Connect 4

> **This repo has moved.** The game now lives in [blood-arcade](https://github.com/CodeLawd/blood-arcade/tree/main/games/connect-4).

**[Play it here](https://blood-arcade.vercel.app/connect-4/index.html)**. It is one of the games in the [Blood Arcade](https://github.com/CodeLawd/blood-arcade).

Connect 4 against Smirk, a smug robot. The board is its body, its head slides over the column it is
thinking about, and when it has a forced win it tells you: "I win in 5 moves. Nothing you can do."

All rules and all thinking are written in [Blood](https://github.com/anomalyco/blood) and run in your
browser as 17 KB of WebAssembly. JavaScript only draws and handles input.

## Play

Open `dist/index.html`. It is one file and needs no server.

Tap a column to drop a disc, or press, slide and let go. Keys `1` to `7` work too. First to get four
in a row wins: across, up or diagonal. Choose Easy, Medium or Hard, and who starts. After a game you
can share the result. When the page is on a website, the shared text has a link that replays the game.

## How the Blood part works

| File | What it does |
|---|---|
| [`src/board.blood`](src/board.blood) | The rules. A player's discs are one 64-bit number, so finding a line takes a few shifts. |
| [`src/search.blood`](src/search.blood) | Looks ahead: alpha-beta search, best moves first, with a table of positions already seen. |
| [`src/robot.blood`](src/robot.blood) | The three levels, and deepening one disc at a time within a budget. |
| [`src/exports.blood`](src/exports.blood) | The few functions the page can call. |

**Certain or just a guess.** Every score is one or the other. A score above 20 or below -20 is a proof
that someone wins by a known disc, whatever the other player does. Everything else is a guess from
counting open lines. Smirk announces a win, a loss or a draw only from a proof.

**The levels.** All three take a win in one and block yours.

- Easy does not look ahead. It never checks what its own disc allows next, so it can hand you a win.
- Medium looks 4 discs ahead and picks at random between moves that are about as good.
- Hard looks deeper and deeper for up to 2.5 seconds a move.

**The search never freezes the page.** It runs in a Web Worker made from a Blob, which also works from
`file://`. The module has no clock, so the worker asks for 300,000 positions at a time and stops when
time is up. The table keeps what was learnt between slices.

### How strong is Hard?

Strong, but not proven perfect from the first move. Measured in Node on an Apple silicon Mac, with
2.5 seconds a move and other work running at the same time:

| Discs on the board | Random positions | Solved in time | Move as good as the best |
|---|---|---|---|
| 0 | the empty board | no; about 19 discs ahead | not measured |
| 8 | 10 | 5 | 10 |
| 10 | 31 | 24 | 31 |
| 12 | 110 | 108 | 110 |

"As good as the best" means the move keeps the same result: win, draw or loss. The first few moves
rest on guesses, and slower devices look less far. An opening book would close that gap.

## Build and test

You need Blood 0.0.28, Node 22 or later, and a `clang` and `wasm-ld` that can build WebAssembly (on a
Mac: `brew install llvm lld`; set `BLOOD_CC` and `BLOOD_WASM_LD` if they are somewhere else).

```sh
./build.sh                    # check, lint, test, build Wasm, make dist/index.html
./build.sh page               # only the page, after a change in web/
node test/play.mjs            # play the built page in headless Chrome: a win, a loss, a draw
node test/measure.mjs 10 45   # measure Hard on random positions with 10 discs
```

The Blood tests try all 69 winning lines, compare the fast rules with a slow referee on random games,
and compare the search with a plain brute-force solver on late positions. They also check that no
level misses a win in one or a block, and that an announced win arrives on time.

## Licence

MIT, see [LICENSE](LICENSE). The built page contains parts of Blood's runtime; its notice is in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
