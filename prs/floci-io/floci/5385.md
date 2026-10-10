# fix(ec2): allocate endpoint IPv4 addresses within the subnet prefix

- **Repo:** floci-io/floci (30910★)
- **PR:** https://github.com/floci-io/floci/pull/5385
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-11
- **Issue:** floci-io/floci#5384
- **Diff:** +394 -20 in 2 files
- **Languages:** Java

## What

VPC interface endpoint addresses ignored subnet prefix length, causing duplicates or addresses outside small subnets.

## How

Derives addresses from parsed subnet network/prefix using AWS-allowed offsets, reserves pinned addresses, avoids addresses held by ENIs/instances/NAT gateways, and refuses with InsufficientFreeAddressesInSubnet when full; /24+ addresses unchanged.
