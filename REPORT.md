# 2026-12-07: ship v4

Three changes vs v3: eval tapers multiplicatively to 0 at the 40-ply draw (no sign flips); static eval cached (lru_cache) and pure-king endings get full eval incl. edge-driving; root search keeps the best move of the interrupted depth and spends the full node budget.

40-game screens at 8k vs v3 (W/D/L): baseline 6/28/6, A 9/26/5, B 10/28/2, C 6/30/4; B frozen. Two held-out 120-game sets vs v3: 16/94/10 (+17.4 Elo, paired 95% CI [-12.1,+47.1], seed 473911) and 20/94/6 (+41±32, seed 20261207); pooled 36/188/16, about +29 Elo.

Practice Elo 0-6: 1225, 1144, 1202, 1118, 1164, 1189, 1157; mean 1171.3 vs v3's 1170 (different house keys). W/D/L by level: depth-6 3/8/1, depth-8 7/40/23, nodes-32k 8/18/18, nodes-125k 1/23/13, nodes-32k+1 0/0/1, nodes-125k+1 0/0/3 — first wins at nodes-32k/125k, where v3 had none. Worst trial 327.4s/360s, worst move 1.86s/10s, no time losses; 7/7 replays matched byte-for-byte.

Packed main.py 4,066 B via kit compress; movegen and successors agree with v3 on 2,000 positions; 38 fresh-process move/score comparisons and rules tests pass.

Platform: v3 Elo 1186; v4's +29 is local practice caliber.
