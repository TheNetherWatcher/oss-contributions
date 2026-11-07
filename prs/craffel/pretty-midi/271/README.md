# Avoid quadratic distance matrix in pitch class transition matrix
craffel/pretty-midi · https://github.com/craffel/pretty-midi/pull/271 · performance · open · opened 2026-11-07

## What we did
get_pitch_class_transition_matrix used np.subtract.outer(ends, starts), an N x N array: O(N^2) time and memory (10k notes -> 1.6 GB). Sort note starts once and use searchsorted to find only candidates near each note's end, then apply the exact original tolerance test, so results are bit-identical. Test compares against a verbatim copy of the old implementation, as craffel asked on #269.

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
Only notes starting within the tolerance of a note's end can match, so a sorted search gives the same pairs without materialising the full matrix. Reusing the original comparison keeps floating-point behaviour identical.

## Results
example.mid 25.2 -> 2.9 ms (8.7x), 4k notes 35x, 10k notes 569 -> 6.3 ms (91x); peak memory 1.6 GB -> 1.5 MB.

## Outcome
Open, awaiting review.
