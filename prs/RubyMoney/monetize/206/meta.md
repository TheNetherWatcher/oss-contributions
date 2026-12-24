# Parse amounts with a Unicode minus sign as negative

- **Repo:** RubyMoney/monetize (451★)
- **PR:** https://github.com/RubyMoney/monetize/pull/206
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +24 -1 in 3 files
- **Languages:** Ruby

## What

Amounts written with a Unicode minus sign were parsed as positive.

## How

The parser treats U+2212 as a hyphen, for UTF-8 input only.

## Impact

New spec fails before and passes after. All 356 specs pass, including one for other encodings.
