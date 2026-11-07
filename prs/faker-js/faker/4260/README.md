# Cache the Faker instance used by standalone fake functions
faker-js/faker · https://github.com/faker-js/faker/pull/4260 · performance / refactor (title not recorded here; our notes say it was `refactor(module)` because perf is not an allowed type) · closed, not merged · 2026-11-06

## What we did
Added an internal `getFakerForCore(fakerCore)` helper that caches one `Faker` per `FakerCore` in a `WeakMap`, and used it in 17 standalone functions (`fakePersonLastName`, `fakeLocationCity`, `fakeCompanyName` and similar) instead of building a new `Faker` on every call.

## How we caught it
Self-sourced, by benchmarking `next` against 10.6.0. Since #4033 (unreleased), each of those functions creates a full `Faker`, which sets up every module.

## Why this fix
The cached instance shares the core's randomizer, locale and config, so output is unchanged. No snapshots changed, and seeded output matched `next` across all 78 locales (20 methods, 60 draws each). A cache keyed by core was the smallest change and added no new import edges. We checked it did not conflict with #4220. Per-call times (µs), 10.6.0 / next / this PR: `person.lastName()` 0.50 / 19.91 / 0.53, `company.name()` 1.92 / 59.47 / 1.84, `location.streetAddress()` 2.17 / 45.85 / 2.11.

## Outcome
Closed without merging on 2026-11-06. Maintainer ST-DDT thanked us and said the `fake` calls will be replaced with resolver functions before v11.0 (#3176), which makes this change obsolete.
