# fix(postgres): read by a list of users unprepared to avoid a slow generic plan
openfga/openfga · https://github.com/openfga/openfga/pull/3513 · performance · open · opened 2026-12-24

## What we did
Postgres could switch the lookup by a list of users to a generic plan that reads every tuple of the type and relation. Runs lookups by more than one user unprepared when pgx's default statement cache is in use.

## How we caught it
Open issue #3506, found while looking for performance work; reproduced locally first.

## Why this fix
Only the affected query changes, and modes the operator chose are kept.

## Results
ListObjects with 40,000 objects: 11-12.7 s to 0.20-0.25 s. The new test fails without the fix.

## Outcome
Open, awaiting review.
