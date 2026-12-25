# fix(audit): read each metadata file once per run

- **Repo:** runkids/skillshare (3832★)
- **PR:** https://github.com/runkids/skillshare/pull/2098
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-25
- **Issue:** #2008
- **Diff:** +172 -32 in 8 files
- **Languages:** Go

## What

An audit read the same metadata file again for every skill.

## How

Reads each metadata file once per audit run and shares it.

## Impact

800 skills: 0.72-0.77 s to 0.08-0.09 s. Identical JSON output.
