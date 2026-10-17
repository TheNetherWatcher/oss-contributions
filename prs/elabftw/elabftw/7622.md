# bug/minor: uploader: show the real error when a file is too big

- **Repo:** elabftw/elabftw (1480★)
- **PR:** https://github.com/elabftw/elabftw/pull/7622
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-17
- **Closed/merged:** 2026-10-20
- **Issue:** elabftw/elabftw#7610
- **Diff:** +3 -1 in 1 files
- **Languages:** TypeScript

## What

Oversized file upload showed 'Error with file: name: [undefined] undefined'.

## How

Dropzone error handler in uploader.ts no longer assumes errorMessage.code/message exist and shows the real error string.
