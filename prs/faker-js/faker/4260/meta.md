# refactor(module): reuse one Faker instance per FakerCore in standalone functions

- **Repo:** faker-js/faker (15544★)
- **PR:** https://github.com/faker-js/faker/pull/4260
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-11-06
- **Closed/merged:** 2026-11-06
- **Issue:** -
- **Diff:** +123 -35 in 19 files
- **Languages:** TypeScript

## What

Standalone fake* functions built a new Faker per call, making module methods ~10-40x slower than 10.6.0. PR closed without merging.

## How

Adds internal getFakerForCore keeping one Faker per FakerCore in a WeakMap, used in 17 standalone functions; output unchanged across 78 locales.

## Impact

e.g. person.lastName() 19.91 us -> 0.53 us; company.name() 59.47 us -> 1.84 us per call
