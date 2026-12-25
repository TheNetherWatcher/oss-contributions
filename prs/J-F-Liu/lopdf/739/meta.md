# perf: delete outlines with one traversal of the document

- **Repo:** J-F-Liu/lopdf (2316★)
- **PR:** https://github.com/J-F-Liu/lopdf/pull/739
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +39 -10 in 2 files
- **Languages:** Rust

## What

delete_outlines went through the whole document once per outline item.

## How

Collects the items and deletes them in one pass.

## Impact

500 items in 5,000 pages: 350 ms to 0.93 ms. Outlines with cycles are deleted instead of returning an error.
