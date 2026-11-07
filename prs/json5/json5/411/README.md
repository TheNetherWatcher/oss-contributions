# Fix error positions on line terminators
json5/json5 · https://github.com/json5/json5/pull/411 · bug fix · merged · opened 2026-10-22, merged 2026-10-29

## What we did
We changed the parser's `read()` so a parse error on a line terminator is reported on the line it ends, not at column 0 of the next line. We also made `\r`, `U+2028` and `U+2029` count as line terminators, with `\r\n` counted once. Before, `JSON5.parse('"x\ny"')` reported 2:0 and now reports 1:3. `'1\r\r}'` reported 1:4 and now reports 3:1. We added a CHANGELOG entry.

## How we caught it
Self-sourced. We found it by reading `lib/parse.js`, then filed issue #410 ourselves. The issue also noted that an existing test asserted `2:0` for `'"\n"'`, which looked like it had locked in the bug.

## Why this fix
The root cause was that `read()` bumped `line` as soon as it consumed `\n`. We now defer the bump until the next character is read, so the terminator itself stays on its own line. Counting the other terminators follows the spec's LineTerminator list. The changed test now expects `1:2`. We added tests for a terminator as the invalid character and for positions after each terminator kind. `npm test` (100% coverage), lint and type tests passed, and benchmark parse numbers were within noise. The maintainer, jordanbtucker, requested one change: use the existing `peekCodePoint()` for the `\r\n` lookahead instead of duplicating it. We took it.

## Outcome
Merged on 2026-10-29 after approval from jordanbtucker. He called deferring the line bump a clean approach.
