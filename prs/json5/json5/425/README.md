# perf: read plain string runs as one slice in parse
json5/json5 · https://github.com/json5/json5/pull/425 · performance · closed-unmerged · opened 2026-11-22

## What we did
parse appended string chars one at a time, leaving each parsed string as a V8 rope with a heap node per char, retained in the result (issue #85). readStringRun scans to the next special char (quotes, backslash, line terminators, EOF) and appends one source.slice; falls back to read() around line terminators so line/column stay exact. CHANGELOG entry.

## How we caught it
Found by a memory-focused agent reading parsers in repos we'd contributed to; verified column/line handling against read().

## Why this fix
One slice per run avoids the rope entirely and also removes per-char lexer overhead.

## Results
Retained heap -88/-89%, peak RSS up to -61%, parse ~1.9x faster on 0.6-32 MB docs; 300k fuzz cases identical incl. error positions.

## Outcome
Closed without merging on 2026-12-24.
