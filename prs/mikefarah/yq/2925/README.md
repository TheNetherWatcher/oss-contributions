# fix(hcl): encode hex, octal and underscored numbers correctly
mikefarah/yq · https://github.com/mikefarah/yq/pull/2925 · bug fix · open · 2026-10-17

## What we did
The HCL encoder silently turned `0x1F`, `0o17` and `1_000` into `0`, `0` and `1`. Integers now go through the existing `parseInt64`, and floats strip underscores and use `strconv.ParseFloat`. The output is now 31, 15 and 1000.

## How we caught it
Self-sourced. We filed issue #2924 ourselves with a repro (`yq -o hcl` on a small YAML file). We found it by reading `nodeToCtyValue` in `pkg/yqlib/encoder_hcl.go`. `yq -o json` already gave the right values for the same input.

## Why this fix
The root cause was `fmt.Sscanf("%d")`. It stops at the first non-digit and returns no error, so the value was corrupted silently. We reused `parseInt64` from `lib.go` instead of writing new parsing, because it already handles these forms and the JSON encoder agrees with it. We added an encode test (YAML to HCL) covering hex, octal, underscored and negative-hex integers plus an underscored float. It fails without the fix and passes with it. `TestJSONScenarios` also fails on a clean master checkout, so it is unrelated. The PR carries the repo's AI-agent disclosure.

## Outcome
Open. Copilot could not review it because of a quota limit. No maintainer response is recorded.
