# diff: find unchanged lines in O(n log n) time
jj-vcs/jj · https://github.com/jj-vcs/jj/pull/11000 · performance · open · opened 2026-12-22

## What we did
Diffing a large file took quadratic time when a big block of lines was moved or the file was reversed. The longest common run of lines is now found with a binary search over the latest line ending a run of each length, picking the same run as before on ties.

## How we caught it
Open issue in the tracker.

## Why this fix
It removes the quadratic step without changing any diff output, and still tries the common case of small edits first.

## Results
With 64,000 lines: halves swapped 0.905 s to 0.034 s, reversed 1.220 s to 0.030 s, shuffled 3.692 s to 0.033 s. Moving one line went from 33 ms to 35 ms. Output matched the old code across over 21 million cases.

## Outcome
Open, awaiting review.
