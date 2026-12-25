# Remove a fixed indentation from the lines of a footnote

- **Repo:** thephpleague/commonmark (2988★)
- **PR:** https://github.com/thephpleague/commonmark/pull/1253
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +41 -5 in 4 files
- **Languages:** PHP

## What

The first indented line of a footnote set how much indentation all its lines lost, so later lines could lose text.

## How

Removes four columns from every line.

## Impact

`normal paragraph` is no longer rendered as `rmal paragraph`; code blocks at the start of a footnote are kept. Same blocks as GitHub's renderer for the test document.
