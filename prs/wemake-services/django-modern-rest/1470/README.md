# Cache negotiation header_value -> parser/renderer class resolution

wemake-services/django-modern-rest · https://github.com/wemake-services/django-modern-rest/pull/1470 · performance · closed, not merged · 2026-09-12

## What we did
We added bounded per-endpoint caches to content negotiation in `dmr/negotiation.py`:
- `RequestNegotiator` caches wildcard `Content-Type` to parser results. Exact matches are already O(1) dict lookups, so they are not cached.
- `ResponseNegotiator` caches `Accept` header value to renderer, with separate caches for the normal and non-streaming renderers.

Caches stop growing at `DMR_MAX_CACHE_SIZE`, and later values are still resolved correctly by the full algorithm. We added a new test file (`test_negotiation_caching.py`) and a CHANGELOG entry. There are no public API changes.

## How we caught it
Not self-sourced. The maintainer (sobolevn) filed issue #1455. He said most clients send the same `Content-Type` and `Accept` on nearly every request, so the result can be cached instead of recomputed. He asked us to avoid API changes.

## Why this fix
We followed the issue: a `header_value -> class` cache with no API change. We keyed the cache per endpoint instance rather than globally, so endpoints with different parsers or renderers cannot share results. We capped the size to avoid unbounded memory growth. The PR said `just lint`, `just unit` (100% coverage) and `mypy` passed. No benchmark was recorded, so there is no measured speedup. The O(1) lookup claim is reasoning from the diff only.

## Outcome
Closed without merge on 2026-09-12, about an hour after opening. sobolevn's only review comment was "Closing as low quality." He gave no further detail, so the specific reasons are not recorded.
