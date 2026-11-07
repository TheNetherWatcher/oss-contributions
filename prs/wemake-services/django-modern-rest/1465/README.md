# Support default values for TypeVar in controller type var inference
django-modern-rest · https://github.com/wemake-services/django-modern-rest/pull/1465 · feature/fix · closed, unmerged · 2026-09-12

## What we did
We made `TypeVarInference` in `dmr/types.py` honour PEP 696 `TypeVar(..., default=...)` values. If a type var is never bound, resolution now falls back to the declared default instead of raising `UnsolvableAnnotationsError`. We split the resolution loop into a `_resolve` helper and removed the old TODO about defaults. We added two tests and a changelog entry.

## How we caught it
Not self-sourced. Maintainer sobolevn filed #1452. It pointed at a `TODO` in `dmr/types.py` saying defaults were ignored. The issue offered two outcomes: support defaults, or just add tests and remove the TODO if they already worked.

## Why this fix
From the PR text, Python's own substitution already covers the common case where a type var is eventually subscripted. The gap was a generic base inherited without being subscripted at all. `__orig_bases__` doesn't list that base, so dmr's walk never saw a value. The fix therefore sits in dmr's resolution, where the unresolved type var is detected, and it uses `__default__` there. One test runs a full `Controller` chain, covering both "left unbound uses the default" and "explicit override wins". The other calls `infer_annotation` directly on an unparametrized base. The PR reports lint, mypy and the unit suite passing.

## Outcome
Closed unmerged by maintainer sobolevn on 2026-09-12 with the comment "Closing, there are many mistakes here." No detailed review feedback was left.
