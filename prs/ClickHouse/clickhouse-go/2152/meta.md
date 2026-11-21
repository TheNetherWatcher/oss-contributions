# perf(column): scan Array(String) into []string without reflection

- **Repo:** ClickHouse/clickhouse-go (3357★)
- **PR:** https://github.com/ClickHouse/clickhouse-go/pull/2152
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-21
- **Closed/merged:** -
- **Issue:** ClickHouse/clickhouse-go#1747
- **Diff:** +92 -7 in 3 files
- **Languages:** Go

## What

Array.ScanRow went through scanSlice per element (boxing into any, reflect.ValueOf, reflect.New, setJSONFieldValue, reflect.Append), the main cost of scanning Array(String) into []string.

## How

Adds a fast path in ScanRow for a single-level Array(String) and a *[]string destination: make the slice at exact length and read each value from the String column directly. Other types and destinations use the old path; the start/end offset lookup moves into a shared helper.

## Impact

64 rows of 100 elements: ~9110 -> ~828 ns/op (about 11x), 11416 -> 2592 B/op, 602 -> 101 allocs/op. TestArrayStringScanRow checks the fast path matches the reflection path, including empty rows; lib/column and Array/String tests pass against 26.9.
