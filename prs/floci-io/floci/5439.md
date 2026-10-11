# fix(ec2): reject subnet IPv4 prefixes outside /16 to /28

- **Repo:** floci-io/floci (30910★)
- **PR:** https://github.com/floci-io/floci/pull/5439
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-11
- **Closed/merged:** 2026-10-12
- **Issue:** -
- **Diff:** +65 -4 in 2 files
- **Languages:** Java

## What

CreateSubnet accepted IPv4 prefixes outside /16-/28 that AWS rejects.

## How

Ec2Service.CreateSubnet now rejects them with InvalidSubnet.Range (HTTP 400); IPv6-only and malformed CIDRs left to existing handling; unit tests.
