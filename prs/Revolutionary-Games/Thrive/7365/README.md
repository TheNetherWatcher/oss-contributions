# Fix dividing cell not giving compounds to the copy before processes have run
Revolutionary-Games/Thrive · https://github.com/Revolutionary-Games/Thrive/pull/7365 · bug fix · merged 2026-10-16 · opened 2026-10-10

## What we did
When a microbe divides before the process system has run, nothing is marked useful in its compound bag. `Divide` copied that empty set to the daughter, so the daughter's bag rejected every compound while the parent still lost half. The daughter then spawned nearly empty and died. We added a `CompoundBag.AddCompound` overload that ignores usefulness but still respects physical capacity. `Divide` uses it when the parent has nothing set useful yet, checked with `HasAnyBeenSetUseful()`. Normal division is unchanged.

## How we caught it
Issue #7326, filed by maintainer hhyyrylainen, described the bug. It is easy to hit after #7262: with "always reset environment" on, leave the editor and the sister cell starts dying at once. The issue also proposed the fix, which was to allow adding any compound when the useful list is empty.

## Why this fix
The fix follows the issue's suggestion and reuses `HasAnyBeenSetUseful()`, the same check the absorption and venting systems use to detect that processes haven't run. The process system recalculates the daughter's useful compounds afterwards, so no permanent state is skewed. Opened as a draft because we had no Godot setup for gameplay testing. We verified the build with 0 warnings, 103/103 tests passed, and no formatting issues.

CodeRabbit flagged that compounds the daughter rejects are not returned to the parent. We replied that this code predates the PR and that the change only lets the daughter accept more, so we kept excess handling out of scope for a separate PR. The bot then withdrew the finding.

## Outcome
Merged six days after opening. dligr confirmed the fix works, and hhyyrylainen approved. He noted it extends the existing initial-compounds approach.
