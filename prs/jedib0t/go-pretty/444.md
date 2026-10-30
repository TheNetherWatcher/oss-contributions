# text: format pre-epoch timestamps in time transformers

- **Repo:** jedib0t/go-pretty (3554★)
- **PR:** https://github.com/jedib0t/go-pretty/pull/444
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-30
- **Closed/merged:** -
- **Issue:** jedib0t/go-pretty#442
- **Diff:** +31 -4 in 2 files
- **Languages:** Go

## What

Time transformers blanked all pre-1970 timestamps.

## How

formatTime only blanks zero time/epoch; formatTimeUnix detects unit by magnitude so negative values work; tests added.
