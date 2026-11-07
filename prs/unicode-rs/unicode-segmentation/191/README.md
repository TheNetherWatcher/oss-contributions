# Add an ASCII fast path to Graphemes::next
unicode-rs/unicode-segmentation · https://github.com/unicode-rs/unicode-segmentation/pull/191 · performance · open · opened 2026-11-06

## What we did
`Graphemes::next` now has a fast path: when two ASCII bytes appear in a row, a boundary always falls between them unless they are CR LF (GB3 is the only rule joining ASCII pairs). The iterator returns the one-byte grapheme and sets the cursor to the same state `next_boundary` would leave. `next_back` is unchanged.

## How we caught it
Self-sourced performance work, no linked issue. ASCII-heavy text (English, source, logs) spends most of its time in the full boundary path to confirm breaks that two bytes already prove.

## Why this fix
The guard checks `< 0x80` first, so non-ASCII graphemes pay one compare. Benchmarks (Apple M4 Pro, `cargo bench --bench chars`, interleaved, medians): English 5.5x faster, source code 5.8x, CJK and other scripts within noise. We left out a reverse fast path: it was 3x faster on ASCII but cost 3-4% on pure CJK reverse iteration in every guard shape we tried, so it could be a follow-up.
Verification: differential fuzz against unmodified master (500k strings, forward, reverse and interleaved, both modes, about 36M steps, 0 mismatches), plus a new test comparing `Graphemes` to `GraphemeCursor`, which never takes the shortcut.

## Outcome
Open. Maintainer Manishearth left a review comment (nit) asking that the "only CR LF joins ASCII pairs" property be verified in a test, noting control characters might change it later. Our test already compares against `GraphemeCursor`; the notes do not record whether we added anything further. No merge yet.
