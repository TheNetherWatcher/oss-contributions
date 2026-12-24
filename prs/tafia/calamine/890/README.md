# ods: skip images and shapes when reading cell text
tafia/calamine · https://github.com/tafia/calamine/pull/890 · bug · open · opened 2026-12-24

## What we did
Text from images and shapes anchored to an ODS cell was added to the cell value. Any LibreOffice image added a line break. draw: and dr3d: elements inside a cell are skipped, like annotations already are.

## How we caught it
Found by reading the source and reproducing it; no existing report found.

## Why this fix
It follows how the reader already treats annotations.

## Results
Checked with a file made by LibreOffice. Full suite, fmt and clippy pass; Rust 1.89 and wasm32 not checked locally.

## Outcome
Open, awaiting review.
