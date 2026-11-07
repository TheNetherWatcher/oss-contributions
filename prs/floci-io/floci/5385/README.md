# fix(ec2): allocate endpoint IPv4 addresses within the subnet prefix
floci-io/floci · https://github.com/floci-io/floci/pull/5385 · bug fix · merged 2026-10-11 (opened 2026-10-10), released in 2.3.0

## What we did
Interface endpoint network interfaces took the subnet CIDR's first three octets plus a host number of 200..249 from the endpoint id, ignoring the prefix length. Two subnets in one /24 (`10.0.1.0/25` and `10.0.1.128/25`) reported the same address, and for the lower one it was outside the subnet. Addresses are now derived from each subnet's parsed network and prefix: pinned addresses are kept, AWS-reserved offsets are skipped, /24 and larger keep their existing addresses, smaller blocks use the top of their usable range, and creating or modifying an endpoint in a subnet with no assignable address (e.g. /30) is refused with `InsufficientFreeAddressesInSubnet`. Endpoint addresses and the private-IP allocator now avoid each other.

## How we caught it
Follow-up to an earlier PR (#5347) whose maintainer review explicitly named this remaining bug. Issue #5384 was filed by another contributor (salilchincholikar) citing that review, with a code-derived reproduction.

## Why this fix
Deriving from the real prefix fixes the cause rather than patching the symptom, and keeping 200..249 for large blocks means existing addresses do not move. An automated reviewer (Qodo) raised two high-severity points: reads could throw for legacy undersized subnets, and small-subnet endpoints could share addresses with instances. We fixed both: reads fall back to the existing synthetic address instead of failing, and derivation and `assignPrivateIp` now step around each other. Distinctness across endpoints in one subnet still relies on the id hash, since guaranteeing it would need cross-endpoint state. Maintainer pgermosen also required commit signing, so we set it up, re-signed and rebased past a conflict with #5427. Unit tests were added in `Ec2ServiceTest`.

## Outcome
Approved and merged; a shard failure was judged an unrelated Docker timing test. We opened a separate PR for the CreateSubnet prefix check (#5439).
