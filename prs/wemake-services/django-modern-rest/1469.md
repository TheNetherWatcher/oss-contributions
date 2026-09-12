# Support customizable schema generation parameters for pydantic and msgspec plugins

- **Repo:** wemake-services/django-modern-rest (1525★)
- **PR:** https://github.com/wemake-services/django-modern-rest/pull/1469
- **Type:** feature
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** -
- **Diff:** +227 -1 in 8 files
- **Languages:** Python,reStructuredText

## What

Adds a way to customize schema generation parameters for pydantic and msgspec plugins. Closed unmerged.

## How

PydanticSchemaGenerator gets overridable schema_generator and union_format attributes passed to TypeAdapter.json_schema; MsgspecSchemaGenerator gets schema_hook passed to msgspec.json.schema; docs and examples added. Defaults keep existing behavior.
