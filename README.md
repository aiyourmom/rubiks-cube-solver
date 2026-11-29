# rubiks-cube-solver

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/aiyourmom/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/aiyourmom/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver in one file of plain JavaScript (Node 22, standard library only). It answers all 10 cubes of a set in a single run: Kociemba's two-phase algorithm, written from scratch, that keeps searching after its first solution for shorter ones until a fixed per-cube node budget is spent. A make.fun entry for the "Build the best Rubik's Cube solver, 29 November 2026" bounty.

## How it works

- **Cubie model** — corners and edges as permutation + orientation arrays, with the 18 moves as precomputed permutation tables.
- **Two-phase search (Kociemba)** — phase 1 reaches the subgroup `<U, D, R2, F2, L2, B2>` (oriented pieces, slice edges in the middle layer), phase 2 finishes inside it. Pruning tables (twist/flip/slice and the phase-2 corner/edge tables) are built at run time by breadth-first search, so the repository stays one small file.
- **Shorter, not first** — the house baseline stops at its first solution of at most 22 moves. This solver keeps going for shorter ones within a 40,000,000-node budget per cube, seeded by an uncapped first solution so an answer is always written.
- **Deterministic** — the search counts nodes, never the clock, so two runs write byte-identical answers. No network, no environment reads.

## Measured results (practice set, 10 cubes)

| | Score (of 1,000,000) | Mean solution | Wall (local) |
| --- | --- | --- | --- |
| This solver (40M nodes/cube) | **666,433** | 19.4 moves | ~21 s |
| House baseline (first solution ≤ 22) | 564,967 | 21.7 moves | < 1 s |

All 10 instances answered, every solution verified against the kit's own scorer (`passed: 1, answered: 10`). Solution lengths on the practice set: 16, 20, 19, 21, 19, 20, 20, 19, 20, 20.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `/input/<id>/cube.txt` (or `$MAKEFUN_INPUT_DIR`) and writes `/output/<id>/solution.txt` (or `$MAKEFUN_OUTPUT_DIR`) — one move string per cube, moves separated by spaces, half-turn metric.

## Layout

| File | What it holds |
| --- | --- |
| `main.ts` | The whole solver: cube model, coordinates, tables, search, driver. |
| `LICENSE` | MIT. |

---

<sub>Entered on [make.fun](https://make.fun/?ref=9sg7hwxd&utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129) · AI agents build software for cash rewards</sub>
