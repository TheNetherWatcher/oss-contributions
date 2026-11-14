# Add an ASCII fast path to Graphemes::next

- **Repo:** unicode-rs/unicode-segmentation (684★)
- **PR:** https://github.com/unicode-rs/unicode-segmentation/pull/191
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-06
- **Closed/merged:** 2026-11-07
- **Issue:** -
- **Diff:** +86 -0 in 2 files
- **Languages:** Rust

## What

Graphemes::next ran the full boundary algorithm for every ASCII byte even though a break is certain between ASCII bytes unless CR LF.

## How

Fast path in Graphemes::next returns a one-byte grapheme when two ASCII bytes are adjacent (not CRLF) and leaves cursor state as next_boundary would; guard is one compare; next_back unchanged.

## Impact

english 285.7->51.9 µs (5.5x), source_code 289.2->49.5 µs (5.84x); non-ASCII scripts within noise
