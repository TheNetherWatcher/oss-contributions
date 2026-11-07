# Pre-compute @modify headers and cookies at endpoint build time
wemake-services/django-modern-rest · https://github.com/wemake-services/django-modern-rest/pull/1467 · performance · closed-unmerged · opened 2026-09-12, closed 2026-09-12

## What we did
`ResponseModification.build_headers()` and `.actionable_cookies()` redid the same filtering and mapping on every request. We moved that work into `ResponseModification.__post_init__`, so it runs once when the endpoint is defined. `build_headers()` now merges the per-request `Content-Type` with a cached static header dict. `actionable_cookies()` returns the cached mapping. `StreamResponseModification.__post_init__` now calls the parent so streaming responses get the same caching. We added a CHANGELOG entry and a regression test. The public API is unchanged.

## How we caught it
The maintainer (sobolevn) filed issue #1456, calling it "a very important hot-path optimization". Headers and cookies were rebuilt for each response even though the result depends only on the endpoint's static `@modify(...)` config. The issue proposed computing them once at import time. This was not self-sourced.

## Why this fix
Only `Content-Type` varies per request, because it comes from content negotiation. So we cached everything else and merged `Content-Type` at request time. Doing the work in `__post_init__` on the frozen dataclass keeps it at build time. In the streaming subclass we used explicit-argument `super(...)`, because zero-argument `super()` breaks under `@dataclass(slots=True)`. The regression test spies on `__post_init__`. It shows the computation runs once per endpoint however many requests are handled, and that the cached mapping is reused by identity. We did not record any benchmark numbers. The PR body reports lint and mypy clean, and a full unit run of 3366 passed, 11 skipped, 0 failed.

## Outcome
sobolevn closed the PR the same day without comment and it was not merged. The reason is not recorded.
