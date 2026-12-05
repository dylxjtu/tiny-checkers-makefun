# tiny-checkers v2 report

Packed `main.py`: 4,044 bytes (kit `compress`, lzma) from `v2_source.py`
(8,766 bytes, sha256 1f3146ad…); entry sha256 b851b975…, reproducible.

## Changes vs v1

- Repetition handling, material-aware contempt; history + path tracking.
- Eval: blocked men, runaway bonus, king endgame edge-driving/hunting,
  behind-side king bonus, 40-ply pressure from ply 17.
- Search: history heuristic + LMR (aspiration: no gain, removed).
  King 150 kept (220: -6 Elo).
- 61-entry ACF opening book (300k-node self-play, disagreement moves).
- Self-correcting pacing: 13.5M-node allowance spread over remaining
  moves (fixed caps starved late games at 1,200 nodes).

## Validation (local, deterministic)

- vs v1, equal 15k budgets: 120 games 26W 80D 14L (+35 ±32 Elo);
  final build 60 games 18W 38D 4L (+83 ±46).
- Handicap (down a man): v2 25.0% vs v1; v1 12.5% vs v2.
- Practice paired (trials 0-6): v2 mean 1088, v1 1053 (+35).
- Clock: trials 218-309 s (limit 360); worst move 4.8 s (limit 10).
- Rules tests + determinism: all pass.
