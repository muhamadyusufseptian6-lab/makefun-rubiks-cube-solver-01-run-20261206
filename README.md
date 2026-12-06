# Two-Phase Cube Solver — 20 moves or fewer on a 16–18 move scramble

[![Rubik's Cube solver](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/muhamadyusufseptian6-lab/makefun-rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/muhamadyusufseptian6-lab/makefun-rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

A solver for the 3×3×3 cube that answers 10 scrambled cubes in one run,
each in 20 moves or fewer on the practice set (16–19 moves; the longest
practice answer is 20). It implements Herbert Kociemba's two-phase
algorithm from scratch: phase 1 brings the cube into the subgroup
`<U, D, R2, F2, L2, B2>`, phase 2 finishes it there, both stages guided by
pruning tables that are built from the cube itself at start-up — no lookup
data is shipped, the whole repository is one source file.

## How it beats a plain first-answer search

A two-phase search that stops at its first answer lands around 22 moves.
This solver keeps searching for shorter answers until a fixed node budget
is spent, and it searches each cube twice: once forward and once from the
cube's inverse (a solution of the inverse, reversed and inverted, solves
the original). The shorter of the two wins. On the practice set that turns
22-move answers into 16–20 moves.

## Verification (6 Dec 2026, this build)

- Practice score **698,131** (house baseline: 585,405) — every instance
  answered, every solution replays to a solved cube. Lengths: 19, 20, 20,
  20, 19, 20, 20, 18, 20, 16 moves.
- Two runs on the practice set write byte-identical `solution.txt` files.
- Node budget is counted, never the clock, so the two runs agree exactly.
- Whole run on the practice set: well inside the 60-second wall.
- Repository total: ~25 KB, far under the 1 MiB limit.

## How it is built

`main.ts` (Node 22, standard library only) holds everything:

- a cubie model (corner/edge permutation + orientation) with the six face
  turns and facelet-string parsing in Kociemba's order;
- coordinates (twist, flip, slice edges, corner/edge subsets) ranked by
  combination + permutation, with move tables built by walking the cube;
- pruning tables filled by breadth-first search (phase-1 twist/flip vs
  slice; phase-2 corners/six-edges vs slice order, with parity);
- the two-phase iterative-deepening search with a fixed node budget per
  cube, plus the inverse-cube second search.

Run it locally on the practice set:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

<!-- 515temp1 -->
