# Allow duplicating a view
Budibase/budibase · https://github.com/Budibase/budibase/pull/20417 · feature · open · opened 2027-01-01

## What we did
Views could not be copied, so a similar view had to be rebuilt from scratch. Added a Duplicate action to the view menus and an endpoint behind it. The copy keeps the filters, sorting, columns and access roles of the original. The shared naming helper now returns the first free name, because it could return a taken one for names with brackets.

## How we caught it
Requested in issue #19744. The naming problem showed up while reading the helper that duplicated tables already use.

## Why this fix
It follows how tables are duplicated. A new view takes the roles of its table, so copying the original's roles avoids giving more people access. Views are stored by name, so a repeated name would have overwritten an earlier copy.

## Results
A view is copied in one click; view tests pass on the internal database and Postgres, and it was checked in the running app.

## Outcome
Open.
