# Add ASCII lookup table for word and sentence categories
unicode-rs/unicode-segmentation · https://github.com/unicode-rs/unicode-segmentation/pull/192 · performance · open · opened 2026-11-07

## What we did
word_category and sentence_category did a bucket lookup plus binary search for every char, including ASCII. scripts/unicode.py now emits a 128-entry ASCII lookup table for word and sentence categories, checked first; src/tables.rs regenerated (CI diff check still passes). Separate from #191 (graphemes).

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
The fix has to live in the generator because CI regenerates and diffs tables.rs; a direct table for the 128 ASCII codepoints is the cheapest possible lookup and is derived from the same range data, so it can't drift.

## Results
word_bounds bench: english 2.39x, source_code 2.35x, korean 1.2x, russian 1.15x, CJK unchanged; sentence bounds ~2.3x on english/source_code.

## Outcome
Open, awaiting review.
