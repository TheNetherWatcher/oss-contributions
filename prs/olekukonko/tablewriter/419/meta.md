# fix(renderer): keep multi-line body cells in one row for HTML and Markdown

- **Repo:** olekukonko/tablewriter (4832★)
- **PR:** https://github.com/olekukonko/tablewriter/pull/419
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-12-19
- **Closed/merged:** 2026-12-23
- **Issue:** olekukonko/tablewriter#418
- **Diff:** +165 -22 in 4 files
- **Languages:** Go

## What

The HTML and Markdown renderers wrote a <tr> / pipe line for every line of a multi-line body row, so a cell with a line break became extra rows, and HTML rowspan under vertical merge was wrong.

## How

Both renderers now collect a row's lines (IsSubRow) and write the row once it ends, as the Markdown renderer already did for headers since #404. joinHeaderLine became joinLines with a separator: newline for HTML (existing <br>/AddLinesTag handling now runs), space for Markdown.

## Impact

Updated TestHTMLMultiLine (+ vertical-merge case), added TestMarkdownMultiLineRow; new tests fail on master. go test -race, vet, gofmt clean. Flagged: TestMarkdownLongValues now expects wrapped body text on one line.
