# Reject VPC IPv4 prefixes outside /16 to /28 (CreateVpc, AssociateVpcCidrBlock)
floci-io/floci · https://github.com/floci-io/floci/pull/5495 · bug fix (AWS compatibility) · merged · opened 2026-10-12

## What we did
`CreateVpc` and `AssociateVpcCidrBlock` accepted any IPv4 prefix, so the emulator would create a /8 VPC or add a /29 secondary block, both of which AWS refuses. Both calls now fail with `InvalidVpc.Range` (HTTP 400) for anything outside /16 to /28. Requests with no IPv4 CIDR, or a malformed one, still go to the existing handling.

## How we caught it
This was a follow-up to the review of our earlier PR #5439, which added the same limit for subnets. Subnets were checked but VPC blocks were not. The PR cites the VPC User Guide wording: "The allowed block size is between a /28 netmask and /16 netmask."

## Why this fix
We renamed the subnet-only check to a shared `rejectOutOfRangePrefix(cidr, errorCode)`. Subnets keep `InvalidSubnet.Range` and VPCs get `InvalidVpc.Range`, so the rule lives in one place and uses the existing CIDR parser.

Some existing tests relied on states that are now invalid. An EKS test created a `0.0.0.0/0` VPC to overlap the default service CIDRs. Two subnet tests from #5439 created a /8 VPC. These now create a valid /16 and widen it directly in the VPC store, the way other tests seed state. New unit tests in `Ec2ServiceTest` cover rejected and boundary prefixes for both calls. The author ran `Ec2ServiceTest`, `EksServiceTest`, `Ec2QueryHandlerTest` and the CloudFormation provisioner tests. No integration test was added.

## Outcome
Merged. The maintainer first asked for a rebase and VPC seeding, because #5439 landed after this branched and its new tests conflicted semantically with the stricter check. After we did that, he approved and said the shared helper reads well.
