# Memoise is_or_contains_block during box construction

- **Repo:** DioxusLabs/blitz (4541★)
- **PR:** https://github.com/DioxusLabs/blitz/pull/1797
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-27
- **Closed/merged:** -
- **Issue:** DioxusLabs/blitz#700
- **Diff:** +47 -1 in 3 files
- **Languages:** Rust

## What

Box construction asked is_or_contains_block about inline children at every level, and each call walked the child's whole inline subtree, so nested inline content containing a block was quadratic in depth.

## How

Memoises the answer per node, stamped with a construction generation on NodeTree (same pattern as geometry_generation), only while resolve_layout_children is running; outside a pass the method is uncached.

## Impact

Depth-400 nesting: span chain with a block 2.1 -> 0.5 ms, display:contents + span chain with a block 8.3 -> 0.8 ms; text-only and depth-50 trees unchanged. WPT css-display + CSS2/normal-flow identical (590/281/224 of 1095); 780 workspace tests, fmt and both clippy configs pass.
