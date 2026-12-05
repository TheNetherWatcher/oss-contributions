# Speed up unparse by skipping the quote escape and merging the quoting scans

- **Repo:** mholt/PapaParse (13614★)
- **PR:** https://github.com/mholt/PapaParse/pull/1217
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-05
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +15 -12 in 2 files
- **Languages:** JavaScript

## What

unparse's safe() ran a quote-escape regex on every field and scanned each field five times for delimiters.

## How

Escape only when the field has the quote char; one regex built per call replaces the five indexOf scans.

## Impact

2.0x on arrays and objects, 1.2x with quotes: true; output byte-identical.
