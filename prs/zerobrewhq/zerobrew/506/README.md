# feat(zb_core, zb_io, zb_cli): show formula caveats after install and in info
zerobrewhq/zerobrew · https://github.com/zerobrewhq/zerobrew/pull/506 · feature · merged · opened 2026-11-21

## What we did
zb never showed a formula's caveats, so things like where openssl@3 keeps its certs or how to set up zsh-completions were lost. Formula gains caveats: Option<String>. After an install, ExecuteResult carries each installed formula's caveats with paths filled in, and zb install / zb upgrade print them under a ==> Caveats heading; zb info fetches the formula and shows its caveats, falling back to the old output if the API is unreachable. CHANGELOG entry added.

## How we caught it
Taken from a feature request (#452) asking zb to show formula caveats after install.

## Why this fix
The API uses Homebrew's placeholders ($HOMEBREW_PREFIX, $HOMEBREW_CELLAR, /$HOME) rather than the {{HOMEBREW_PREFIX}} tokens in the issue's plan, so they are replaced the way Formulary.replace_placeholders does, then the text goes through post-install template expansion too.

## Results
Unit tests for deserializing caveats (string / null / missing), placeholder and token expansion, caveats from an install, caveats for an installed keg, and CLI output layout. zb install and zb info zsh-completions against a scratch root print caveats with the prefix filled in. fmt, clippy -D warnings and cargo test --workspace pass.

## Outcome
Merged on 2026-12-01.