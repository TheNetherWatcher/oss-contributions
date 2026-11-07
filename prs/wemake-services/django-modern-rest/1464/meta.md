# Support customizing operation_id generation

- **Repo:** wemake-services/django-modern-rest (1525★)
- **PR:** https://github.com/wemake-services/django-modern-rest/pull/1464
- **Type:** feature
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** wemake-services/django-modern-rest#1461
- **Diff:** +118 -1 in 4 files
- **Languages:** Python

## What

Lets users customize how OpenAPI operationId values are generated.

## How

Adds optional OpenAPIConfig.operation_id_generator callback (path, suffix, metadata, serializer) used by OperationIdGenerator when no explicit operation_id is set; default behavior unchanged; tests added.
