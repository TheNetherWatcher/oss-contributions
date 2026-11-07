# fix(markdown): write list labels without a duplicate marker
opendataloader-project/opendataloader-pdf · https://github.com/opendataloader-project/opendataloader-pdf/pull/805 · bug fix · merged · opened 2026-10-16, merged 2026-11-02

## What we did
With `--use-struct-tree`, Markdown output no longer doubles list markers. Ordered tagged lists with `/ListNumbering` and gap-free labels now render as `1. First step` instead of `- 1. First step`. Bullet labels shared by two or more items are stripped, so `- • item` becomes `- item`. Other labels (for example `①`) stay as text. Adjacent ordered lists are separated by `<!-- -->` so CommonMark keeps each list's numbers. JSON and tagged-PDF output no longer misreport such lists as unordered. Output without `--use-struct-tree` is unchanged.

## How we caught it
Issue #797, filed by another user (chiselko6), with a Chrome-rendered tagged PDF reproducing `- 1. First step` and `- • First item`.

## Why this fix
Our first version was fixing the issue cases, but maintainer bundolee requested changes: the rule for which labels to strip was too broad and some labels lost content. They supplied a behavior table and an acceptance test, `Review805_ListMarkersTest`, which we added as given. Rules adopted: without `/ListNumbering`, strip only when two or more items share the label; `N.` only for a real ordered list. Round 2 found four other outputs changing from `main` (a numbered paragraph before or after an ordered list, and others), fixed with rows 13-18 and a rebase over a `MarkdownGenerator` conflict. CodeRabbit threads were fixed too: labels containing a letter or digit (like `Q:`) are not bullets, and whitespace chunks in a `Lbl` no longer push the label end into the body. Each fix got a test that fails without it; the full core suite (950 tests) and the bench regression check passed.

## Outcome
Approved after round 3 and merged 2026-11-02. The maintainer confirmed numbers survive in a CommonMark viewer and bullet labels no longer follow the `-`.
