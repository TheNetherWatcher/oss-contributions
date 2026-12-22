# Switch on reflect kind instead of boxing each field

- **Repo:** gocarina/gocsv (2.1k★)
- **PR:** https://github.com/gocarina/gocsv/pull/336
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-10
- **Closed/merged:** 2026-12-12
- **Issue:** -
- **Diff:** +23 -13 in 1 file
- **Languages:** Go

## What

setField and getFieldAsString called field.Interface() on every cell only to type-switch on it, allocating for most values.

## How

Switch on field.Kind() limited to unnamed builtin types (PkgPath empty), so named types still go to default and their (un)marshal methods, matching the old type switch.

## Impact

10k rows x 8 cols, benchstat n=10, M4 Pro: unmarshal -10% time, -57% allocs; marshal -19% time, -73% allocs; MarshalCSVWithoutHeaders -14%.
