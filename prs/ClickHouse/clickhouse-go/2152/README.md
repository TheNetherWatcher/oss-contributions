# perf(column): scan Array(String) into []string without reflection
ClickHouse/clickhouse-go · https://github.com/ClickHouse/clickhouse-go/pull/2152 · performance · open · opened 2026-11-21

## What we did
Array.ScanRow went through scanSlice per element (boxing into any, reflect.ValueOf, reflect.New, setJSONFieldValue, reflect.Append), the main cost of scanning Array(String) into []string. Adds a fast path in ScanRow for a single-level Array(String) and a *[]string destination: make the slice at exact length and read each value from the String column directly. Other types and destinations use the old path; the start/end offset lookup moves into a shared helper.

## How we caught it
Taken from a community performance issue (#1747) about scanning large arrays being very expensive.

## Why this fix
Restricting the fast path to one common shape keeps every other array type on the existing code.

## Results
64 rows of 100 elements: ~9110 -> ~828 ns/op (about 11x), 11416 -> 2592 B/op, 602 -> 101 allocs/op. TestArrayStringScanRow checks the fast path matches the reflection path, including empty rows; lib/column and Array/String tests pass against 26.9.

## Outcome
Open, awaiting review.
