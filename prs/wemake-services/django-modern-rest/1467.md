# Pre-compute @modify headers and cookies at endpoint build time

- **Repo:** wemake-services/django-modern-rest (1525★)
- **PR:** https://github.com/wemake-services/django-modern-rest/pull/1467
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** wemake-services/django-modern-rest#1456
- **Diff:** +107 -14 in 4 files
- **Languages:** Python

## What

@modify header and cookie handling recomputed the same filtering/mapping on every request.

## How

Precomputes actionable cookies and the header-name->value map (all but Content-Type) once in ResponseModification.__post_init__ at endpoint build time; per-request code only adds Content-Type. Touches dmr/metadata.py and streaming metadata. Closed without merge.
