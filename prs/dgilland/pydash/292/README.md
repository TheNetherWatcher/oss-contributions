# Fix number_format separator placement for negative numbers
dgilland/pydash · https://github.com/dgilland/pydash/pull/292 · bug fix · merged · opened 2026-10-10, merged 2026-10-17

## What we did
`number_format(-999)` returned `'-,999'`. We strip the minus sign before grouping the integer digits and put it back afterwards. We also added negative cases to `test_number_format`, a changelog line, and an AUTHORS entry.

## How we caught it
We filed issue #289 ourselves, after reading `number_format` in `strings.py`. The issue shows that `-999`, `-123456` and `-123456789.12` all gave the wrong output. `-1234` was fine. The existing tests only covered positive numbers.

## Why this fix
The integer part is reversed and chopped into groups of 3 with the `-` still attached, so the sign counts as a digit. When the digit count is a multiple of 3, the sign ends up in its own group. Removing the sign before grouping fixes this directly, with no special-casing of lengths. The new tests include a custom separator and a decimal scale. The PR says 4 of them fail on the old code, and that the full suite passes with 100% coverage and clean `ruff` checks.

## Outcome
Merged on 2026-10-17. The maintainer left no review comments. Only the Coveralls bot commented, reporting coverage unchanged at 100%.
