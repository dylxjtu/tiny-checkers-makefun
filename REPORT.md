# tiny-checkers report

## Design

`main.py` (4,055 bytes) is a zlib+base85 packed ~7.3 KB Python engine
behind a one-line unpacker. It plays the HTTP env protocol (POST /game,
/move, /resign) with urllib, stdlib only, reads no other file.

- Bitboard: 32 squares in four Python ints, precomputed step/jump tables
  and diagonal-path masks; single-pass move generation (captures only
  when any exists, multi-jumps via DFS, crowning ends the move).
- Search: negamax alpha-beta with PVS, transposition table (mate scores
  not stored), capture quiescence, iterative deepening under a
  deterministic node budget (20k-110k by piece count, scaled by opponent
  rating and game index, hard cumulative ceiling keeping thinking well
  under 360 s). Captures do not consume depth. Ordering: TT move, captures,
  killers, crowning bonus. LMR, null-move pruning, aspiration and history
  ordering were tested and removed — each measured worse.
- Evaluation (material+PST incremental): man 100, king 150; man PST
  (advancement, center, edge, back-rank guard, center-four), king center
  PST; material-ahead amplification; safe mobility difference; supported
  and runaway men; king-phase/endgame terms; 40-ply draw pressure (side
  ahead pushed to progress, side behind to shuffle). Mate resigns at once.

## Local testing

Practice trials run the kit env locally (`program/env/server.mjs` with
`MAKEFUN_ENV_DATA_DIR` at `practice/trial-N/input/env`), scored by
`program/scorer/score.mjs`. Packed engine (house PST noise varies ±80):

- trial 0: Elo 1117 (6W 10D 8L), think 218 s, worst move 1.2 s
- trial 2: Elo 1136 (4W 11D 9L), think 222 s, worst move 2.4 s
- trial 3: Elo 1102 (2W 11D 11L), think 121 s, worst move 1.3 s
- trial 6: Elo 1091 (2W 13D 9L), think 192 s, worst move 1.8 s

The readable build averaged 1160 over all 7 trials. Per level (packed):
L4 depth-6 12W 19D 8L; L5 depth-8 4W 21D 17L; handicap L7-L9 mostly
losses. No time losses after the node ceiling (earlier build hit 359 s).

Other checks: vs random mover 20W 0D 0L; rules unit tests pass (multi-jump
continuation, crowning stops, no backward man captures, blocked side
loses, 40-ply draw precedence, compulsory capture, score consistency);
determinism verified (identical move/score on repeat; node budgets only);
packed engine move-identical to the readable build on 236 positions.

## Weaknesses

Drawish vs depth-8 (converting small advantages is the main gap);
handicap levels rarely held; no ACF opening book; evaluation hand-tuned
(a Texel fit on self-play measured worse).
