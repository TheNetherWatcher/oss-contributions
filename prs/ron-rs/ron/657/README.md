# Write runs of plain ASCII at once when escaping strings
ron-rs/ron · https://github.com/ron-rs/ron/pull/657 · performance · open · opened 2026-11-07

## What we did
ron's serializer escaped strings one character at a time, even across long runs needing no escaping. serialize_escaped_str now scans for runs of plain ASCII and writes each run with a single write_str, falling back to per-character escaping only where needed. CHANGELOG entry added. Notes open #554 touches the same function but only wraps it.

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
Per-char writes through the formatter dominate; batching unescaped runs keeps exactly the same escape rules since escapable chars still go through the old path.

## Results
20k structs compact 11.2 -> 5.3 ms (2.1x), pretty 1.8x, escape-heavy strings 1.8x.

## Outcome
Open, awaiting review.
