# Fix Riffle[{a}, x] appending a trailing separator
Mathics3/mathics-core · https://github.com/Mathics3/mathics-core/pull/2017 · bug fix · merged · 2026-10-16 (merged 2026-10-17)

## What we did
Changed `Riffle` so a non-list separator is inserted only between elements, so `Riffle[{a}, x]` gives `{a}` as in Wolfram. List separators still use the existing `riffle_lists` path. We added `Riffle` test cases and a CHANGES.md entry, and updated two `ExportString` CSV doctests, which had recorded the old trailing-comma output.

## How we caught it
Issue #2003, filed by tombouctou. It showed `Riffle[{a}, x]` returning `{a, x}` and noted that `StringJoin[Riffle[{"1"}, ","]]` gives `"1,"`. The same reviewer later found the CSV doctest breakage when CI went red.

## Why this fix
The root cause was that `Riffle.eval` wrapped a non-list separator as `[sep]` and passed it to `riffle_lists`. That function appends a trailing separator when both lists have equal length, which is always true for a one-element list. We fixed it at the source, not by special-casing one-element lists. List separators were left unchanged because `Riffle[{a}, {x}]` giving `{a, x}` is correct. The reviewer checked nine cases against WMA 15. The red build came from the CSV exporter, which uses `Riffle[#, sep]`. The new output matches WMA, so we corrected the expected doctest text. Rocky's review suggestions adjusted test descriptions.

## Outcome
Merged the next day. Rocky approved with "LGTM".
