[![make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201/badge.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201/badge-live.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201/badge-entries.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

A hand-written checkers engine in at most 4,096 bytes of Python, entered in
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
(The strongest checkers engine in 4 KB of Python, 1 December 2026).

`main.py` is the whole engine: alpha-beta search with iterative deepening
to a fixed node budget (never a clock), a transposition table, killer
moves, a history table, capture quiescence, and material plus piece-square
evaluation updated incrementally. It plays 8x8 English draughts through
the env at `MAKEFUN_ENV_URL` and is fully deterministic, so a replay plays
the same moves.

## Run it

```sh
makefun grade-local --kit . --bot <this repository> --driver docker
```

The readable source is `engine.py` (kept out of this repository, over the
4,096-byte file cap); `main.py` is its `makefun compress` packing.
