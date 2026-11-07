# fix(analyzer): exclude isolated modules from coupling averages
ludo-technologies/pyscn · https://github.com/ludo-technologies/pyscn/pull/854 · bug fix · merged 2026-10-29 (opened 2026-10-16)

## What we did
Modules with no in-project imports and no importers (Ca + Ce = 0) have undefined instability, but it defaulted to 0, giving Distance 1. Those modules were averaged into main-sequence deviation and average instability, marked high risk, and listed as refactoring candidates, so a fully decoupled package scored worse than an import chain. We now treat instability and distance as undefined for them: they are left out of the averages (both 0 if everything is isolated), always get low risk so they no longer inflate `HighRiskModules`, skip the distance term in refactoring priorities, and the instability variance uses the same coupled set. Docs were updated.

## How we caught it
Issue #850 was filed by maintainer DaisukeYoda from a scoring-integrity audit, with a repro and evidence from real repos. We implemented the approach it proposed.

## Why this fix
The root cause is a default-to-zero for an undefined value, so excluding isolated modules fixes the metric rather than patching the penalty. Abstractness, fan-in/out and dependency ratio are unchanged, and modules with Ca > 0, Ce = 0 and no classes are left alone as the issue scoped out. One test fixture had Ca = Ce = 0, so we gave it `AfferentCoupling: 3` to keep covering the genuine high-risk path. We added tests for an all-isolated graph and a mixed graph, and ran `make test` and `make lint`. Re-running the issue's repro before and after: MSD 1.0 to 0, dependency score 80 to 100, health 97 to 100, high-risk modules 5 to 0.

## Outcome
Approved by DaisukeYoda and merged about two weeks after opening.
