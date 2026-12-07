# tiny-checkers-makefun

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dylxjtu/tiny-checkers-makefun/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dylxjtu/tiny-checkers-makefun/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine for the make.fun `tiny-checkers-01` bounty
(8x8 English checkers, OpenSpiel dialect, ACF three-move ballots).

## Design

- Bitboard move generation (32 dark squares, precomputed tables).
- Iterative-deepening PVS: TT, killers, history, LMR, futility,
  capture quiescence, cached eval, partial root results at the node limit.
- Deterministic node budgets; self-correcting pacing spreads an
  11.5M-node allowance over the trial, extra in king endgames.
- Evaluation: material (man 100, king 150) + PSTs, safe mobility,
  runaway/blocked/supported men, back-rank guard, king edge-driving,
  man-hunting, tempo; 40-ply pressure and repetition contempt
  push wins over draws.
- 36-entry ACF opening book (deep self-play disagreements).

## Run

The platform runs `python3 main.py` with `MAKEFUN_ENV_URL` set.
