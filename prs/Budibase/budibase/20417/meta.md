# Allow duplicating a view

- **Repo:** Budibase/budibase (28513★)
- **PR:** https://github.com/Budibase/budibase/pull/20417
- **Type:** feature
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** https://github.com/Budibase/budibase/issues/19744
- **Diff:** +237 -37 in 11 files
- **Languages:** TypeScript, Svelte

## What

Views could not be copied, so a similar view had to be rebuilt from scratch. Added a Duplicate action to the view menus and an endpoint behind it.

## How

The copy keeps the filters, sorting, columns and access roles of the original. The shared naming helper now returns the first free name, because it could return a taken one for names with brackets.

## Impact

A view is copied in one click; view tests pass on the internal database and Postgres, and it was checked in the running app.
