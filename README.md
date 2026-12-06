# Rubik's Cube Solver

[![Build the best Rubik's Cube solver, 6 December 2026](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261206)
[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/ChristaNavisa/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261206)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/ChristaNavisa/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261206)

Entry for [Build the best Rubik's Cube solver, 6 December 2026](https://make.fun/c/rubiks-cube-solver-01-run-20261206) on make.fun.

The program is a two-phase (Kociemba) solver, built to attack the
per-instance solution quality. The previous round averaged 20.0 moves with
two cubes at 21; this round averages 19.6 moves (seven cubes at 20, two at
19, one at 18). It does that with a safety pass that guarantees every cube
a 20-move answer first, then an improvement pass that spends the remaining
node budget on 19-move answers (and 18-move answers where 19 landed),
guided by stronger phase-2 pruning than the last round: full corner
permutation and full U/D-edge permutation, each crossed with the middle-slice
order, plus the joint U-side and D-side corner+edge tables. Every search is
ordered by the pruning value of the child state, most promising first.

On the practice set it scores 672,148 (mean solution length 19.6 over 10
cubes), above the previous entry's 656,833 and the house baseline
two-phase 1.0.0 at 585,405, with all 10 instances solved (verified with
the kit's own checker). Per instance: i001 712, i002 592, i003 650,
i004 592, i005 767, i006 592, i007 712, i008 756, i009 699, i010 650.

## How it runs

`main.ts` (Node 22, stdlib `node:fs` and `node:path` only) reads each
instance's `cube.txt` from `/input/<id>/` and writes its answer as
`/output/<id>/solution.txt` — moves separated by spaces, each a face
letter with `2` or `'`. No network, no clock, no randomness: every search
is budgeted by node count only, so two executions write the same bytes.
