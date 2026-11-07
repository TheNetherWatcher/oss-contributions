# Fix floor and ceil precision errors for float inputs
dgilland/pydash · https://github.com/dgilland/pydash/pull/294 · bug fix · merged · opened 2026-10-10, merged 2026-10-17

## What we did
`floor` and `ceil` with a `precision` argument were off by one unit for many ordinary floats, for example `floor(0.29, 2)` gave `0.28` and `ceil(1.1, 2)` gave `1.11`. For float inputs they now shift the decimal point on the float's shortest `repr` using `Decimal.scaleb`, which is exact. Ints, Decimals, non-finite floats and non-int precision keep the old path. We also added a changelog entry.

## How we caught it
Self-sourced: we filed issue #291 ourselves. It includes a repro and a sweep over the two-decimal values 0.01 to 4.99, where 34 gave a wrong `floor` and 33 a wrong `ceil`. It also noted that lodash avoids this in `createRound` by shifting the exponent through the string form.

## Why this fix
The root cause is that multiplying by `10 ** precision` is inexact (`0.29 * 100 == 28.999999999999996`), and floor/ceil turn the tiny error into a whole unit. A decimal shift is the same idea as lodash's. We left `round_` unchanged: the PR says it lacks the directed-rounding problem in the same way, and switching it would change results for some half-way values. Non-finite inputs still raise as before, and a test covers that. Added float cases for both functions (positive, negative, list input, negative precision). Per the PR body, 9 of them fail on the old code, and the full suite passes at 100% coverage with ruff clean.

## Outcome
Merged on 2026-10-17. It had no review comments; the Coveralls bot reported 100% coverage. It closed #291.
