# perf: avoid materializing contiguous string slices

- **Repo:** Keats/tera (4353★)
- **PR:** https://github.com/Keats/tera/pull/1067
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-11-22
- **Closed/merged:** 2026-12-22
- **Issue:** -
- **Diff:** +88 -0 in 2 files
- **Languages:** Rust

## What

Value::slice on strings collected every char/grapheme into a Vec, then a second Vec and String, so body[:160] processed the whole body.

## How

For step == 1, find boundaries with char_indices/grapheme_indices and copy the substring; non-negative bounds scan only the prefix; negative bounds keep exact count + clamping; safe flag preserved.

## Impact

Tera::render of 20 article previews: 3.2x (512-char bodies), 5.5x (2k), 14.7x (8k); output identical.
