# perf: skip impossible block counts in set_partitions
more-itertools/more-itertools · https://github.com/more-itertools/more-itertools/pull/1325 · performance · open (not merged as of last check) · opened 2026-10-12

## What we did
`set_partitions` with `min_size` or `max_size` used to build every partition for every block count from 1 to n and then filter. It now tries only block counts `k` with `ceil(n / max_size) <= k <= n // min_size`. An explicit `k` outside that range returns nothing right away. Each partition is still checked against the size limits, so output and order are unchanged. The tail of the function was also tidied into one loop.

## How we caught it
Self-sourced. We read `set_partitions` and noticed the wasted work, then filed issue #1316 ourselves with timings and the fix.

## Why this fix
If `k` blocks must each hold between `min_size` and `max_size` items, then `k * min_size <= n <= k * max_size`. Any other `k` can never produce a valid result, so skipping it is safe. Keeping the final filter keeps behavior identical. Measured at n = 12 on Python 3.13: `max_size=1`, first result, 1.49 s -> ~1 µs. `min_size=6`, all results, 1.36 s -> 0.9 ms. `min_size=3, max_size=4`, all results, 1.36 s -> 0.24 s. Unconstrained was unchanged (2.06 s vs 2.04 s). A new exhaustive test compares results against the unconstrained output filtered by block size, for n up to 8 and many `k` and limit combinations, including nonsensical ones. Review feedback from contributor pochmann said the code was more complicated than needed because it tolerated nonsensical limits. He suggested clamping `min_size` and `max_size` to `1..n` up front. We did that, which simplified the bounds. A second reviewer checked the clamped version against a baseline oracle and found it matched.

## Outcome
Still open at last check, with no maintainer verdict recorded. We merged master once to resolve a changelog conflict.
