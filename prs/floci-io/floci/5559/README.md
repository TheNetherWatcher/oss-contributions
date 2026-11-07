# fix(ec2): reject reserved IPv4 ranges for VPC CIDR blocks
floci-io/floci · https://github.com/floci-io/floci/pull/5559 · bug fix · merged · 2026-10-13

## What we did
`CreateVpc` and `AssociateVpcCidrBlock` now refuse blocks that overlap `0.0.0.0/8`, `127.0.0.0/8`, `169.254.0.0/16` and `224.0.0.0/4`, returning `InvalidVpc.Range` (HTTP 400) and storing nothing. The check runs right after the existing /16 to /28 prefix check. IPv6 and unparseable CIDRs are left to existing handling. Neighbouring blocks such as `126.255.0.0/16` or `240.0.0.0/16` are still accepted.

## How we caught it
It came up while we were reviewing our earlier PR #5510. We filed issue #5558 ourselves (self-sourced), citing the AWS VPC User Guide's list of ranges that can't be used for a VPC, and then fixed it in this PR.

## Why this fix
The check lives in the shared service layer, not in the query handler, so it also covers VPCs created through CloudFormation and direct service callers, and applies to both primary and secondary blocks. It reuses the existing `Ipv4Cidrs.overlaps` logic. We could not find AWS's exact error wording for these ranges, so the message reuses floci's existing `The CIDR '<cidr>' is invalid.`; the PR says this openly. Tests: a unit test class addition in `Ec2ServiceTest` (rejections, no state stored, adjacent ranges accepted) and `Ec2VpcReservedRangeIntegrationTest` for the Query API error response. The `./mvnw test` box was left unchecked in the PR.

## Outcome
Approved by maintainer pgermosen, who confirmed the four ranges match the guide, agreed with the service-level placement and with reusing the message. Merged the same day and released in 2.3.0.
