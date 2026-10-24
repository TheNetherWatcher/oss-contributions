# Reuse LocationPermissionsHelper for the location-off dialog in ContributionController

- **Repo:** commons-app/apps-android-commons (1194★)
- **PR:** https://github.com/commons-app/apps-android-commons/pull/7160
- **Type:** refactor
- **Status:** merged
- **Opened:** 2026-10-24
- **Closed/merged:** 2026-11-02
- **Issue:** commons-app/apps-android-commons#7102
- **Diff:** +11 -41 in 3 files
- **Languages:** Kotlin

## What

ContributionController duplicated the 'turn location on' dialog already in LocationPermissionsHelper.

## How

showLocationOffDialog() gains optional toastTextResource and onCancel params; ContributionController calls it and drops its private copy, TODO and detekt baseline entry; other callers unchanged.
