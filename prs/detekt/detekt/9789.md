# Report redundant internal modifier on constructors of internal classes

- **Repo:** detekt/detekt (7106★)
- **PR:** https://github.com/detekt/detekt/pull/9789
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-16
- **Issue:** detekt/detekt#9780
- **Diff:** +156 -8 in 3 files
- **Languages:** Kotlin

## What

RedundantVisibilityModifier now reports a redundant internal modifier on constructors of internal classes.

## How

Extends RedundantVisibilityModifier rule, skipping sealed classes, @PublishedApi constructors and internal constructors of public classes; adds helper support in FullQualifiedNameGuesser and spec tests.
