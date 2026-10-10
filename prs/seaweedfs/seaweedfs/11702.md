# s3api: accept max-keys up to 2147483647 and cap list pages at 1000

- **Repo:** seaweedfs/seaweedfs (35949★)
- **PR:** https://github.com/seaweedfs/seaweedfs/pull/11702
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-10
- **Issue:** -
- **Diff:** +63 -27 in 2 files
- **Languages:** Go

## What

S3 ListObjects V1/V2 rejected max-keys above 32767/65535 with 400, unlike AWS; V2 also never capped page size.

## How

Adds parseMaxKeys helper used by both V1 and V2 arg parsers: accepts 0..2147483647, clamps to 1000, rejects negative/out-of-range/non-numeric; extends tests.
