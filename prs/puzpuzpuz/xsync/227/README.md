# Keep zero value RBMutex readers off the fast path
puzpuzpuz/xsync · https://github.com/puzpuzpuz/xsync/pull/227 · performance · merged · opened 2026-12-05

## What we did
Kept zero value RBMutex readers on the slow path by enabling reader bias only when reader slots exist, returned dropped tokens to the pool, and added an allocation test, a zero value concurrency test and a benchmark.

## How we caught it
The maintainer filed #225 with the analysis and a proposed diff; we offered a PR with tests and he said yes.

## Why this fix
It is the maintainer's own proposed change, the smallest one that removes the allocation, with no cost on the NewRBMutex fast path. Lazy slot allocation would need extra synchronization on reads.

## Results
benchstat, -count=6, Go 1.27, Apple M4 Pro: zero value -cpu 1 -78% time and 0 allocs; 14 parallel readers same time (RWMutex contention dominates) but 0 allocs; other RBMutex benchmarks within noise. New alloc test fails on main.

## Outcome
Merged on 2026-12-06.
