# perf: return plain strings directly in stringify

- **Repo:** json5/json5 (7179★)
- **PR:** https://github.com/json5/json5/pull/420
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-07
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +18 -0 in 3 files
- **Languages:** JavaScript,Markdown

## What

json5.stringify's quoteString walked every string character by character even when nothing needed escaping.

## How

A single regex test first; if the string has no characters needing escapes, it returns the quoted string directly (same quote-choice logic). CHANGELOG entry added, coverage stays 100%.

## Impact

Repo benchmark: stringify small 1.93x, large 1.49x; text-heavy catalog 4.1x. 1.8M fuzz cases identical.
