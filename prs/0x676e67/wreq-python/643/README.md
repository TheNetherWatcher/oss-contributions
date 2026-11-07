# feat(proxy): enable system proxy support by default
0x676e67/wreq-python · https://github.com/0x676e67/wreq-python/pull/643 · feature · merged · opened 2026-10-09, merged 2026-10-10

## What we did
We turned on wreq's `system-proxy` Cargo feature. Clients with no explicit `proxies` already fell back to the system proxy, but that only covered the `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY` and `NO_PROXY` environment variables. Now macOS (SystemConfiguration) and Windows (registry) proxy settings are honored too. Linux is unchanged. We documented the default behavior in the proxy guide. `Cargo.lock` only gained packages.

## How we caught it
Issue #607 ("system-proxy is not enabled by default", filed by SaintInta) asked for it. The cause was that the feature was not compiled in, even though the client already defaulted to using the system proxy.

## Why this fix
Enabling the existing upstream feature is the smallest root-cause fix, and it matches reqwest's behavior. The new dependencies are platform-gated in wreq. We flagged the behavior change in the PR, with opt-outs of `Client(no_proxy=True)` or explicit `proxies`. Per the PR body we ran `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `maturin develop` on macOS arm64. We also smoke-tested env-var proxy routing and the `no_proxy=True` bypass against a local proxy. The OS-level proxy paths were not exercised on Windows, as far as the sources show.

## Outcome
Merged within a day. The owner approved it, with no requested changes. It closed #607.
