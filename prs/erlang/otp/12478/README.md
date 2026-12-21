# asn1: Fix decoding of binary encoded REALs
erlang/otp · https://github.com/erlang/otp/pull/12478 · bug · open · opened 2026-12-21

## What we did
The ASN.1 decoder ignored the scaling factor in binary encoded REALs, so some values were silently decoded wrong, and it rejected bases 8 and 16. It now applies the scaling factor, accepts all three bases, and counts the length octet of long exponents, which used to make decoding fail.

## How we caught it
Open issue labelled help wanted. The long-exponent bug turned up while testing the fix.

## Why this fix
X.690 8.5.7 allows these forms in BER. Results stay base 2 tuples, so existing results are unchanged.

## Results
New test fails before the fix and passes after. Full asn1 suite passes: 141 ok, 0 failed.

## Outcome
Open, awaiting review.
