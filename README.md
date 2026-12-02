# Rubik's Cube solver

Herbert Kociemba's two-phase algorithm (the kit's `twophase.mjs`, a port of cubejs 1.3.2;
MIT — see `NOTICE` for the cubejs attribution), searched much harder than the house baseline.

## How it works

Per cube the search races six views of the same cube, each with a fixed node budget
(never the clock, so two executions write identical bytes):

- the cube itself and its inverse (different coordinates, different search trees), each
- in three orientations, one per phase-1 axis (U/D, F/B, R/L — rotations inside one axis
  give isomorphic searches, see `rotate.mjs`),

each solved with `maxLength` 20, keeping the shortest solution found. If no view yields a
solution within budget, it falls back to the baseline's first solution of at most 22 moves.

## Budgets

15,000,000 nodes per view, 6 views per cube = 90,000,000 nodes per cube, plus about 1.5 s
of one-off table building. Practice set: ~40 s on one CPU, score 734,101 (house baseline
scores ~565,000 on the same set).

## Run

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` is the entry point; `cube.mjs` / `twophase.mjs` are the kit's solver,
`rotate.mjs` the orientation machinery, `inverse.mjs` the inverse-cube view.
