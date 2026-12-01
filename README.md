# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/aandborbanda-sketch/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/aandborbanda-sketch/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python: bitboard move generation
(compulsory captures, multi-jumps, crowning ends the move), alpha-beta search
with a transposition table, killer moves and a history table, capture
extension past the horizon, and a material plus piece-square evaluation.
It plays the house ladder through the env at `MAKEFUN_ENV_URL`, searching to
a fixed node budget per move, never to a clock, so every trial replays the
same moves.

## Measured strength

Local practice trials against the house ladder (kit env + scorer, each
trial a fresh house seed): Elo 1080–1215 across the practice instances,
drawing most games against the depth-8 and nodes-32k levels. About 190–215
seconds of the 360-second trial clock per trial, at most ~400 ms a move.

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=ryftc8av&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
