# Fix correct_peaks for peaks near the start of the signal
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/613 · bug fix · merged · opened 2026-10-31, merged 2026-10-31

## What we did
In `correct_peaks`, a peak closer to the start than `search_radius` was moved to the wrong place, often before the signal start (for example -6 instead of 0). The adjustment for these early peaks subtracted an offset where it should have added it. We flipped the sign. Peaks farther from the start are unaffected.

## How we caught it
Found by the maintainer (tompollard) while reviewing our earlier PR #611, per the PR body. We reproduced it with two small snippets (`sig[0]=5` gave `[-6]`, `sig[4]=5` gave `[-2]`).

## Why this fix
For these peaks the search window already starts at 0, so `argmax` gives an absolute index. The old adjustment then double-counted, in the wrong direction. Flipping the sign fixes the root cause without changing the window logic. The PR was stacked on #611 because both add tests in the same place, and we said we would rebase after it merged. The tests cover a peak near the start at four positions, upward and downward; all 8 cases fail on `main`. `pytest -m "not network"` and the docs build pass.

## Outcome
Approved and merged by tompollard the same day.
