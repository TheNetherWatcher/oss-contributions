# Lower vector isnan and isinf component-wise in CUDA and HIP
CrossGL/crosstl · https://github.com/CrossGL/crosstl/pull/4588 · bug · open · opened 2026-11-14

## What we did
CUDA and HIP output called isnan/isinf directly on vector types, which nvcc and hipcc reject (only scalar overloads exist). Shared CUDA/HIP codegen now emits a small per-component helper returning the uchar2/3/4 the backends use for bool vectors, covering float, double and half; scalar calls unchanged. any/all, swizzles and mix on the result now type-check.

## How we caught it
Picked from the tracker (help wanted, opened the same day) during a vetted-issue sourcing pass; #4538 thread said this lowering had to land first.

## Why this fix
Component-wise lowering is the only portable option given scalar-only overloads, and giving the result a known bool-vector type fixes the downstream any/all/mix cases for free. Left scalar mix(..., any(...)) alone since open PR #4583 handles it; merged both locally with no conflicts.

## Results
Fixes vector isnan/isinf for CUDA and HIP; new tests fail on main and pass; nvcc/hipcc compile tests included but skipped locally (no compilers).

## Outcome
Open, awaiting review.
