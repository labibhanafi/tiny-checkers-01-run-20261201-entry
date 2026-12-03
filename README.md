[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/labibhanafi/tiny-checkers-01-run-20261201-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/labibhanafi/tiny-checkers-01-run-20261201-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01-run-20261201-entry

A checkers engine in at most 4,096 bytes of Python for make.fun's
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201):
English draughts as the contest plays it — men step and capture diagonally
forward only, kings one square in all four diagonals, captures compulsory and
completed, crowning ends the move.

`main.py` is the whole engine (packed with the kit's `makefun compress` from
the authored source, which the submission bundle carries). It plays the house
ladder through the env at `MAKEFUN_ENV_URL`.

How it plays:

- Negamax alpha-beta with principal-variation search, a transposition table,
  killer and history move ordering, and quiescence through the captures the
  rules force, so a leaf is never a position with a capture to make.
- Evaluation: material (man 100, king 160), piece-square terms for
  advancement, centre control and back-rank guards, a king centrality table,
  a trade term that presses a material lead as pieces come off, and shading
  toward the 40-ply no-capture draw when behind late in the count.
- A fixed node budget that steps down as the game lengthens — never a clock —
  so a replayed trial plays the same moves.

MIT licensed.
