# perf: cut ParseDN allocations for DNs without escapes

- **Repo:** go-ldap/ldap (2463★)
- **PR:** https://github.com/go-ldap/ldap/pull/659
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-05
- **Closed/merged:** 2026-12-07
- **Issue:** https://github.com/go-ldap/ldap/issues/652
- **Diff:** +19 -2 in 2 files
- **Languages:** Go

## What

decodeString rebuilt every attribute type and value via []rune and a strings.Builder, and ParseDN allocated an unused trailing RDN.

## How

Return trimmed fields as-is when they have no escapes/special chars and are valid UTF-8; drop the unused allocation.

## Impact

time -23%, B/op -29%, allocs 27 -> 16.
