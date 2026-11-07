# Fix %z pattern to match only offsets strptime accepts
r1chardj0n3s/parse · https://github.com/r1chardj0n3s/parse/pull/266 · bug fix · merged · opened 2026-10-22, merged same day

## What we did
We tightened the regex behind the `%z` field. It now requires a `+` or `-` sign and the minutes part, and it accepts `Z`. `Z` is matched case-sensitively (`(?-i:Z)`), as `strptime` does, so `10:30z` still returns `None`. Inputs like `10:30|0200` or `10:30+02` used to raise `ValueError`. They now return `None`, which is what `parse` and `search` promise.

## How we caught it
Self-sourced, by reading the code. We filed issue #265 ourselves. The old pattern `[+|-]` is a character class, so `|` counted as a sign. Minutes were also optional. The issue has repros that raise `ValueError` from `strptime`, plus `2024-01-02 10:30Z` returning `None` even though `strptime` accepts it on Python 3.7+.

## Why this fix
The root cause is that the pattern accepted a different language than `strptime`'s `%z`. Fixing the pattern is better than catching `ValueError` after the match, because that would hide a wrong match instead of making it fail cleanly. The case-sensitive `Z` follows from the default case-insensitive matching: a plain `Z` would have let `z` through and reintroduced the crash. We added tests for the rejected inputs (via `parse` and `search`) and for `Z`, and the full suite passed. No maintainer review feedback is recorded.

## Outcome
Merged within hours of opening (+20/-1). It closes #265.
