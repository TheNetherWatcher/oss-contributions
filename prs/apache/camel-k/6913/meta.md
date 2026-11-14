# Fix #6912: Add Spring RabbitMQ KEDA scaler mapping

- **Repo:** apache/camel-k (937★)
- **PR:** https://github.com/apache/camel-k/pull/6913
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-10-24
- **Closed/merged:** 2026-11-13
- **Issue:** apache/camel-k#6912
- **Diff:** +418 -1 in 7 files
- **Languages:** Go, YAML

## What

Adds KEDA autoscaling support for Spring RabbitMQ routes.

## How

Registers a KEDA scaler mapper for spring-rabbitmq (exchange/queues to KEDA rabbitmq type); docs and e2e tests.
