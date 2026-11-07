# Raise BadNumValueError from number_to_words for inf and nan
jaraco/inflect · https://github.com/jaraco/inflect/pull/297 · bug fix · open (no reviews yet) · opened 2026-10-24

## What we did
`number_to_words` returned "zero" (or "minus zero") for `inf`, `-inf` and `nan`. We made it raise `BadNumValueError` for non-finite numeric input. This is the same error `number_to_currency` and `num` already raise. We added a parametrized test (float and `Decimal` infinities and NaNs, including `sNaN`) and a newsfragment.

## How we caught it
Self-sourced. We found it by reading the code. The function turns the number into a string and strips every non-digit, so "inf" and "nan" leave no digits and read as zero. We filed issue #296 ourselves and then opened this PR to fix it.

## Why this fix
The root cause is that non-digits are silently stripped. Returning a wrong answer ("zero") for infinity is worse than an error, and raising matches how the sibling functions already behave. We only check numeric input (`isinstance(num, Number)`), so strings and ordinals behave exactly as before and there's no compatibility break for string callers. The check runs on the string form, lowercased with the sign removed, so it covers `inf`, `infinity`, `nan` and `snan` for both floats and `Decimal`. The new test fails without the fix. `tox` passed locally. Not recorded: alternatives considered. From the diff, the obvious one would be to format the value as "infinity" or "not a number", but that isn't spellable as a number and doesn't fit the existing error convention.

## Outcome
Open. At the time of writing there were no maintainer comments or reviews.
