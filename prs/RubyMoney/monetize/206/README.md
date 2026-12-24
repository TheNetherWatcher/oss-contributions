# Parse amounts with a Unicode minus sign as negative
RubyMoney/monetize · https://github.com/RubyMoney/monetize/pull/206 · bug · open · opened 2026-12-24

## What we did
Amounts written with a Unicode minus sign were parsed as positive. The parser treats U+2212 as a hyphen, for UTF-8 input only.

## How we caught it
Found by reading the source and reproducing it; no existing report found.

## Why this fix
All existing sign rules then apply unchanged.

## Results
New spec fails before and passes after. All 356 specs pass, including one for other encodings.

## Outcome
Open, awaiting review.
