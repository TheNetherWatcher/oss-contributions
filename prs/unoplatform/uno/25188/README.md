# fix(shapes): Default Stretch to Fill for Ellipse/Rectangle subclasses
unoplatform/uno · https://github.com/unoplatform/uno/pull/25188 · bug fix · open · 2026-10-10

## What we did
A class deriving from `Ellipse` or `Rectangle` got `Stretch.None` as its default and rendered nothing. We changed the default-value lookup in `DependencyProperty.cs` to check the type hierarchy (`IsAssignableFrom`) instead of an exact type match. We added a unit test and runtime tests for derived shapes on both types. We also corrected a stale comment in `Shape.cs`.

## How we caught it
Issue #24978, filed by MartinZikmund. It notes that Uno's own `RemoteControlStatusView` derives from `Ellipse` and hits the bug.

## Why this fix
WinUI sets `Stretch.Fill` in the native `CEllipse` and `CRectangle` constructors, so every instance gets it. In Uno the Fill default depended on the exact type, so subclasses fell through to `None`. Matching on the hierarchy fixes the cause and keeps the Uno default identical to WinUI. Review feedback from morning4coffe-dev shaped the follow-up (we say we fixed both comments in 74abdf6):
- The test comment should say "not subclassable in WinUI", because only Rectangle is actually sealed there.
- The stale `Shape.cs` comment should be corrected.
- He asked for runtime-test evidence in CI. We couldn't run the Skia runtime tests locally because we have no Xcode, though the unit tests pass.

## Outcome
Open and unmerged. The CLA is signed. Copilot review was skipped for quota reasons. We are waiting on the CI runtime tests.
