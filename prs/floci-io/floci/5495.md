# fix(ec2): reject VPC IPv4 prefixes outside /16 to /28

- **Repo:** floci-io/floci (30910★)
- **PR:** https://github.com/floci-io/floci/pull/5495
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-12
- **Closed/merged:** 2026-10-12
- **Issue:** -
- **Diff:** +86 -15 in 3 files
- **Languages:** Java

## What

CreateVpc and AssociateVpcCidrBlock accepted IPv4 prefixes AWS refuses.

## How

Ec2Service now rejects VPC IPv4 CIDRs outside /16-/28 with InvalidVpc.Range for both calls; fixes an affected EKS test and adds EC2 tests.
