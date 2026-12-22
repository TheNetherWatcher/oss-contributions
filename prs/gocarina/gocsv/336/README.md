# Switch on reflect kind instead of boxing each field
gocarina/gocsv · https://github.com/gocarina/gocsv/pull/336 · performance · merged · opened 2026-12-10

## What we did
setField and getFieldAsString called field.Interface() on every cell only to type-switch on it, allocating for most values. Switch on field.Kind() limited to unnamed builtin types (PkgPath empty), so named types still go to default and their (un)marshal methods, matching the old type switch.

## How we caught it
Self-sourced: profiled marshal/unmarshal of a 10k-row file; boxing in the type switch dominated allocations.

## Why this fix
Dropped a toInt SplitN tweak from the patch to avoid conflicting with open PR #333; #327 touches lines just above, trivial rebase offered.

## Results
10k rows x 8 cols, benchstat n=10, M4 Pro: unmarshal -10% time, -57% allocs; marshal -19% time, -73% allocs; MarshalCSVWithoutHeaders -14%.

## Outcome
Merged on 2026-12-12.
