# fix(ec2): enforce VPC IPv4 CIDR block association restrictions

- **Repo:** floci-io/floci (30910★)
- **PR:** https://github.com/floci-io/floci/pull/5510
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-12
- **Closed/merged:** 2026-10-13
- **Issue:** -
- **Diff:** +183 -13 in 6 files
- **Languages:** Java

## What

AssociateVpcCidrBlock accepted any IPv4 block, unlike AWS which restricts by primary block range.

## How

Implements AWS's IPv4 CIDR association restriction table (RFC1918 ranges, 198.19.0.0/16, 172.31 rule) in Ec2Service with Cidr4 helper; unit and integration tests.
