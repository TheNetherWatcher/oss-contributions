# perf(pseudos): index sibling positions for :nth-*

- **Repo:** fb55/css-select (635★)
- **PR:** https://github.com/fb55/css-select/pull/1954
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-27
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +105 -20 in 2 files
- **Languages:** TypeScript

## What

:nth-child, :nth-last-child, :nth-of-type and :nth-last-of-type rescanned all earlier siblings for every element, so selecting across a list of n siblings was O(n^2) (cheerio `li:nth-child(2n)` on 16k items ~0.75 s).

## How

Records each sibling's position during the first scan and resumes from where the last scan stopped, so a list is walked once per compiled query. Gated on cacheResults like cacheParentResults; the old loop stays as the uncached path and the fallback for adapters returning fresh node objects. Scan stops at the checked element, so a one-off is() on an early child does no extra work.

## Impact

1k siblings 2.7-3.4 ms -> 0.12-0.13 ms (20-29x); 16k siblings 236-936 ms -> 1.9-3.1 ms (125-450x); ~10 siblings unchanged. Identical results vs old version on 400 random docs x 148 selectors (all four pseudos, of S, inside :has/:not/:is/~, compiled query reused across documents). New test compares cached path with cacheResults: false in out-of-order visits. 225 tests + lint pass.
