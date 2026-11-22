# Make `transpose` linear instead of quadratic

- **Repo:** nushell/nushell (41018★)
- **PR:** https://github.com/nushell/nushell/pull/19534
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-14
- **Closed/merged:** 2026-11-17
- **Issue:** #6979
- **Diff:** +89 -26 in 2 files
- **Languages:** Rust

## What

transpose looked up each key by scanning the row's record for every (column, row) pair and searched the output record per header, so wide records and long tables were quadratic (40k-key record ~1 s).

## How

Cells are collected into a column-major grid in one pass (hash map from column name to index, values moved not cloned), and each header's output slot is computed once so repeated headers with -r/-l/-a merge by index. Output is unchanged, checked against the old binary on edge cases and large mixed inputs.

## Impact

40k-key record 1047 ms -> 7.0 ms; 10000x10 table 690 ms -> 6.1 ms (6-150x).
