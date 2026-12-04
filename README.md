# Tiny Checkers Engine

A 4 KB Python checkers (English draughts) engine for the make.fun
tiny-checkers bounty. Bitboard move generation, alpha-beta search with
transposition table, PVS, late-move reductions, capture quiescence and
node-budgeted iterative deepening. Evaluation weights tuned by Texel-style
logistic regression on self-play games. Plays via the make.fun HTTP env
(`MAKEFUN_ENV_URL`). Standard library only.
