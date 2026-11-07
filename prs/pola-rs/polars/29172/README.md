# perf(rust): Sort Categorical lexically via map -> sort -> unmap
pola-rs/polars · https://github.com/pola-rs/polars/pull/29172 · perf · open (unmerged) · 2026-09-05

## What we did
We rewrote lexical sorting for Categorical columns in `categorical.rs`. We rank only the categories actually present in the column, relabel the codes by rank, run the existing integer sort, then map the ranks back to category ids. `arg_sort` and `arg_sort_multiple` use the same relabeling, so comparisons are integer compares instead of byte-string compares. We also deleted the hand-rolled null, `nulls_last` and `descending` handling in favor of the integer sort's.

## How we caught it
Issue #28774, filed by someone else (tommycarstensen), reported that `Categorical.sort()` is slower than `String.sort()`. We spotted it while looking at the sort internals. The issue thread is where maintainer orlp asked for this design.

## Why this fix
orlp said he wanted neither an argsort nor a by-rank implementation, but a map -> sort -> unmap approach with an ordinary integer sort in the middle. In the thread he also chose building the permutation per sort over the categories present, not over the whole mapping. We followed that. Ranking only present categories matters when a shared `Categories` mapping holds many unused ones. We added tests comparing Categorical sort and arg_sort to String across all `descending` and `nulls_last` combinations with duplicates and nulls. A second test covers a shared mapping where most categories are absent.

## Outcome
Still open. Our benchmark (2M rows, 1,000 categories) went from 39.4 ms to 23.6 ms for `Categorical.sort()`. `String.sort()` was 29.4 ms before and 30.6 ms after. Codecov reported the changed lines covered. After we merged main, three CI failures remained in unrelated streaming and filter tests, and we noted them on the PR. orlp later asked us to follow the first-time-contributor guide in the contributing docs. No review or merge yet.
