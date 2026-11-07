# fix(ec2): reject subnet IPv4 prefixes outside /16 to /28
floci-io/floci · https://github.com/floci-io/floci/pull/5439 · bug fix · merged 2026-10-12 (opened 2026-10-11), released in 2.3.0

## What we did
`CreateSubnet` now rejects IPv4 prefixes outside /16 to /28 with `InvalidSubnet.Range` (HTTP 400), as AWS does. Before, floci would happily create a /8, /15, /29 or /30 subnet. IPv6-only subnets and malformed CIDRs are left to existing handling, and /16 and /28 still work.

## How we caught it
Follow-up from review of our earlier PR #5385 (endpoint address allocation), where we promised a separate PR. There is no separate issue; the limit comes from the VPC User Guide ("allowed block size is between a /28 netmask and /16 netmask") and the AWS error table.

## Why this fix
It is the narrowest place to enforce the AWS rule, at subnet creation, and it matches AWS's documented error code. Unit tests in `Ec2ServiceTest` cover rejected and boundary prefixes (no integration test was added). Maintainer pgermosen noticed that #5385's endpoint test creates a /30 through `createSubnet`, which this check would now reject, so we rebased and had that test insert the /30 directly into the subnet store, and reworded a comment to quote the guide's subnet sentence. We ran the EC2, EKS, CloudFormation and IPAM suites; the only failures were four ECR-backed CloudFormation tests that need Docker and fail the same on main.

## Outcome
Approved and merged. We said we would handle the analogous CreateVpc/AssociateVpcCidrBlock check separately.
