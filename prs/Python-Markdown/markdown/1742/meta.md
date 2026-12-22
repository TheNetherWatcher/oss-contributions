# Fix quadratic time for inline tails in a paragraph with many elements

- **Repo:** Python-Markdown/markdown (4.3k★)
- **PR:** https://github.com/Python-Markdown/markdown/pull/1742
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-11
- **Closed/merged:** 2026-12-21
- **Issue:** -
- **Diff:** +14 -2 in 3 files
- **Languages:** Python

## What

InlineProcessor.run located where to insert a child's tail with list(currElement).index(child), copying and searching the parent once per child with a tail; a second inline pass (e.g. smarty) over a paragraph already split into many elements made that quadratic.

## How

Count the child's position in the loop instead of searching for it; iteration visits inserted elements, so the counter stays equal to the index. Changelog entry and a smarty regression test.

## Impact

With smarty, 10k code spans in one paragraph 726 -> 147 ms, 10k hard breaks 708 -> 139 ms, 20k lines with nl2br 2.80 -> 0.50 s (CPython 3.13, M4 Pro); rendered HTML unchanged, including docs/changelog.md.
