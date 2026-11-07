# s3api: validate ListObjectVersions max-keys and honor max-keys=0
seaweedfs/seaweedfs · https://github.com/seaweedfs/seaweedfs/pull/11703 · bug fix · merged · 2026-10-10

## What we did
ListObjectVersions now parses `max-keys` with the same `parseMaxKeys` helper as ListObjects V1/V2. Invalid values (negative, non-numeric) return `400 InvalidArgument`, values above 1000 are capped at 1000, and `max-keys=0` returns an empty, non-truncated page instead of up to 1000 entries. The internal `listObjectVersions` also returns early for `maxKeys <= 0`, before scanning the bucket.

## How we caught it
Self-sourced; no linked issue. This is a follow-up stacked on our PR #11702, which introduced `parseMaxKeys` for ListObjects. Comparing the versions handler with it showed it still used `strconv.Atoi` and silently fell back to 1000 for anything that was not a positive integer. The PR body also notes a latent bug: with `maxKeys=0`, `truncateAndSetMarkers` skipped truncation and returned the whole list with `IsTruncated=true`; the handler only hid it by never passing 0.

## Why this fix
Reusing the shared helper makes all list endpoints agree with AWS S3 and with SeaweedFS's own ListObjects, rather than patching one more ad-hoc parser. The early return fixes the underlying function so it is correct on its own, not only because of the caller. A new test, `TestListObjectVersionsMaxKeysZero`, checks the empty non-truncated result and that markers and delimiter are echoed back; parsing cases are covered by `TestMaxKeysParameterValidation` from #11702. `go test ./weed/s3api/...` passed per the PR. The only review feedback on record was automated (a CodeQL integer-conversion warning on the shared helper's bounds, plus bot reviews); no human maintainer comments were recorded.

## Outcome
Merged about seven hours after opening (2026-10-10). No measured impact beyond the tests.
