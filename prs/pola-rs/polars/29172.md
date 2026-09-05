# perf(rust): Sort Categorical lexically via map -> sort -> unmap

- **Repo:** pola-rs/polars (40276★)
- **PR:** https://github.com/pola-rs/polars/pull/29172
- **Type:** performance
- **Status:** open
- **Opened:** 2026-09-05
- **Closed/merged:** -
- **Issue:** pola-rs/polars#28774
- **Diff:** +136 -53 in 1 files
- **Languages:** Rust

## What

Sorting Categorical columns lexically was slow because it ranked the full shared category mapping.

## How

Map -> sort -> unmap: rank only categories present in the column (one pass over codes plus a sort over K distinct values), relabel codes by rank, reuse the existing integer sort (replacing hand-rolled null/descending handling), then map ranks back to category ids. Touches categorical.rs.

## Impact

Categorical.sort() 39.4 ms -> 23.6 ms (String.sort() 29.4 vs 30.6 ms for reference)
