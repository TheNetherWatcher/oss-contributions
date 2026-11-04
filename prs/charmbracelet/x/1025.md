# perf(ansi): count printable ASCII directly in StringWidth

- **Repo:** charmbracelet/x (325★)
- **PR:** https://github.com/charmbracelet/x/pull/1025
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-04
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +125 -0 in 2 files
- **Languages:** Go

## What

ansi.StringWidth ran the grapheme segmenter on every printable ASCII byte.

## How

Counts printable ASCII directly as width 1 when followed by ASCII or end of string in width.go; non-ASCII next bytes use the existing path; fuzz test added.

## Impact

StringWidth -88%, 900-byte ASCII grapheme -88%, SGR-heavy -59%; WcWidth SGR-heavy +10% regression
