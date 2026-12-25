# Fix code blocks at the start of a list item gaining spaces

- **Repo:** thephpleague/html-to-markdown (1912★)
- **PR:** https://github.com/thephpleague/html-to-markdown/pull/315
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +45 -23 in 3 files
- **Languages:** PHP

## What

Every line of a code block at the start of a list item gained spaces.

## How

Indents the lines by the length of the list marker for such items.

## Impact

The code is the same after rendering the Markdown, in nine combinations of lists, quotes and code blocks.
