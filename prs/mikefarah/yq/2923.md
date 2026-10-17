# fix(toml): decode local date, time and datetime values

- **Repo:** mikefarah/yq (16231★)
- **PR:** https://github.com/mikefarah/yq/pull/2923
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-17
- **Closed/merged:** -
- **Issue:** mikefarah/yq#2922
- **Diff:** +132 -1 in 4 files
- **Languages:** Go

## What

TOML local dates, times and date-times made the decoder fail with 'unsupported type'.

## How

Decoder maps them to !!timestamp nodes preserving original text without timezone; TOML encoder writes them bare so toml->toml roundtrips; YAML adds explicit tag where needed, JSON gives strings; tests and docs added.
