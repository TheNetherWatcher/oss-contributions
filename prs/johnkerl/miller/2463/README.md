# Don't add a trailing newline to folded fields in DCF input
johnkerl/miller · https://github.com/johnkerl/miller/pull/2463 · bug · open · opened 2026-12-21

## What we did
Folded (multi-line) fields in Debian control input were stored with an extra newline, so `mlr --dcf cat` added a line with one space, and one more on every further pass. The reader trims exactly one trailing newline, which keeps a final ` .` line.

## How we caught it
Self-sourced by reading the DCF reader and round-tripping a folded field; not filed before, so we opened issue #2462 with the PR.

## Why this fix
The newline is added by the parser library to every continuation line and isn't part of the value (Debian policy 5.1). Trimming all newlines would lose a genuine blank last line.

## Outcome
Open. Two new cases in test/cases/io-dcf that fail on main. Unit and regression tests pass.
