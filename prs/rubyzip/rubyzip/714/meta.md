# Leave times that do not fit out of the UT extra field

- **Repo:** rubyzip/rubyzip (1433★)
- **PR:** https://github.com/rubyzip/rubyzip/pull/714
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +64 -6 in 3 files
- **Languages:** Ruby

## What

Entry times after 2038 or before 1901 wrapped to another date when written to the universal time field.

## How

Leaves a time that does not fit out of the field, so the modification time is read from the DOS fields.

## Impact

An entry dated 2040 reads back as 2040 instead of 1904.
