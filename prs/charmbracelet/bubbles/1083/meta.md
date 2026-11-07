# perf(viewport): cache line widths for soft wrapping

- **Repo:** charmbracelet/bubbles (9032★)
- **PR:** https://github.com/charmbracelet/bubbles/pull/1083
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-06
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +141 -2 in 2 files
- **Languages:** Go

## What

Viewport with SoftWrap measured every line width several times per keypress, making scrolling laggy on large documents.

## How

Caches line widths (pointer plus sync.Once) filled on first use and reset in SetContentLines; viewport.go and tests.

## Impact

SoftWrapScroll (10k lines) 34.5-55.6ms to 0.27-0.30ms (-99.5%)
