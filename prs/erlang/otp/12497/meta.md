# asn1: Fix PER extension additions that follow a group

- **Repo:** erlang/otp (12346★)
- **PR:** https://github.com/erlang/otp/pull/12497
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** #12496
- **Diff:** +119 -50 in 5 files
- **Languages:** Erlang

## What

The ASN.1 PER encoder wrote the wrong value for an extension addition that follows an extension addition group. With maps the generated code could fail to compile.

## How

The encoder uses each component's real position in the record instead of renumbering around groups.

## Impact

Round trips checked for PER and UPER with records and maps. New tests fail before and pass after. asn1 suite: 102 of 103 passed; the other timed out under load and passes alone.
