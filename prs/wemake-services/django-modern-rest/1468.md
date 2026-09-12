# Allow bool fields in dmr.openapi.objects to accept None

- **Repo:** wemake-services/django-modern-rest (1525★)
- **PR:** https://github.com/wemake-services/django-modern-rest/pull/1468
- **Type:** other
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-15
- **Issue:** wemake-services/django-modern-rest#1437
- **Diff:** +137 -289 in 29 files
- **Languages:** Python

## What

Stops emitting redundant default "false" values (e.g. deprecated: false) in every generated OpenAPI document.

## How

Changes Parameter.deprecated/required, Operation.deprecated, XML.attribute/wrapped from bool=False to bool|None=None, relying on the dump already skipping None; regenerated snapshots across 29 files.
