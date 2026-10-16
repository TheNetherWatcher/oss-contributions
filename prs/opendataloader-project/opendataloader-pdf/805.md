# fix(markdown): write list labels without a duplicate marker

- **Repo:** opendataloader-project/opendataloader-pdf (30189★)
- **PR:** https://github.com/opendataloader-project/opendataloader-pdf/pull/805
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-16
- **Closed/merged:** 2026-11-02
- **Issue:** opendataloader-project/opendataloader-pdf#797
- **Diff:** +1403 -7 in 6 files
- **Languages:** Java

## What

With --use-struct-tree, markdown list items got a '- ' prefix on top of their own label, e.g. '- 1. First step' or '- • item'.

## How

In MarkdownGenerator/TaggedDocumentProcessor, ordered /ListNumbering lists with gapless labels are written as 'N. text' (separated by <!-- -->), bullet labels shared by 2+ items are stripped to '- '; JSON numbering style becomes 'unordered' for such lists; non-struct-tree output unchanged. Large test additions.
