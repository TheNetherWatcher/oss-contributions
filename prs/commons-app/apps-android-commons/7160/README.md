# Reuse LocationPermissionsHelper for the location-off dialog in ContributionController
commons-app/apps-android-commons · https://github.com/commons-app/apps-android-commons/pull/7160 · refactor / dedup · merged · opened 2026-10-24, merged 2026-11-02

## What we did
`ContributionController` had its own private copy of the "turn location on" dialog. We gave `LocationPermissionsHelper.showLocationOffDialog()` two optional parameters, a toast text resource (defaulting to the dialog text, as before) and an `onCancel` callback that runs after the toast. The controller now calls the helper and its private copy, the TODO, and the matching detekt baseline entry are removed.

## How we caught it
Issue #7102, filed by someone else, pointing at the TODO in `ContributionController` that referenced a review comment on an earlier PR (#5494): the helper had no way to run code on cancel, which is why the copy existed.

## Why this fix
Adding the callback removes the reason for the duplicate, rather than just keeping two copies in sync. Both new parameters have defaults, so the existing callers (Explore, Nearby, Location picker) need no changes. We ran the Kotlin compile, ktlint and detekt locally. A reviewer asked for a device test, so we ran the CI beta APK on an Android 14 emulator with location off: Cancel shows the toast then opens the camera, and Settings opens system location settings. We posted a screencast. A maintainer also asked whether we were assigned to the issue; we had missed the repo's assignment rule. We noted that PR #7099 touches the same TODO, so a small rebase might be needed. The failing `check-scope` job was the workflow's own crash, not our change.

## Outcome
Merged on 2026-11-02, about nine days after opening.
