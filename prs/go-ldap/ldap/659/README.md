# perf: cut ParseDN allocations for DNs without escapes
go-ldap/ldap · https://github.com/go-ldap/ldap/pull/659 · performance · merged · opened 2026-12-05

## What we did
Return trimmed fields as-is when they have no escapes/special chars and are valid UTF-8; drop the unused allocation.

## How we caught it
Issue #652 asked for fewer ParseDN allocations; profiled the benchmark from the issue.

## Why this fix
Fast path only for inputs where the old path is an identity; pre-sizing RDNs skipped because malformed input could allocate in proportion to its size.

## Results
benchstat -count=8, Go 1.27, M4 Pro; 60 s fuzz (5.2M inputs) of old vs new decodeString identical.

## Outcome
Merged on 2026-12-07.
