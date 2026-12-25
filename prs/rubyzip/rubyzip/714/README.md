# Leave times that do not fit out of the UT extra field
rubyzip/rubyzip · https://github.com/rubyzip/rubyzip/pull/714 · bug · open · opened 2026-12-25

## What we did
Entry times after 2038 or before 1901 wrapped to another date when written to the universal time field. Leaves a time that does not fit out of the field, so the modification time is read from the DOS fields.

## How we caught it
Found by reading the code that packs the times; not reported before.

## Why this fix
The DOS fields go up to 2107 and already hold the right time, so readers only need the wrong value gone.

## Results
An entry dated 2040 reads back as 2040 instead of 1904.

## Outcome
Open.
