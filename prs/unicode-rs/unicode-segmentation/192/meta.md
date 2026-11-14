# Add ASCII lookup table for word and sentence categories

- **Repo:** unicode-rs/unicode-segmentation (684★)
- **PR:** https://github.com/unicode-rs/unicode-segmentation/pull/192
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-11-10
- **Issue:** -
- **Diff:** +70 -5 in 2 files
- **Languages:** Python,Rust

## What

word_category and sentence_category did a bucket lookup plus binary search for every char, including ASCII.

## How

scripts/unicode.py now emits a 128-entry ASCII lookup table for word and sentence categories, checked first; src/tables.rs regenerated (CI diff check still passes). Separate from #191 (graphemes).

## Impact

word_bounds bench: english 2.39x, source_code 2.35x, korean 1.2x, russian 1.15x, CJK unchanged; sentence bounds ~2.3x on english/source_code.
