# transport: decrypt each packet chunk in one crypt() call
libssh2/libssh2 · https://github.com/libssh2/libssh2/pull/2761 · performance · open · opened 2026-12-11

## What we did
transport_decrypt() called crypt() once per 16-byte block, about 2,000 calls per 32 KB packet. Pass the whole chunk in one crypt() call (the first call that reads the packet length is unchanged). OpenSSL and the mbedTLS GCM path decrypt in place; wincng loops over counter blocks in CTR mode; libgcrypt already accepted any length.

## How we caught it
Reported as issue #2734 (per-block crypt() overhead); fixed here. wincng change could not be built locally and Docker tests did not run, so CI check was requested.

## Why this fix
One call per chunk removes per-call overhead without changing the protocol or the packet-length read.

## Results
1 GiB download from local OpenSSH 10.3, median of 5, M4 Pro: aes256-gcm SCP 548 -> 1665 MB/s, SFTP 525 -> 1424 MB/s, client CPU 2.7-3.1x lower; CTR/CBC throughput flat (sshd-bound) with 1.7-1.9x less CPU. SHA-256 of every download matched across OpenSSL, libgcrypt, mbedTLS; tampered GCM data still rejected.

## Outcome
Open, awaiting review.
