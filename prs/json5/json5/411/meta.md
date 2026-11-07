# Fix error positions on line terminators

- **Repo:** json5/json5 (7179★)
- **PR:** https://github.com/json5/json5/pull/411
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-22
- **Closed/merged:** 2026-10-29
- **Issue:** json5/json5#410
- **Diff:** +51 -9 in 3 files
- **Languages:** JavaScript

## What

Parse errors on a newline were reported at column 0 of the next line, and lone \r, U+2028 and U+2029 weren't counted as line terminators.

## How

In lib/parse.js read() now advances the line when the character after a terminator is read and treats \r, U+2028, U+2029 (and \r\n once) as terminators per spec; tests and changelog updated.
