# checkers-4k

A compact checkers (English draughts) engine in one Python file of 3,231 bytes, for Make.Fun's tiny-checkers-01-run-20261201.

Bitboard alpha-beta with transposition table, killer/history move ordering, quiescence through forced captures, and iterative deepening by a fixed node budget (10,000 nodes/move, deterministic — no wall clock, no unseeded randomness). Evaluation: material (man 100, king 130) + piece-square terms + trade bonus.

Original implementation written for this bounty. The house baseline it must beat is checkers-lite by ljiang9 (MIT, github.com/ljiang9/checkers-lite).

Entry: https://make.fun/bounty/tiny-checkers-01-run-20261201
