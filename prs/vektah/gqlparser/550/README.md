# validator: sort rules once instead of after every append
vektah/gqlparser · https://github.com/vektah/gqlparser/pull/550 · performance · merged · opened 2026-12-10

## What we did
ValidateWithRules and ValidateWithRulesWithSources called sort.Sort inside the loop that builds the rule slice, so every validation sorted the ~27 default rules once per append. Moved the sort after the loop; same deterministic order, one sort.

## How we caught it
Self-sourced: read validator hot path and saw sort inside the append loop; confirmed with the repo's own benchmark. No existing issue/PR mentioned it.

## Why this fix
Smallest possible change; no behaviour change, so no new tests.

## Results
BenchmarkParseAndValidateQuery (parse+validate), benchstat n=10, M4 Pro: small 9.57->5.32us (-44%), deep -40%, fragments -26%, introspection -22%, geomean -34%; 26 fewer allocs/op.

## Outcome
Merged on 2026-12-10.
