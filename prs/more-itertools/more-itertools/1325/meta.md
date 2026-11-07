# perf: skip impossible block counts in set_partitions

- **Repo:** more-itertools/more-itertools (4105★)
- **PR:** https://github.com/more-itertools/more-itertools/pull/1325
- **Type:** performance
- **Status:** open
- **Opened:** 2026-10-12
- **Closed/merged:** -
- **Issue:** more-itertools/more-itertools#1316
- **Diff:** +45 -11 in 3 files
- **Languages:** Python

## What

set_partitions wasted time enumerating partitions whose block counts could never satisfy min/max size limits.

## How

Only iterates k in ceil(n/max_size)..n//min_size, returns nothing for out-of-range explicit k, and replaces duplicated filter branches with a single loop; output order unchanged; exhaustive equivalence test.

## Impact

n=12: max_size=1 first result 1.49 s -> ~1 µs; min_size=6 all results 1.36 s -> 0.9 ms; min_size=3,max_size=4 1.36 s -> 0.24 s; unconstrained unchanged (~2.05 s)
