# Fix %z pattern to match only offsets strptime accepts

- **Repo:** r1chardj0n3s/parse (1798★)
- **PR:** https://github.com/r1chardj0n3s/parse/pull/266
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-22
- **Closed/merged:** 2026-10-22
- **Issue:** r1chardj0n3s/parse#265
- **Diff:** +20 -1 in 2 files
- **Languages:** Python

## What

%z pattern matched inputs strptime rejects (e.g. '10:30|0200', '10:30+02') and raised ValueError instead of returning None; didn't match 'Z'.

## How

Regex now requires +/- sign and minutes, accepts case-sensitive Z via (?-i:Z); tests added.
