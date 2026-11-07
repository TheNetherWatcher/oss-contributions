# AssociateVpcCidrBlock: enforce AWS IPv4 association restrictions
floci-io/floci · https://github.com/floci-io/floci/pull/5510 · bug fix (AWS compatibility) · merged (released in 2.3.0) · opened 2026-10-12 / merged 2026-10-13

## What we did
`AssociateVpcCidrBlock` accepted any IPv4 block. It now enforces the restrictions in the AWS VPC User Guide table. For example, a 10.x VPC can't add 192.168.0.0/16, and a 172.16.0.0/12 VPC can't add from 172.31.0.0/16. Restricted requests fail with `InvalidVpc.Range` (HTTP 400) and the AWS message. Permitted blocks still associate.

## How we caught it
It came out of review feedback on our earlier PR #5495. The PR calls itself a follow-up from that review. We then compared floci's behavior with the documented AWS table.

## Why this fix
We implemented the documented table row by row. The check runs under the VPC lock after the lookup, so `InvalidVpcID.NotFound` still comes first. IPv6 and unparseable CIDRs are left to the existing handling. Three existing tests added 192.168.0.0/16 to a 10.0.0.0/16 VPC, which AWS rejects, so we changed them to 10.1.0.0/16 in separate commits ahead of the fix. The tests are unit tests per table row (permitted and restricted) and `Ec2VpcCidrBlockAssociationIntegrationTest` for the HTTP error.

Review shaped it. Qodo pointed out that classifying a primary block as private because it only overlapped an RFC 1918 range was wrong for broad blocks. We added `Cidr4.rfc1918Range()`, which classifies by containment, with a `Cidr4Test` case. We declined a second Qodo point about same-range 198.19 blocks. The table doesn't list them as forbidden, and we didn't want to refuse something AWS probably allows without checking real AWS. A maintainer asked about a 169.254.0.0/16 check, which we split into follow-up PRs #5558 and #5559.

## Outcome
Merged and included in floci 2.3.0.
