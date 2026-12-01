[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/to-rubot/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/to-rubot/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01 entry

Entry for the make.fun bounty [tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
("The strongest checkers engine in 4 KB of Python, 1 December 2026").

A checkers engine (8x8 English draughts) in a single `main.py` of at most
4,096 bytes (Python 3.13, standard library only). It plays the make.fun
tiny-checkers gauntlet through the env at `MAKEFUN_ENV_URL`
(POST /game, /move, /resign) and is fully deterministic: the search runs
to a fixed node budget that depends only on the position, never on a
clock, and uses no randomness, so replays match move for move.

## Design

- 32-square bitboards (four Python ints: black/white men and kings) with
  procedurally generated step and jump tables; men capture forward only,
  kings jump one square in all four diagonal directions, multi-jumps are
  generated to completion, and crowning ends the move. The move
  generator matches the env referee exactly (perft-verified, and
  cross-checked against the env's legal moves over thousands of
  positions).
- Negamax alpha-beta with iterative deepening, a transposition table,
  capture-only quiescence (captures are compulsory, so a leaf is never
  left with a jump unresolved), and TT/capture/killer/history ordering.
- Evaluation: man 100, king 290, piece-square terms for men (advancement
  and back-rank guard) and kings (centralisation), endgame amplification
  of a material lead, and a term that shrinks any advantage as the
  40-ply no-capture draw approaches — the side ahead must force a
  capture in time, the side behind is content to run the count down.
- The shipped `main.py` packs the engine source as an lzma + base85
  payload with a short unpacker (the packing the rules allow; payload
  and unpacker together are within the 4,096-byte cap).
