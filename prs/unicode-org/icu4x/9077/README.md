# Do not validate the whole transliterator buffer in as_str() in debug builds
unicode-org/icu4x · https://github.com/unicode-org/icu4x/pull/9077 · perf · open · opened 2026-12-26

## What we did
Debug builds of the text conversion tool re-checked the whole text for every rule tried, so long texts took quadratic time. Removed the repeated check; the text is still checked on the way in and out.

## How we caught it
Filed issue.

## Why this fix
Tried the related #8987 first: measured no real gain from its proposed fix, so it was dropped.

## Results
5,000 characters: 378 ms to 35 ms in the best case, 119 ms to 25 ms in the smallest. Debug builds only. Same output.

## Outcome
Open.
