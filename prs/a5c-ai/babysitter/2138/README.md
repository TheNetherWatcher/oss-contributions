# fix(hooks-adapter): do not crash when a handler exits before reading the event
a5c-ai/babysitter · https://github.com/a5c-ai/babysitter/pull/2138 · bug · open · opened 2027-01-01

## What we did
A hook handler that exited without reading its input crashed the whole hook process when the event was large. Ignore write errors that only mean the handler is gone, and report any other as a handler error.

## How we caught it
Filed issue, accepted by a maintainer.

## Why this fix
A maintainer asked to ignore only reader-gone errors instead of all of them.

## Results
The reproduction from the issue crashes the old code and passes now.

## Outcome
Open.
