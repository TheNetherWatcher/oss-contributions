# Use memchr and memcmp in String.prototype.indexOf and includes

- **Repo:** quickjs-ng/quickjs (4083★)
- **PR:** https://github.com/quickjs-ng/quickjs/pull/1897
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-11-07
- **Issue:** -
- **Diff:** +36 -15 in 2 files
- **Languages:** C,JavaScript

## What

String.prototype.indexOf and includes in quickjs-ng compared position by position with a width check per character, skipping the faster string_indexof helper split/replaceAll already used.

## How

Route forward search through string_indexof; for 8-bit strings use memchr for single-char needles and memcmp for candidate matches. Edge-case tests added (wide needle in 8-bit haystack, surrogates, start past end, needle longer than haystack).

## Impact

9 KB latin1 miss 11.6x; 16-bit haystack 4.4x; short strings 1.6-1.8x. 1.6M-case fuzz identical.
