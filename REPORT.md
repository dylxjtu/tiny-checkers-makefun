# tiny-checkers v2 report

Packed `main.py`: 4,044 bytes (kit `compress`, lzma) from `v2_source.py`
(8,766 bytes, sha256 1f3146ad…); entry sha256 b851b975…, reproducible.

## Changes vs v1

- Repetition handling with material-aware contempt (ahead: avoid repeats;
  behind: seek them), game-history + search-path tracking.
- Eval: blocked men, runaway-man bonus, king endgame edge-driving and
  man-hunting, behind-side king bonus, 40-ply clock pressure from ply 17.
- Search: history heuristic + late-move reductions (aspiration tested,
  removed: no gain). King value 150 kept (220 tested: -6 Elo).
- 61-entry opening book over the 156 ACF ballots (300k-node self-play;
  only moves where deep search disagrees with normal budget).
- Self-correcting node pacing: 13.5M-node trial allowance spread over
  remaining moves (fixed caps starved late games at 1,200 nodes).

## Validation (local, deterministic)

- Head-to-head vs v1, equal 15k budgets: 120 games 26W 80D 14L
  (+35 ±32 Elo); final build 60 games 18W 38D 4L (+83 ±46).
- Handicap (down one man, 40 games each): v2 25.0% vs v1; v1 12.5% vs v2.
- Practice trials paired vs v1 (trials 0-6): v2 mean 1088, v1 mean 1053
  (paired diff +35; v2/v1 per trial: 1098/1117, 1013/940, 1148/1136,
  1150/1102, 1099/991, 1066/992, 1041/1091). Final pacing: t0 1061,
  t6 1124, t2 1047.
- Per-level (7 trials): L4 3W21D17L, L5 6W32D28L, L6 3W24D12L,
  L7 0W6D6L, L8 0W4D3L, L9 0W0D1L.
- Clock: trial walls 218-309 s incl. house compute (limit 360 s);
  worst move 4.8 s at max budget (limit 10 s); no time forfeits.
- Rules unit tests + determinism: all pass.
