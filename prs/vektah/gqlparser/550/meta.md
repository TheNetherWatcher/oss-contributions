# validator: sort rules once instead of after every append

- **Repo:** vektah/gqlparser (1.6k★)
- **PR:** https://github.com/vektah/gqlparser/pull/550
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-10
- **Closed/merged:** 2026-12-10
- **Issue:** -
- **Diff:** +4 -4 in 1 file
- **Languages:** Go

## What

ValidateWithRules and ValidateWithRulesWithSources called sort.Sort inside the loop that builds the rule slice, so every validation sorted the ~27 default rules once per append.

## How

Moved the sort after the loop; same deterministic order, one sort.

## Impact

BenchmarkParseAndValidateQuery (parse+validate), benchstat n=10, M4 Pro: small 9.57->5.32us (-44%), deep -40%, fragments -26%, introspection -22%, geomean -34%; 26 fewer allocs/op.
