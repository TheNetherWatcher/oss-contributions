# s3api: accept max-keys up to 2147483647 and cap list pages at 1000
seaweedfs/seaweedfs · https://github.com/seaweedfs/seaweedfs/pull/11702 · bug fix · merged · 2026-10-10

## What we did
We added a small `parseMaxKeys` helper used by both ListObjects V1 and V2. An empty value gives the default of 1000. Any integer from 0 to 2147483647 is accepted and clamped to the 1000 page limit. Negative, out-of-range or non-numeric values return `ErrInvalidMaxKeys`. Clients that ask for large pages (e.g. `max-keys=100000`) no longer get a 400, and V2 no longer returns more than 1000 keys per page.

## How we caught it
No linked issue. Not recorded; from the PR text, the cause was the parsing code itself. V1 parsed `max-keys` with a 16-bit `ParseInt`, so values above 32767 failed. V2 used a 16-bit `ParseUint`, so values above 65535 failed. Both contradicted the error message, which says the range is 0 to 2147483647, and AWS behavior.

## Why this fix
The root cause was the narrow integer width, so we fixed the parsing instead of just raising the cap. Clamping to 1000 matches AWS page limits and what SeaweedFS already does for ListObjectVersions. Function signatures and the downstream `int16`/`uint16` types stay as they were, because the clamped value always fits. That kept the change small. CodeQL flagged the integer conversions to `uint16` and `int16`. The tests extend `TestMaxKeysParameterValidation` with invalid values (`-1`, `2147483648`, `1.5`, `" 10"`) and accepted ones (`0`, `999`, `1000`, `1001`, `32768`, `65536`, `2147483647`), checking error code and page size for V1 and V2. `go test ./weed/s3api/...` passed.

## Outcome
Merged the same day it was opened. Devin Review reported no issues. No human review comments are recorded.
