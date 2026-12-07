[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tespenz-dev/checkers-engine-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tespenz-dev/checkers-engine-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers Engine (4 KB)

A checkers (English draughts) engine in a single Python file of at most
4,096 bytes, built for the make.fun bounty "The strongest checkers engine
in 4 KB of Python, 1 December 2026".

Bitboard alpha-beta search with a transposition table, capture
quiescence and a fixed node budget per move (deterministic: no clock,
no randomness). Talks to the trial env at `MAKEFUN_ENV_URL`.

## Run

    MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py

## Files

- `main.py` — the whole engine (Python 3.13, standard library only)
- `LICENSE` — MIT
