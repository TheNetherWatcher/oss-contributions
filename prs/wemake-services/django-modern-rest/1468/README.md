# Make OpenAPI bool fields default to None instead of False
django-modern-rest · https://github.com/wemake-services/django-modern-rest/pull/1468 · enhancement · closed, unmerged · 2026-09-12

## What we did
We changed five `bool = False` fields in the OpenAPI objects to `bool | None = None`. They are `Parameter.deprecated`, `Parameter.required`, `Operation.deprecated`, `XML.attribute` and `XML.wrapped`. The schema dump already ignores `None`, so generated documents no longer carry the redundant `"deprecated": false` and similar keys. We updated the generators and the schema loader to pass `None` instead of `False`. We regenerated the affected snapshots, which only lose those default keys, and added a changelog entry.

## How we caught it
Not self-sourced. Maintainer sobolevn filed #1437. He noted that `deprecated: False` was now dumped everywhere and asked for the type change plus snapshot updates. Another contributor, max0nT, had said "Let me do it" on the issue, and sobolevn replied "Please, go ahead!". We opened this PR afterwards.

## Why this fix
The issue prescribed the approach, and it removes the noise at the source instead of filtering at dump time. In the PR, the snapshot diffs were reviewed by hand to confirm that only default-false keys disappeared. CodSpeed reported no performance change. Sobolevn left one inline nit on `endpoint.py`: fold the `or None` into the same parenthesised expression.

## Outcome
Closed unmerged on 2026-09-15. The only review was sobolevn's inline nit; no explicit closing reason is recorded. The issue had an earlier claimant.
