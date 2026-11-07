# TOML local dates, times and date-times decode as timestamps
mikefarah/yq · https://github.com/mikefarah/yq/pull/2923 · bug fix · open (not merged as of last check) · opened ahead of 2026-10-19

The PR title was not recorded; the line above is a summary from the body and diff.

## What we did
Decoding TOML with a local date, local time or local date-time used to fail with `unsupported type`. These values now decode as `!!timestamp` nodes that keep the original text, with no timezone added. The TOML encoder writes `!!timestamp` values bare, so `yq -p toml -o toml` returns the input unchanged. Offset date-times are unchanged. YAML output gets an explicit `!!timestamp` tag for local times and date-times. JSON output is plain strings.

## How we caught it
Self-sourced. We filed issue #2922 ourselves, with a three-line TOML repro that failed with `unsupported type LocalTime`. The cause was that `decodeNode` only handled `toml.DateTime`.

## Why this fix
Our first version decoded local values as plain strings. The maintainer (mikefarah) said he was not happy with it because the values no longer roundtrip. He pointed out that the timestamp tag can be used without a specified timezone. We reworked it to keep the original text under `!!timestamp`, so nothing is invented and the output roundtrips. A local time with no date is not a valid YAML 1.1 timestamp. We tagged it anyway so it roundtrips, and we offered a plain string as the alternative if he prefers. Tests cover decoding of all three kinds and toml-to-toml roundtrips, including offset date-times, arrays, inline tables, and quoted date-like strings that must stay strings. A documented roundtrip scenario was added to `toml.md`. `TestJSONScenarios` also fails on a clean master checkout, so it is unrelated.

## Outcome
Open at last check. The maintainer's only recorded response is the roundtrip objection, and we have not seen a reply to the rework.
