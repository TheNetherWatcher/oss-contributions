# Support default values for TypeVar in controller type var inference

- **Repo:** wemake-services/django-modern-rest (1525★)
- **PR:** https://github.com/wemake-services/django-modern-rest/pull/1465
- **Type:** feature
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** wemake-services/django-modern-rest#1452
- **Diff:** +61 -17 in 3 files
- **Languages:** Python

## What

Controller TypeVar inference ignored PEP 696 TypeVar defaults and raised UnsolvableAnnotationsError when a generic base was inherited unsubscripted. Closed unmerged.

## How

TypeVarInference._infer/_resolve in dmr/types.py now fall back to type_param.__default__ via has_default(); adds tests in test_reusable_generics.py.
