# tiny-checkers-makefun

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![make.fun](https://img.shields.io/badge/make.fun-tiny--checkers--01-orange.svg)](https://make.fun/)

A 4 KB Python checkers engine for the make.fun `tiny-checkers-01` bounty
(8x8 English checkers, OpenSpiel dialect, ACF three-move ballots).

## Design

- Bitboard move generation (32 dark squares, precomputed tables).
- Iterative-deepening PVS: transposition table, killers, history
  heuristic, late-move reductions, capture quiescence.
- Deterministic node budgets only; self-correcting pacing spreads a
  13.5M-node allowance over the trial's remaining moves.
- Evaluation: material (man 100, king 150) + PSTs, mobility with danger
  squares, runaway/blocked men, king endgame edge-driving and hunting,
  40-ply clock pressure, repetition contempt by material balance.
- 61-entry opening book over the 156 ACF ballots (300k-node self-play).

`main.py` is the packed entry (kit `compress`, lzma) produced from the
readable source; see `REPORT.md` for validation numbers.

## License

MIT. See [LICENSE](LICENSE).
