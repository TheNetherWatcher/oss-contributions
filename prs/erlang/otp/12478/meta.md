# asn1: Fix decoding of binary encoded REALs

- **Repo:** erlang/otp (12351★)
- **PR:** https://github.com/erlang/otp/pull/12478
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-21
- **Closed/merged:** -
- **Issue:** erlang/otp#11857
- **Diff:** +60 -9 in 2 files
- **Languages:** Erlang

## What

The ASN.1 decoder ignored the scaling factor in binary encoded REALs, so some values were silently decoded wrong, and it rejected bases 8 and 16.

## How

It now applies the scaling factor, accepts all three bases, and counts the length octet of long exponents, which used to make decoding fail.

## Impact

New test fails before the fix and passes after. Full asn1 suite passes: 141 ok, 0 failed.
