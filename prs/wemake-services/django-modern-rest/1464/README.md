# Support customizing operation_id generation

wemake-services/django-modern-rest · https://github.com/wemake-services/django-modern-rest/pull/1464 · feature · closed, not merged · 2026-09-12

## What we did
We added an optional `OpenAPIConfig.operation_id_generator` callback with the signature `(path, suffix, metadata, serializer) -> str`. `OperationIdGenerator` uses it to build the `operationId` when the endpoint has no explicit `operation_id`. With no callback set, the existing method plus tokenized-path algorithm runs unchanged. We added three unit tests (default unchanged, callback used and registered, callback skipped when an explicit id exists) and a CHANGELOG entry.

## How we caught it
Not self-sourced. The maintainer (sobolevn) filed issue #1461, asking for a callback so people can tailor the exact `operation_id`, and asking to keep the default implementation. He suggested the place in `OpenAPIContext` and said other options were fine.

## Why this fix
A config callback was the smallest change that met the issue and kept the default and the explicit-id precedence. It was not the design the maintainer wanted. Another contributor (soil0119) had claimed the issue earlier. Under the issue discussion, the maintainer said he was not sure about the proposed API. He did not want callbacks mixed with plain values like `description` and `tags` in the config. He suggested a new abstraction, such as subclassing `OpenAPIContext` or a `ClassVar` generator-class pattern (related to #1487). Our PR chose the config-callback shape that he questioned.

## Outcome
Closed without merge on 2026-09-12, about three hours after opening. No comment was left on this PR. The issue thread says a PR was closed because the tests were low quality and the API was uncertain, and the direction moved to replaceable generator classes. We assume that closed PR is ours, since no other closed PR is visible, but that is an inference.
