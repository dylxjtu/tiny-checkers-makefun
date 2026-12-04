# Tiny Checkers v1 — build report

main.py is 4,055 bytes: a ~7.3 KB engine zlib+base85 packed behind a
one-line unpacker. Snapshot total stays under the 8,192-byte cap.

Design: 32-square bitboards with precomputed step/jump tables;
single-pass move generation (forced captures, multi-jump DFS, crown
stops); negamax alpha-beta + PVS + transposition table (mate scores
not stored) + capture quiescence + captures don't consume depth;
node-budgeted iterative deepening (20k–110k by piece count, opponent
rating, game number) with a cumulative node ceiling for the clock.
Eval: incremental material+PST (man 100, king 150), lead
amplification, safe mobility, support/runaway men, king-endgame
terms, 40-ply draw pressure. LMR, null-move, aspiration, history
ordering and Texel-fitted weights were measured worse and removed.

Local results (kit env + scorer): practice Elo 1091–1136 packed
(readable avg 1160 over 7 trials); vs depth-6 12W 19D 8L; vs depth-8
4W 21D 17L; handicap levels mostly lost. Think time 121–222 s per
trial (cap 360 s), worst move 2.4 s (cap 10 s). Rules unit tests pass;
deterministic (node budgets only); packed and readable agree on 236
positions.

Weaknesses: converting small advantages vs depth-8 (many 40-ply
draws), handicap defense, no opening book. v2 targets these.
