# Make `transpose` linear instead of quadratic
nushell/nushell · https://github.com/nushell/nushell/pull/19534 · performance · open · opened 2026-11-14

## What we did
transpose looked up each key by scanning the row's record for every (column, row) pair and searched the output record per header, so wide records and long tables were quadratic (40k-key record ~1 s). Cells are collected into a column-major grid in one pass (hash map from column name to index, values moved not cloned), and each header's output slot is computed once so repeated headers with -r/-l/-a merge by index. Output is unchanged, checked against the old binary on edge cases and large mixed inputs.

## How we caught it
Picked from the tracker (#6979, long-standing perf report) during a perf-issue vetting round; confirmed with release-build timings.

## Why this fix
The cost was all in repeated linear lookups; indexing once removes them without changing column order, null filling, duplicate-header handling or --as-record output.

## Results
40k-key record 1047 ms -> 7.0 ms; 10000x10 table 690 ms -> 6.1 ms (6-150x).

## Outcome
Open, awaiting review.
