# fix(ec2): reject reserved IPv4 ranges for VPC CIDR blocks

- **Repo:** floci-io/floci (30910★)
- **PR:** https://github.com/floci-io/floci/pull/5559
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-13
- **Closed/merged:** 2026-10-13
- **Issue:** floci-io/floci#5558
- **Diff:** +117 -0 in 3 files
- **Languages:** Java

## What

CreateVpc and AssociateVpcCidrBlock accepted reserved ranges (0.0.0.0/8, 127.0.0.0/8, 169.254.0.0/16, 224.0.0.0/4).

## How

Ec2Service refuses them with InvalidVpc.Range (HTTP 400) after the prefix-length check; unit and integration tests added.
