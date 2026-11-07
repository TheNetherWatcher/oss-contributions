# Cache negotiation header_value -> parser/renderer class resolution

- **Repo:** wemake-services/django-modern-rest (1525★)
- **PR:** https://github.com/wemake-services/django-modern-rest/pull/1470
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** wemake-services/django-modern-rest#1455
- **Diff:** +280 -8 in 3 files
- **Languages:** Python

## What

Repeated requests with the same Content-Type/Accept header re-ran O(n) negotiation each time.

## How

Adds bounded per-endpoint cache (respecting DMR_MAX_CACHE_SIZE) in RequestNegotiator and ResponseNegotiator for header value resolution; no public API change; tests for isolation and bounded growth.
