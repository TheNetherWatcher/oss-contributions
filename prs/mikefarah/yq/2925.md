# fix(hcl): encode hex, octal and underscored numbers correctly

- **Repo:** mikefarah/yq (16231★)
- **PR:** https://github.com/mikefarah/yq/pull/2925
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-17
- **Closed/merged:** -
- **Issue:** mikefarah/yq#2924
- **Diff:** +36 -4 in 4 files
- **Languages:** Go

## What

HCL encoder turned hex, octal and underscored numbers into 0/1 silently.

## How

Integers parsed via existing parseInt64; floats strip underscores and use strconv.ParseFloat in encoder_hcl.go; encode test added.
