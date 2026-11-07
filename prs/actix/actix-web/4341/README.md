# docs: note on_connect must be called before bind
actix/actix-web · https://github.com/actix/actix-web/pull/4341 · docs · merged · 2026-10-17

## What we did
Added a short "Call Order" section to the `HttpServer::on_connect` docs. It says the callback is captured when a listener is bound, so it must be set before `bind()` or any `bind_*`/`listen_*` method. Calling it afterwards has no effect. We also added a changelog entry.

## How we caught it
Issue #3684, filed by moolet, reported that the `on_connect` closure was never invoked. A maintainer (thalesfragoso) replied in the issue that `bind` configures the internal service, so `on_connect` has to come first, and that the docs could be better. They also said a type-level fix would be a breaking change.

## Why this fix
The behavior is by design, and a type-level fix would break the API, so we documented it. The PR says we checked the behavior against the `bind`/`listen` code paths. No tests were added because it is docs only. The PR includes an AI-assistance disclosure, as the project requires.

## Outcome
Merged within about three hours. Maintainer robjtede approved with "Thanks".
