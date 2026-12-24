# scanner: keep \r\n together when it spans two reads

- **Repo:** asticode/go-astisub (734★)
- **PR:** https://github.com/asticode/go-astisub/pull/173
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +17 -0 in 2 files
- **Languages:** Go

## What

Subtitle files with \r\n line endings could lose or gain a line when a \r\n fell across two 4 KB reads, with no error.

## How

The scanner asks for more data when \r is the last byte it has, unless the input has ended.

## Impact

New one-byte-at-a-time test fails before and passes after. Full suite passes.
