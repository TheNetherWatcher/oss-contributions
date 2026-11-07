# fix: don't let a variable without a value mask the environment in expansion
theskumar/python-dotenv · https://github.com/theskumar/python-dotenv/pull/728 · bug fix · open · 2026-10-09

## What we did
A bare `FOO` line in a `.env` file parses as `FOO: None`. That `None` went into the mapping used to expand later values, so `FOO` followed by `BAR=${FOO}` gave `BAR=''` even when `FOO` was set in the environment. The same `None` also hid `${FOO:-default}` defaults. We now filter out valueless entries when building the expansion mapping, in both override modes. `dotenv_values` still returns `None` for the key itself. We also added a changelog entry.

## How we caught it
Not recorded in our notes or session history. From the PR body, we compared the README's documented expansion order (file value, then environment, then default, then empty string) against a small repro and found the behaviour contradicted it.

## Why this fix
The root cause is in `resolve_variables`, which treated "no value" as a defined value. Filtering before the lookup fixes it at the source and leaves the documented `{"FOO": None}` output alone. Tests cover three cases: a value taken from the environment, a fallback to `""`, and a fallback to `${b:-d}`. A `load_dotenv` test runs with `override=False` and `override=True`. The PR says the new cases fail without the fix. We noted in the PR that it touches the same lines as the `ChainMap` refactors in #706 and #628, and that either rebases easily.

## Outcome
Open, not merged. There is no maintainer response. One outside reviewer (Wkhanex) left a comment confirming the behaviour with their own checks, and said they had not run the full suite.
