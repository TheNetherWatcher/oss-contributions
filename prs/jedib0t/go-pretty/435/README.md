# text: keep wrapped lines within wrapLen when a wide rune would overflow
jedib0t/go-pretty · https://github.com/jedib0t/go-pretty/pull/435 · bug fix · merged · 2026-10-19 (opened 2026-10-10)

## What we did
`WrapHard`, `WrapSoft` and `WrapText`, and tables using `WidthMax`, no longer emit lines wider than `wrapLen` when the text has wide (CJK) runes. A wide rune that would overflow moves to the next line. One that can never fit, for example with `wrapLen` 1, gets its own line. Zero-width combining marks stay with their base rune. `wrapHard` and `wrapSoft` now end a line at `lineLen >= wrapLen` instead of `==`, so an inter-word space isn't added to a full line.

## How we caught it
Self-sourced. We filed issue #434 ourselves with a repro. `WrapHard("生命生命生命", 3)` gave three 4-column lines, and a table with `WidthMax: 3` had every row one column wider than its borders. We also noticed that the test added in #408 asserted 4-column lines for `wrapLen` 3. Not recorded beyond the issue: how we first found it.

## Why this fix
- The root cause is in `appendChar`. It only checked `lineLen >= wrapLen` before adding a rune, never whether the rune itself fit. Checking `lineLen + RuneWidth(char) > wrapLen` fixes it at the source, so all three wrap functions and the table renderer are fixed together.
- The "line is non-empty" guard avoids an infinite or empty-line loop when a rune can never fit.
- We corrected the #408 test, so `WrapHard("世世世世世世", 3)` now yields one rune per line.
- We added wide-rune tests for all three wrap functions, including escape sequences, plus a table test across each width enforcer that checks row width matches the border.
- Coveralls reported coverage unchanged at 100%, and the Sonar quality gate passed.

## Outcome
Merged nine days after opening. The maintainer commented "Thanks for the fix."
