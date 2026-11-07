# Fix intcomma returning scientific notation for large floats
humanize · https://github.com/python-humanize/humanize/pull/432 · bug fix · open · 2026-10-02

## What we did
`intcomma()` now returns a plain grouped number for floats whose string form uses an exponent. Before, `intcomma(1e16)` gave `'1e+16'` and `intcomma(0.00001)` gave `'1e-05'`. For those floats we format through `Decimal(str(value))` and keep the trailing `.0`. The results are `'10,000,000,000,000,000.0'` and `'0.00001'`. Ints, non-exponent floats and the `ndigits` path are unchanged. We added cases to `test_intcomma` and one German-locale check in `test_i18n`.

## How we caught it
Self-sourced. We filed issue #431 ourselves with a repro, showing the switch to exponent form at 1e16 and the same problem for small values. Passing `ndigits` was a known workaround.

## Why this fix
The root cause is that `f"{value:,}"` on a float uses `repr()`-style formatting, which switches to an exponent at 1e16. Going through `Decimal(str(value))` keeps the exact digits the float prints and avoids the exponent. Keeping `.0` matches what smaller floats already return, for example `intcomma(1e15)`. The new tests cover 1e15, 1e16, -1e16, 1.5e20, 1.2345e16, 1e-5, a string input `"1.5e20"`, and the German-locale separators. The PR reports the full suite, prek and mypy passing locally. Alternatives are not recorded.

## Outcome
Still open with no comments or reviews as of this check.
