# Add a RabbitMQ KEDA auto scaler (spring-rabbitmq)
apache/camel-k · https://github.com/apache/camel-k/pull/6913 · feature · open · 2026-10-24

## What we did
Added a KEDA scaler mapping for the `spring-rabbitmq` component. `spring-rabbitmq:<exchange>?queues=<queue>` maps to a KEDA `rabbitmq` trigger with `queueName` set from `queues`. If `queues` lists several queues, `queueName` is left unset. We updated the keda trait docs and added unit tests. We also added an e2e test in the new keda workflow that deploys an ephemeral RabbitMQ and checks scaling from 0 to 1 and back to 0.

## How we caught it
Issue #6912, filed by maintainer squakez, asks for a RabbitMQ auto scaler following the scaler mapping guide.

## Why this fix
We registered `spring-rabbitmq` because the plain `rabbitmq` component was removed in Camel 4, per the PR description. The URI path is the exchange, which KEDA does not use. The broker address is not in the URI, so `host`, `mode` and `value` come from `keda.autoMetadata` or a `TriggerAuthentication`. Review feedback from squakez shaped the PR in four ways:
- He asked for an e2e test.
- He suggested reading the broker location from component properties, as the Artemis scaler does. That request is not reflected in the current diff, so we are not claiming it was done.
- He asked for a random test namespace, now done.
- He asked for a namespace placeholder in the Integration files, now done.

We also held the PR until the keda workflow existed, then rebased onto the `Map(pathValue, params, props)` signature from #6893. The e2e test had not been run against a cluster locally. We relied on CI.

## Outcome
Open and under review. squakez has left review comments, and we have addressed the e2e and namespace ones.
