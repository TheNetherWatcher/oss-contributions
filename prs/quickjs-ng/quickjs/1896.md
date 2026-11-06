# Skip normalization of latin1 strings in localeCompare and normalize

- **Repo:** quickjs-ng/quickjs (4083★)
- **PR:** https://github.com/quickjs-ng/quickjs/pull/1896
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-06
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +99 -23 in 2 files
- **Languages:** C, JavaScript

## What

localeCompare and normalize converted every string to UTF-32 and normalized it even for 8-bit strings.

## How

Compares two 8-bit strings directly with js_string_compare, normalizes only the wide side otherwise; normalize returns latin1 as-is for NFC and ASCII as-is for any form, with UTF-32 conversion after form check.

## Impact

Sort 200k latin1 strings 423->136 ms; 1M localeCompare 126->36 ms; normalize() ASCII 321->21 ms; NFD ASCII 609->30 ms
