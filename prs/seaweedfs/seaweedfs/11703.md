# s3api: validate ListObjectVersions max-keys and honor max-keys=0

- **Repo:** seaweedfs/seaweedfs (35949★)
- **PR:** https://github.com/seaweedfs/seaweedfs/pull/11703
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-10
- **Issue:** -
- **Diff:** +88 -34 in 4 files
- **Languages:** Go

## What

ListObjectVersions treated max-keys=0 as 1000 and accepted negative/non-numeric values instead of returning 400, unlike AWS.

## How

Reuses the parseMaxKeys helper from #11702 to validate (400 InvalidArgument), honors max-keys=0 with an empty page, and fixes truncateAndSetMarkers for maxKeys=0.
