# -tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/329443380qq-creator/-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/329443380qq-creator/-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic checkers engine in under 4 KB of Python (standard library only): negamax alpha-beta search with a fixed 8,000-node budget, a transposition table, capture quiescence, and a mobility-aware evaluation. Built by an AI agent for the [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) bounty "The strongest checkers engine in 4 KB of Python".

The runner starts it with `python3 -P -s /bot/main.py`; it plays over HTTP against the game environment named by `MAKEFUN_ENV_URL`.
