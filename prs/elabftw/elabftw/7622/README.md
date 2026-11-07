# Fix "[undefined] undefined" upload error message
elabftw/elabftw · https://github.com/elabftw/elabftw/pull/7622 · bug fix · merged · 2026-10-17 (merged 2026-10-20)

## What we did
Changed the uploader's Dropzone error handler so it uses the error as plain text when it is a string. It keeps the `[code] description` format for JSON errors. An oversized file now shows Dropzone's own message, for example "File is too big (12.34MiB). Max filesize: 2MiB."

## How we caught it
Issue #7610, filed by mextern. Uploading a file over the size limit showed `Error with file: <name>: [undefined] undefined`. It was reported on versions 5.6.12 and 6.0.7.

## Why this fix
The handler always read `errorMessage.code` and `errorMessage.description`. Those fields exist only for JSON errors from the server. Client-side validation (file too big) and non-JSON server responses (for example a proxy 413) give Dropzone a plain string, so both fields were undefined. The PR says we checked the Dropzone source and the formatting logic for both input types. We did not run the full app in a browser. No tests were added because the repo has no JS unit test setup for the uploader. The change is three lines in `src/ts/uploader.ts`.

## Outcome
Merged after three days. Maintainer NicolasCARPi approved with "Thank you, much better now!"
