# feat(certs): graceful ServiceAccount key rotation

- **Repo:** clastix/kamaji (2076★)
- **PR:** https://github.com/clastix/kamaji/pull/1340
- **Type:** feature
- **Status:** open
- **Opened:** 2026-10-09
- **Closed/merged:** -
- **Issue:** clastix/kamaji#1325
- **Diff:** +216 -1 in 4 files
- **Languages:** Go,Markdown

## What

Makes the certs rotate annotation graceful for the ServiceAccount key pair so tenant tokens are not all refused during rotation.

## How

On rotation generates a new key pair: sa.key holds only the new private key, sa.pub holds new public key followed by the previous one; changes in sa_certificate.go, certs_rotation.go, tests and docs.
