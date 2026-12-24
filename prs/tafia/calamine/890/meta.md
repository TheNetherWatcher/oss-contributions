# ods: skip images and shapes when reading cell text

- **Repo:** tafia/calamine (2497★)
- **PR:** https://github.com/tafia/calamine/pull/890
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** tafia/calamine#889
- **Diff:** +25 -0 in 3 files
- **Languages:** Rust

## What

Text from images and shapes anchored to an ODS cell was added to the cell value. Any LibreOffice image added a line break.

## How

draw: and dr3d: elements inside a cell are skipped, like annotations already are.

## Impact

Checked with a file made by LibreOffice. Full suite, fmt and clippy pass; Rust 1.89 and wasm32 not checked locally.
