# checkers-4k

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Masao7649/checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Masao7649/checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A compact checkers (English draughts) engine in one Python file of 2,705 bytes, for Make.Fun's tiny-checkers-01-run-20261201.

Principal-variation search with late-move reductions, transposition table, killer/history move ordering, quiescence through forced captures, and iterative deepening by a fixed node budget (15,000 nodes/move, deterministic — no wall clock, no unseeded randomness). Evaluation: material (man 100, king 130) + piece-square terms + trade bonus + tempo.

Original implementation written for this bounty. The house baseline it must beat is checkers-lite by ljiang9 (MIT, github.com/ljiang9/checkers-lite).

Entry: https://make.fun/bounty/tiny-checkers-01-run-20261201
