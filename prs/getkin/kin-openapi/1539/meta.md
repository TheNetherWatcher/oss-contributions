# openapi3: validate shared schemas once per document

- **Repo:** getkin/kin-openapi (3332★)
- **PR:** https://github.com/getkin/kin-openapi/pull/1539
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +120 -3 in 4 files
- **Languages:** Go

## What

Validating a document validated a shared schema again for each schema that refers to it.

## How

Remembers the valid schemas during one validation, separately for requests and responses.

## Impact

Stripe's public specification: 1,040 ms to 9.8 ms. Same errors in 36,952 validations, including the APIs.guru directory.
