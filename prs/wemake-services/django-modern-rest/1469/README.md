# Support customizable schema generation parameters for pydantic and msgspec plugins
wemake-services/django-modern-rest · [PR #1469](https://github.com/wemake-services/django-modern-rest/pull/1469) · feature · closed, unmerged · opened 2026-09-12

## What we did
We made schema generation customizable in both plugins by subclassing. `PydanticSchemaGenerator` gained overridable `schema_generator` and `union_format` attributes, passed to `TypeAdapter.json_schema`. `MsgspecSchemaGenerator` gained an overridable `schema_hook`, passed to `msgspec.json.schema`. Defaults keep today's behavior. We added a docs section with runnable examples, tests for both plugins and a changelog entry. The diff is 227 additions and 1 deletion.

## How we caught it
The maintainer (sobolevn) filed issue #1462, "Support better schema generation parameters". It notes that these options are not passed through. It asks for an easy way to customize each plugin, with a different API per library, plus docs. Another contributor (hxxxi-malog) had asked to take the issue and sobolevn said "go ahead". Our PR came later, on the same day we opened it.

## Why this fix
The design followed the issue: use each library's own parameters and keep defaults unchanged. Per the PR, lint, mypy, the unit suite with 100% coverage, and a warnings-as-errors docs build were all green. CodSpeed reported no performance change.

## Outcome
Closed without merging. sobolevn left one inline comment on the msgspec example, linking msgspec's `_json_schema.py`. His review said "This is also incorrect :( Please, stop." The details of what was wrong are not recorded beyond that link. From the link, the msgspec hook example likely did not match how msgspec calls `schema_hook`. That is our inference.
