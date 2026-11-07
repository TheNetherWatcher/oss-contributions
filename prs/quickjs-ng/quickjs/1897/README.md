# Use memchr and memcmp in String.prototype.indexOf and includes
quickjs-ng/quickjs · https://github.com/quickjs-ng/quickjs/pull/1897 · performance · open · opened 2026-11-07

## What we did
String.prototype.indexOf and includes in quickjs-ng compared position by position with a width check per character, skipping the faster string_indexof helper split/replaceAll already used. Route forward search through string_indexof; for 8-bit strings use memchr for single-char needles and memcmp for candidate matches. Edge-case tests added (wide needle in 8-bit haystack, surrogates, start past end, needle longer than haystack).

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
libc memchr/memcmp are vectorised and the helper already existed and was trusted by split/replaceAll, so this reuses proven code rather than adding a new search algorithm.

## Results
9 KB latin1 miss 11.6x; 16-bit haystack 4.4x; short strings 1.6-1.8x. 1.6M-case fuzz identical.

## Outcome
Open, awaiting review.
