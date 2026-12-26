# Do not validate the whole transliterator buffer in as_str() in debug builds

- **Repo:** unicode-org/icu4x (1898★)
- **PR:** https://github.com/unicode-org/icu4x/pull/9077
- **Type:** perf
- **Status:** open
- **Opened:** 2026-12-26
- **Closed/merged:** -
- **Issue:** #8923
- **Diff:** +2 -1 in 1 files
- **Languages:** Rust

## What

Debug builds of the text conversion tool re-checked the whole text for every rule tried, so long texts took quadratic time.

## How

Removed the repeated check; the text is still checked on the way in and out.

## Impact

5,000 characters: 378 ms to 35 ms in the best case, 119 ms to 25 ms in the smallest. Debug builds only. Same output.
