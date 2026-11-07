# Match each test annotation at most once in compare_annotations
wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/606 · bug fix · merged · 2026-10-31

## What we did
We fixed `compare_annotations` so one test annotation can no longer be matched to two reference annotations. Before, `compare_annotations(np.array([0,2,4,5]), np.array([1,5]), window_width=6)` matched test annotation 0 twice. That gave `fp=-1` and positive predictivity 1.5. The fix tracks the last matched test annotation and uses the fall-back to the previous one only if it comes after that.

## How we caught it
Self-sourced, no linked issue. The PR gives a concrete repro and explains the cause. When a reference loses a contested test annotation, the fallback only checked that the previous reference hadn't taken it. If that reference was unmatched, an earlier match could be reused.

## Why this fix
It fixes the root cause in the matching logic rather than patching the statistics afterwards. The new check replaces the old one and covers it. Matches are made in increasing order, so a single "last matched" marker is enough.

Evidence that nothing else changed:
- On 200,000 random small cases, results are identical to `main` wherever `main` didn't double-match. About 6% of cases double-matched on `main`, and none do with the fix.
- On record 100 (gqrs and xqrs, two window sizes), matches are identical.

We added two tests, the example above and a randomized check of uniqueness, ordering, window and non-negative `fp`. Both fail on `main`. The changelog entry was later moved next to related entries to avoid conflicts between open PRs.

## Outcome
Merged. tompollard reproduced it independently: with wider windows, `main` double-matched in about 18% of 50,000 random cases, and the PR had none. Cases where `main` was already correct gave identical matches, and record 100 with `xqrs_detect` was unchanged. He and we also agreed that a changelog file per change (towncrier-style) would reduce future conflicts, and we offered a follow-up PR for it.
