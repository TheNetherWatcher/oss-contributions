# Let parse accept zero-precision exponent format ({:.0e})
r1chardj0n3s/parse · https://github.com/r1chardj0n3s/parse/pull/255 · bug fix · open · opened 2026-10-09

## What we did
`parse` is meant to invert `format`, but the `e`/`E` pattern required a decimal point and fraction digits in the mantissa. `format(1e5, ".0e")` gives `1e+05`, and `parse.parse("{:.0e}", "1e+05")` returned `None`. When the precision is explicitly `0`, the mantissa now matches a bare integer. We also added regression cases to `test_numbers`.

## How we caught it
Not recorded as an external report, and no linked issue. From the PR text, we spotted the format/parse round-trip mismatch ourselves. It follows the same pattern as earlier PR #227, which fixed `f`/`F`.

## Why this fix
The change is one pattern in `_handle_field`, switching the mantissa on `format["precision"] == "0"`. Plain `{:e}` still rejects `1e+05`, so existing strictness is unchanged. Tests cover `.0e` and `.0E`, negatives, `inf`, rejection of `1.0e+05` under `.0e`, and rejection of `1e+05` under plain `{:e}`. A commenter, carlitogwapito, suggested a signed-zero check, because `0.0 == -0.0` would hide a lost sign. They supplied a test-only commit comparing `.hex()` values, which we cherry-picked with authorship kept. The suite passed locally (101 passed, 1 skipped; the `check_typing.py` collection failure was excluded). Codecov reported that the modified lines were covered.

## Outcome
Open at the time of writing. The maintainer has not responded in the recorded comments.
