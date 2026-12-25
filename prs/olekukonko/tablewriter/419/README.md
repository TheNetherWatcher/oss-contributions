# fix(renderer): keep multi-line body cells in one row for HTML and Markdown
olekukonko/tablewriter · https://github.com/olekukonko/tablewriter/pull/419 · bug · merged · opened 2026-12-19

## What we did
The HTML and Markdown renderers wrote a <tr> / pipe line for every line of a multi-line body row, so a cell with a line break became extra rows, and HTML rowspan under vertical merge was wrong. Both renderers now collect a row's lines (IsSubRow) and write the row once it ends, as the Markdown renderer already did for headers since #404. joinHeaderLine became joinLines with a separator: newline for HTML (existing <br>/AddLinesTag handling now runs), space for Markdown.

## How we caught it
Self-sourced: read the renderers and noticed body rows lacked the header fix from #362/#404. Filed #418 with a repro.

## Why this fix
Reuses the existing header joiner and keeps the core Row contract unchanged.

## Results
Updated TestHTMLMultiLine (+ vertical-merge case), added TestMarkdownMultiLineRow; new tests fail on master. go test -race, vet, gofmt clean. Flagged: TestMarkdownLongValues now expects wrapped body text on one line.

## Outcome
Merged on 2026-12-23.
