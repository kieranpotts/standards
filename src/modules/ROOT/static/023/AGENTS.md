# TS-23: Messages and Events

<!-- 📝 DRAFT -->

<!--
Compact version of TS-23 for AI agents.

Apply when designing, publishing, or consuming inter-service messages,
especially asynchronous ones. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent ordering guarantees, delivery policies, or payload fields.
You SHOULD flag unclear contracts and retry semantics for clarification.

Source: https://kieranpotts.com/standards/023
-->

Events report facts, commands request work, and queries request data.

Designs SHOULD allow for delays, loss, and redelivery.

## Message systems

Teams SHOULD choose a broker, event bus, publish-subscribe, request-reply, or
direct RPC according to coupling and response needs.

Teams SHOULD weigh latency, throughput, delivery guarantees, ordering, scale,
and operational complexity.

Candidate technologies are AMQP, MQTT, or STOMP for open protocols, Kafka for
partitioned streams, NATS or Redis for lightweight messaging, cloud-managed
queues or publish-subscribe, and gRPC or Thrift for RPC.

## HTTP APIs

Internal HTTP APIs can support polling, webhooks, Server-Sent Events, or
WebSockets.

HTTPS is REQUIRED, even internally.

JSON is RECOMMENDED, with one versioned, transport-independent schema for
synchronous and asynchronous communication.

Metadata and `data` SHOULD stay distinct within the same body.

Inbound messages SHOULD be validated.

The `spec_version` SHOULD be versioned independently of public APIs, using
SemVer, with gradual transitions.

Producers MUST generate a unique `message_id` per message, preferably a UUID.

Producers SHOULD retain the `message_id` for deduplication.

Messages SHOULD use `type`, one of event, command, or query, and granular
`name` values such as `invoice.paid` or `sendEmail`.

A UTC RFC 3339 `created_at` is RECOMMENDED.

The `created_at` value MUST NOT change on redelivery.

Metadata SHOULD be chosen for future evolution, including source and
correlation where useful.

Payloads SHOULD be defined per type and name.

Payloads MUST be composed from shared types.

Teams SHOULD watch payload size.

When gap-free processing matters, producers SHOULD increment `sequence` by one,
so that consumers can detect omissions.

Message-level authentication is RECOMMENDED, using Base64 HMAC-SHA256
signatures that cover the message ID, timestamp, and payload, as in TS-22
(Webhooks).

IP allow-listing MUST NOT be the authentication mechanism.

## Delivery and reliability

Stateless, idempotent events are RECOMMENDED.

Consumers SHOULD NOT require complete, ordered histories.

Teams SHOULD trade off self-contained snapshots against thin references that
require lookups.

Delivery policies SHOULD be specified in service-level agreements (SLAs).

Systems MUST implement timeouts, typically 10–30 seconds.

Systems MUST implement sensible retry defaults.

Systems MUST give consumers access to dead letters, which are messages that
could not be delivered.

Systems MUST implement circuit breakers for persistently failing destinations.

Retries SHOULD use exponential backoff with jitter.

Consumers SHOULD be able to configure retries and breaker timeouts.

Consumers MAY rate-limit.

Producers SHOULD respect `Retry-After`.

Both sides MUST log the ID, type, name, and outcome of every message.

Teams MUST NOT log message payloads, which may carry personally identifiable
information (PII).

Teams SHOULD log the payload schema (field names, types, `spec_version`) instead
of its values, as in TS-57.

Teams SHOULD monitor latency, retries, and dead letters.

Teams SHOULD alert on open breakers, sustained backlog, and dead-letter rates
that exceed SLA thresholds.

A transactional outbox SHOULD commit business changes and staged messages
together.

After-commit hooks SHOULD NOT be used for this.

One locked enqueuer that drains batches with idle backoff is RECOMMENDED.

Isolation MUST ensure deletion of exactly the rows that were selected.

Dedicated transport SHOULD be used at scale.

Outbox messages MUST be idempotent, because publication can repeat.

Receivers SHOULD report HTTP outcomes accurately: 200 for processed, and 202
for queued.

Producers SHOULD NOT retry on success.

Producers SHOULD retry 5xx.

The general guidance discourages retrying 4xx, while the at-least-once delivery
guidance explicitly requires retrying every non-2xx response. The two
conflict.

## Documentation

Teams MUST publish comprehensive integration documentation and a full catalog
of each service's events, commands, and queries.

Large catalogs SHOULD be searchable.

Standalone JSON Schema is RECOMMENDED internally.

AsyncAPI or OpenAPI MAY be considered for public contracts and webhooks.
