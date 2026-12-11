# doc: Subset and Slice return a view, not a copy

- **Repo:** samber/lo (21454★)
- **PR:** https://github.com/samber/lo/pull/1106
- **Type:** docs
- **Status:** open
- **Opened:** 2026-12-11
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +5 -5 in 4 files
- **Languages:** Go, Markdown

## What

Subset's docstring, README and docs page said it returns a copy, but it returns collection[offset:offset+length], so writes and appends to the result change the input. The Slice README/docs pages had the same stale wording.

## How

Applied the wording fix #785 made to the Slice docstring to Subset and to the README and docs pages. Doc-only; offered to make Subset copy instead if preferred.

## Impact

Docs now match behavior: Subset(in, 1, 2) result aliases in (sub[0]=99 and append(sub, 77) turn [1 2 3 4 5] into [1 99 3 77 5]).
