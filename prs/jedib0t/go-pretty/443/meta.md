# progress: promote unit on rounding and handle negative values in FormatNumber

- **Repo:** jedib0t/go-pretty (3554★)
- **PR:** https://github.com/jedib0t/go-pretty/pull/443
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-30
- **Closed/merged:** 2026-11-12
- **Issue:** jedib0t/go-pretty#441
- **Diff:** +21 -2 in 2 files
- **Languages:** Go

## What

formatNumber showed negatives unformatted (-1500000) and printed 1000.00K instead of promoting to 1.00M.

## How

Picks unit from absolute value and promotes to next unit when rounding would hit 1000.00; top unit unchanged; tests incl. math.MinInt64.
