# Make the regexp analyzer's POSIX named class lookup linear
ClickHouse/ClickHouse · https://github.com/ClickHouse/ClickHouse/pull/128394 · performance fix · open · 2026-10-31

## What we did
Inside a regex character class, each `[:` made `skipPosixNamedClass` scan for a closing `:]`, and that scan ran to the end of the pattern. A pattern with many `[:` and no `:]` therefore made the analysis quadratic, before re2 was even built. We find the last `:]` once with `rfind` and pass it down. A `[:` after it returns immediately. When a scan does run, it is guaranteed to succeed, so each character is scanned at most once.

## How we caught it
Issue #119581, filed by someone else (clickgapai), with a repro: `SELECT match(materialize('x'), concat('*[', repeat('[:', 250000), 'x]'))` took about 34 s. We picked it up from a vetted scout list of free issues.

## Why this fix
The issue's root-cause analysis was that a failed scan is monotone: if no `:]` exists after a position, none exists after any later one. That makes the repeated scans pure waste. The fix applies exactly this fact and keeps the function's return values the same. The PR body gives analyzer timings for the issue's pattern: 0.30 s to under 1 ms at 25k `[:`, 4.6 s to under 1 ms at 100k, and 28.9 s to under 1 ms at 250k. We compared old and new functions at every `[` of 300,000 random patterns with no differences. We also wrote a Lean 4 proof of equivalence, linked from the PR. A new stateless test, `05473_regexp_posix_class_scan_linear`, covers the issue's query, a valid class, a named class before the run, and a `:]` after it. We did not build the full server locally, so that stateless test was unrun when the PR was opened.

## Outcome
Open. The CLA check passed. No maintainer review is recorded yet.
