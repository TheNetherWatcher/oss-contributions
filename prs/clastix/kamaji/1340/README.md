# feat(certs): graceful ServiceAccount key rotation

clastix/kamaji · https://github.com/clastix/kamaji/pull/1340 · feature · open (draft for design discussion) · 2026-10-09

## What we did
Rotating `<tcp>-sa-certificate` replaced the signing and verification key at once, so every projected token in the tenant was refused until kubelet refreshed it. We made the existing `certs.kamaji.clastix.io/rotate` annotation graceful for the ServiceAccount key pair:
- `sa.key` holds only the new private key.
- `sa.pub` holds the new public key followed by the previous one.
- Only the immediately previous key is kept.
- A new `certs.kamaji.clastix.io/prune-previous-key` annotation drops the old key when the operator decides.
- Deleting the Secret remains a hard rotation, for compromised keys.

There are no API, flag or volume changes. Docs are in `certs-lifecycle.md`.

## How we caught it
Issue by someone else: #1325, filed by letstradewithsumit-cpu. They reported that a hard rotation took out CoreDNS and the konnectivity agents for 26 minutes, and that `extraArgs` couldn't work around it because Kamaji strips the two service-account key flags. We first posted the design as an issue comment, then implemented it.

## Why this fix
kube-apiserver reads every PEM block in `--service-account-key-file` and publishes all of them in `/openid/v1/jwks`, so bundling keys in `sa.pub` needs no controller-flag changes. The first block is still the signing key, so existing key-pair validation and existing Secrets keep working. A separate prune annotation exists because the issue shows different deadlines: about 1h for API-server tokens, longer for external JWKS consumers. Unit tests cover the key bundling (parsed with `keyutil.ParsePublicKeysPEM`, the parser kube-apiserver uses) and pruning through `mutate`.

Stated limitations:
- During a rollout, a token minted by an updated replica can be rejected by a replica not yet restarted. A staged "next key" flow could be a follow-up.
- The change has not been exercised on a real cluster or e2e.
- The `rotate` annotation on this Secret changes from hard to graceful, which is a behaviour change.

## Outcome
Open. Maintainer prometherion replied that he would think about it and welcomed feedback from other adopters. There is no formal review yet. The Netlify docs preview failed, and the cause is not recorded.
