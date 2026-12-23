# TS-23: Messages and Events

<!--
Compact version of TS-23 for AI agents.

Apply when designing, publishing, or consuming inter-service messages,
especially asynchronous ones. Consult the full standard for details, examples,
and exceptions. The full standard takes precedence over this summary.

Do not invent ordering guarantees, delivery policies, or payload fields. Flag
unclear contracts and retry semantics for clarification.

Source: https://kieranpotts.com/standards/023
-->

Events report facts, commands request work, and queries request data. Design
for delays, loss, and redelivery.

## Message systems

Choose broker, event bus, publish-subscribe, request-reply, or direct RPC
according to coupling and response needs. Weigh latency, throughput, delivery
guarantees, ordering, scale, and operational complexity. Consider AMQP, MQTT,
or STOMP for open protocols, Kafka for partitioned streams, NATS or Redis for
lightweight messaging, cloud-managed queues or pub-sub, and gRPC or Thrift for
RPC.

## HTTP APIs

Internal HTTP APIs can support polling, webhooks, Server-Sent Events, or
WebSockets. HTTPS is REQUIRED even internally. Prefer JSON and one versioned
transport-independent schema for synchronous and asynchronous communication.
Keep metadata and `data` distinct within the same body. Validate inbound
messages.

Version `spec_version` independently of public APIs using SemVer and transition
gradually. Producers MUST generate a unique `message_id` per message,
preferably a UUID. Retain it for deduplication. Use `type` (event, command,
query) and granular `name` values such as `invoice.paid` or `sendEmail`. Prefer
UTC RFC 3339 `created_at`. It MUST NOT change on redelivery.

Choose metadata for future evolution, including source and correlation where
useful. Define payloads per type and name. Compose them from shared types
(REQUIRED). Watch payload size. When gap-free processing matters, increment
`sequence` by one to detect omissions.

Prefer message-level authentication using Base64 HMAC-SHA256 signatures
covering message ID, timestamp, and payload per TS-22. IP allow-listing MUST
NOT be the authentication mechanism.

## Delivery and reliability

Prefer stateless idempotent events. Avoid requiring complete ordered histories.
Trade self-contained snapshots against thin references requiring lookups.
Specify delivery policies in SLAs.

Implement timeouts (typically 10–30 seconds), sensible retry defaults, consumer
access to dead letters, and circuit breakers for persistently failing
destinations (REQUIRED). Use exponential backoff with jitter. Allow consumers
to configure retries and breaker timeouts. Consumers MAY rate-limit. Respect
`Retry-After`.

Both sides MUST log ID, type, name, and outcome for every message. Monitor
latency, retries, and dead letters. Alert on open breakers, sustained backlog,
and dead-letter rates exceeding SLA thresholds.

Use a transactional outbox to commit business changes and staged messages
together. Avoid after-commit hooks. Prefer one locked enqueuer draining batches
with idle backoff. Isolation MUST ensure deletion of exactly the rows selected.
Use dedicated transport at scale. Outbox messages MUST be idempotent because
publication can repeat.

Report HTTP outcomes accurately. Use 200 for processed, 202 for queued, no
retries for success, and retry 5xx. The general guidance discourages retrying
4xx, while at-least-once delivery explicitly requires retrying every non-2xx.

## Documentation

Publish comprehensive integration documentation and a full catalog of each
service's events, commands, and queries (REQUIRED). Make large catalogs
searchable. Prefer standalone JSON Schema internally. Consider AsyncAPI or
OpenAPI for public contracts and webhooks.
