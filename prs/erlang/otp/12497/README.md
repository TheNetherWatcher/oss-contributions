# asn1: Fix PER extension additions that follow a group
erlang/otp · https://github.com/erlang/otp/pull/12497 · bug · open · opened 2026-12-24

## What we did
The ASN.1 PER encoder wrote the wrong value for an extension addition that follows an extension addition group. With maps the generated code could fail to compile. The encoder uses each component's real position in the record instead of renumbering around groups.

## How we caught it
Found by reading the source and reproducing it; no existing report found.

## Why this fix
Using real positions removes the renumbering that caused the bug. Encodings of types without groups are unchanged.

## Results
Round trips checked for PER and UPER with records and maps. New tests fail before and pass after. asn1 suite: 102 of 103 passed; the other timed out under load and passes alone.

## Outcome
Open, awaiting review.
