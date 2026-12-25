# fix(memory): keep errors and deleters inside array literals
carp-lang/Carp · https://github.com/carp-lang/Carp/pull/1639 · bug · open · opened 2026-12-25

## What we did
The compiler ignored memory errors inside array literals, so some programs freed memory twice or leaked it. The memory pass keeps the errors and the clean-up code of the elements.

## How we caught it
Filed by a maintainer.

## Why this fix
The address sanitizer on 12 small programs settled a review concern about a new double free: there is none.

## Results
The double free from the issue is now a compile error, and the leak is gone. The full test suite passes.

## Outcome
Open.
