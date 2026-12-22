# diff: find unchanged lines in O(n log n) time

- **Repo:** jj-vcs/jj (32985★)
- **PR:** https://github.com/jj-vcs/jj/pull/11000
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-22
- **Closed/merged:** -
- **Issue:** jj-vcs/jj#10785
- **Diff:** +45 -21 in 3 files
- **Languages:** Rust

## What

Diffing a large file took quadratic time when a big block of lines was moved or the file was reversed.

## How

The longest common run of lines is now found with a binary search over the latest line ending a run of each length, picking the same run as before on ties.

## Impact

With 64,000 lines: halves swapped 0.905 s to 0.034 s, reversed 1.220 s to 0.030 s, shuffled 3.692 s to 0.033 s. Moving one line went from 33 ms to 35 ms. Output matched the old code across over 21 million cases.
