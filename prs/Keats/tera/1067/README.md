# perf: avoid materializing contiguous string slices
Keats/tera · https://github.com/Keats/tera/pull/1067 · performance · closed-unmerged · opened 2026-11-22

## What we did
Value::slice on strings collected every char/grapheme into a Vec, then a second Vec and String, so body[:160] processed the whole body. For step == 1, find boundaries with char_indices/grapheme_indices and copy the substring; non-negative bounds scan only the prefix; negative bounds keep exact count + clamping; safe flag preserved.

## How we caught it
Found by a Codex scout reading Rust template engines; verified bound arithmetic and ran tests with and without unicode feature (133/136 pass).

## Why this fix
Slicing a prefix only needs boundary offsets; iterators give them without allocating per character.

## Results
Tera::render of 20 article previews: 3.2x (512-char bodies), 5.5x (2k), 14.7x (8k); output identical.

## Outcome
Closed without merging on 2026-12-22.
