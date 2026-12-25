# openapi3: validate shared schemas once per document
getkin/kin-openapi · https://github.com/getkin/kin-openapi/pull/1539 · performance · open · opened 2026-12-25

## What we did
Validating a document validated a shared schema again for each schema that refers to it. Remembers the valid schemas during one validation, separately for requests and responses.

## How we caught it
Found by validating large public specifications; not reported before.

## Why this fix
Only valid schemas are skipped, so invalid ones are still reported for every use.

## Results
Stripe's public specification: 1,040 ms to 9.8 ms. Same errors in 36,952 validations, including the APIs.guru directory.

## Outcome
Open.
