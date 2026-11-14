# Avoid quadratic distance matrix in pitch class transition matrix

- **Repo:** craffel/pretty-midi (1049★)
- **PR:** https://github.com/craffel/pretty-midi/pull/271
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-11-08
- **Issue:** -
- **Diff:** +68 -6 in 2 files
- **Languages:** Python

## What

get_pitch_class_transition_matrix used np.subtract.outer(ends, starts), an N x N array: O(N^2) time and memory (10k notes -> 1.6 GB).

## How

Sort note starts once and use searchsorted to find only candidates near each note's end, then apply the exact original tolerance test, so results are bit-identical. Test compares against a verbatim copy of the old implementation, as craffel asked on #269.

## Impact

example.mid 25.2 -> 2.9 ms (8.7x), 4k notes 35x, 10k notes 569 -> 6.3 ms (91x); peak memory 1.6 GB -> 1.5 MB.
