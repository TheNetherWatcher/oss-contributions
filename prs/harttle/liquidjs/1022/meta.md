# perf(date): reuse Intl.DateTimeFormat for month and weekday names

- **Repo:** harttle/liquidjs (1890★)
- **PR:** https://github.com/harttle/liquidjs/pull/1022
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-28
- **Closed/merged:** 2026-11-28
- **Issue:** -
- **Diff:** +21 -1 in 2 files
- **Languages:** TypeScript

## What

The date filter built a new Intl.DateTimeFormat on every %A, %a, %B and %b, so listing dates with day or month names spent nearly all its time constructing formatters.

## How

LiquidDate.format() now keeps one formatter per locale and options in a capped Map, the same pattern #1003 uses for timezone formatters.

## Impact

20k dates: 41-46 us -> 2.4-2.6 us per date (~17x) in en-US and ja-JP; rendered output hash identical; 1821 tests pass; new spec fails on master.
