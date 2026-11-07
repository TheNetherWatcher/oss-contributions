# Report redundant internal modifier on constructors of internal classes
detekt/detekt · https://github.com/detekt/detekt/pull/9789 · rule false-negative fix · merged 2026-10-16 (opened 2026-10-09)

## What we did
`RedundantVisibilityModifier` now flags an `internal` modifier on a primary or secondary constructor when the containing class is itself `internal`, since the constructor can't be seen outside the module anyway (`internal class Foo internal constructor()` becomes `internal class Foo()`). We also removed the one newly flagged `internal constructor` in `FullQualifiedNameGuesser` so detekt's own self-analysis stays green.

## How we caught it
Filed by someone else: maintainer BraisGabin opened issue #9780 (false negative, no report on `internal class ... internal constructor(...)`). We picked it up two days later.

## Why this fix
The check extends the rule's existing logic for internal declarations. Deliberate exclusions: constructors annotated with `@PublishedApi` (which requires explicit `internal`), and `internal` constructors of public classes, including public classes nested in an internal one, to stay consistent with the rule not reporting internal members of internal classes. Behaviour for private/local classes is unchanged and now has a test. We initially also special-cased sealed classes, but a review-round check showed an internal constructor is not allowed on a sealed class, so that test and check were dead code and we dropped both. Reviewer schalkms asked to revert the reformatting in `FullQualifiedNameGuesser`; we explained that removing the modifier lets the signature fit in 120 chars and ktlint's `ClassSignature` rule then requires one line, so keeping the multi-line form fails `detektMain`. Verified with the rule's spec tests, `:detekt-psi-utils:test` and detekt self-analysis.

## Outcome
Approved by schalkms and merged. A Windows CI failure was judged a flaky JaCoCo file lock. Codecov noted one uncovered line. No measured impact beyond the new rule coverage.
