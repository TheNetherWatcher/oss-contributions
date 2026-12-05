# perf(truncatewords): stop scanning once enough words are found

- **Repo:** harttle/liquidjs (1890★)
- **PR:** https://github.com/harttle/liquidjs/pull/1023
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-28
- **Closed/merged:** 2026-11-28
- **Issue:** -
- **Diff:** +7 -3 in 1 file
- **Languages:** TypeScript

## What

truncatewords split the whole input with /\s+/ just to keep the first 15-30 words, so excerpts of long posts cost time proportional to the post length.

## How

Scan words lazily with /\S+/g, stop at the limit (floored, as slice did), and add the ellipsis only if anything follows the last kept word.

## Impact

2k chars 7.0 -> 2.0 us, 20k 57 -> 2.6 us, 200k 597 -> 2.5 us; short input unchanged; 500k-case random equivalence check identical except empty input with a 0-1 or NaN limit.
