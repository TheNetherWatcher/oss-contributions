# perf: read plain string runs as one slice in parse

- **Repo:** json5/json5 (7184★)
- **PR:** https://github.com/json5/json5/pull/425
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-11-22
- **Closed/merged:** 2026-12-24
- **Issue:** -
- **Diff:** +36 -1 in 2 files
- **Languages:** JavaScript,Markdown

## What

parse appended string chars one at a time, leaving each parsed string as a V8 rope with a heap node per char, retained in the result (issue #85).

## How

readStringRun scans to the next special char (quotes, backslash, line terminators, EOF) and appends one source.slice; falls back to read() around line terminators so line/column stay exact. CHANGELOG entry.

## Impact

Retained heap -88/-89%, peak RSS up to -61%, parse ~1.9x faster on 0.6-32 MB docs; 300k fuzz cases identical incl. error positions.
