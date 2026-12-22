# Fix quadratic time for inline tails in a paragraph with many elements
Python-Markdown/markdown · https://github.com/Python-Markdown/markdown/pull/1742 · performance · merged · opened 2026-12-11

## What we did
InlineProcessor.run located where to insert a child's tail with list(currElement).index(child), copying and searching the parent once per child with a tail; a second inline pass (e.g. smarty) over a paragraph already split into many elements made that quadratic. Count the child's position in the loop instead of searching for it; iteration visits inserted elements, so the counter stays equal to the index. Changelog entry and a smarty regression test.

## How we caught it
Self-sourced by reading markdown/treeprocessors.py; no issue filed (the project asks for a description, not a linked issue).

## Why this fix
A running counter replaces an O(n) copy-and-search per child with O(1), with no change to output.

## Results
With smarty, 10k code spans in one paragraph 726 -> 147 ms, 10k hard breaks 708 -> 139 ms, 20k lines with nl2br 2.80 -> 0.50 s (CPython 3.13, M4 Pro); rendered HTML unchanged, including docs/changelog.md.

## Outcome
Merged on 2026-12-21.
