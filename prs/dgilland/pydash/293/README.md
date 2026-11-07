# Fix retry jitter accumulating across attempts
dgilland/pydash · https://github.com/dgilland/pydash/pull/293 · bug fix · merged 2026-10-17 (opened 2026-10-10)

## What we did
In `retry`, jitter is now applied only to each individual sleep instead of being added to the running delay. Before, `delay=2, scale=1, jitter=(1, 1)` slept 3, 4, 5, 6 instead of a constant 3; with `scale=2` earlier jitter was also doubled each attempt, and with `delay=0` jitter alone grew exponentially. The base delay still scales and is capped by `max_delay` as before. We also fixed the `max_delay` validation message, which wrongly said "scale must be a number...", and removed an unreachable `delay_time < 0` branch.

## How we caught it
Self-sourced from reading the code. We filed issue #290 ourselves with the repro and noticed the existing `test_retry_jitter` only asserted the sleeps differ from the no-jitter values, so it could not catch the drift.

## Why this fix
The root cause was mutating `delay_time` with jitter, so it persisted and got multiplied by `scale`. The docstring describes jitter as random time added to the delay, not something cumulative, so keeping jitter out of the running state is the minimal, behaviour-preserving correction. The removed branch was unreachable because `delay >= 0` is validated and jitter is clamped at 0. Tests: `test_retry_jitter_does_not_accumulate` uses a fixed jitter range to assert exact sleeps (constant scale, growing scale, zero delay, with `max_delay`); all four cases fail on the old code. We also added a check that each validation error names the right argument. Full suite passes at 100% coverage; ruff clean.

## Outcome
Merged a week later. No maintainer review comments recorded; coverage stayed at 100%.
