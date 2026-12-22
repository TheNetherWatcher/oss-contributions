# fix(auditlog): attach a rule's error log once instead of per match
corazawaf/coraza · https://github.com/corazawaf/coraza/pull/1893 · performance · closed-unmerged · opened 2026-12-05

## What we did
Attach ErrorLog() to the rule's first message only and call it once per rule.

## How we caught it
Found by reading the audit log path for issue #1892 and benchmarking one rule with many matching args.

## Why this fix
ErrorLog() already lists every match, so one copy loses nothing; H-without-K output is unchanged.

## Results
Throwaway benchmark with benchstat -count=5 on M4 Pro; new test fails on main with 3 copies; mage test passes.

## Outcome
Closed without merging on 2026-12-21.
