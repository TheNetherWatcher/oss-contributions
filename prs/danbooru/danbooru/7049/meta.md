# Fix #6972: `commentary:false` searches time out

- **Repo:** danbooru/danbooru (2953★)
- **PR:** https://github.com/danbooru/danbooru/pull/7049
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-05
- **Closed/merged:** 2026-12-06
- **Issue:** https://github.com/danbooru/danbooru/issues/6972
- **Diff:** +1 -1 in 1 file
- **Languages:** Ruby

## What

commentary:false used NOT IN (subquery) OR IN, which Postgres can't plan as an anti-join, so it timed out.

## How

Use NOT EXISTS on undeleted commentaries, the same query -has:commentary uses.

## Impact

2M posts: count from >10 min to 70 ms; paged query 283 ms -> 0.4 ms; identical results.
