# Lower vector isnan and isinf component-wise in CUDA and HIP

- **Repo:** CrossGL/crosstl (2.2k★)
- **PR:** https://github.com/CrossGL/crosstl/pull/4588
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-14
- **Closed/merged:** 2026-11-21
- **Issue:** #4586
- **Diff:** +239 -0 in 3 files
- **Languages:** Python

## What

CUDA and HIP output called isnan/isinf directly on vector types, which nvcc and hipcc reject (only scalar overloads exist).

## How

Shared CUDA/HIP codegen now emits a small per-component helper returning the uchar2/3/4 the backends use for bool vectors, covering float, double and half; scalar calls unchanged. any/all, swizzles and mix on the result now type-check.

## Impact

Fixes vector isnan/isinf for CUDA and HIP; new tests fail on main and pass; nvcc/hipcc compile tests included but skipped locally (no compilers).
