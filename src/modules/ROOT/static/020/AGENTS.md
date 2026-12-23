# TS-20: Network APIs

<!--
Compact version of TS-20 for AI agents.

Apply when designing, consuming, operating, or versioning services exposed over
a network. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not invent contracts, traffic profiles, or service levels. Flag unclear
delivery, privacy, and compatibility requirements for clarification.

Source: https://kieranpotts.com/standards/020
-->

Network APIs cross process and network boundaries. Choose how services interact
and expose latency and failure to application developers.

## Inter-service communication patterns

Reserve direct synchronous RPC mainly for gateways and boundaries where
coupling is acceptable. For asynchronous commands, brokers can handle delivery
and retries while the sender still specifies the work. Prefer events where
possible. Publish self-contained business facts without expecting replies. Keep
domain complexity in services and delivery concerns in infrastructure.

Operations, messages, and payloads MUST share one machine-readable contract,
versioned and published for build-time resolution. Choose OpenAPI, Protocol
Buffers, JSON Schema, or Avro as appropriate. Prefer schema-first development,
generated stubs and clients, and CI compatibility checks against the published
version.

Consumers SHOULD validate at ingress and tolerate unknown fields. Producers
SHOULD validate output in development, test, and staging. They MAY disable
production validation where generated code guarantees shape.

## Abstracting network APIs in application code

Keep remote operations recognizable. Hiding network calls behind local object
access obscures their cost and failure modes. Plan timeouts, retries, and
fallbacks explicitly.

## Performance optimization

Aim for responses within 200 ms for critical operations, 500 ms for standard
ones, and 2 seconds for complex ones. Set client timeouts around three times
the target. Aim to stay within 10 MB generally and 100 MB for uploads.

Paginate collections exceeding 100 items by default. Compress payloads over 1
KB with gzip or Brotli. Support field selection and partial updates. Cache on
both sides with deliberate invalidation. Consider offloading routing and
security to gateways.

## Reliability and resilience

Standardize error responses (REQUIRED). Use consistent statuses, actionable
messages, and per-item batch outcomes. Signal limits in headers and distinguish
throttling from entitlements. Reject overload promptly with 429 or 503 and
`Retry-After`.

Clients MUST bound retries and retry at one layer only, accounting for
infrastructure. Retry plausibly transient failures only for idempotent or keyed
operations. Honor `Retry-After`, use exponential backoff with jitter, and
enforce a client-wide retry budget as well as per-request limits.

Track downstream latency, errors, and circuit breaker states (closed, open,
half-open). Degrade gracefully and test recovery automatically.

## Scalability

Balance by workload and proximity with active and passive health checks. Prefer
stateless services. Handle stateful routing deliberately. Try read replicas and
pooling before partitioning. Isolate resources and scale gradually based on
metrics and costs.

## Security and privacy

Build in authentication and data protection from the start (REQUIRED). For
stateless HTTP APIs, prefer JWTs with limited lifetimes, fine-grained scopes,
and secure refresh. Use TLS 1.2 or higher throughout, validate and sanitize
inputs, encode outputs, and audit security events.

## Logging and monitoring (observability)

Track latency, traffic, errors, saturation, infrastructure, and domain metrics.
Logs MUST be highly structured. Prefer validated JSON, correlation IDs, and
TS-57 levels. Keep production logs minimal and free of private data. Enforce
retention and rotation. Dashboard health, alert on degradation and SLA
violations, and define escalation procedures.

## Documentation and versioning

Offer executable specifications, client examples, changelogs, an error catalog,
and migration assistance. Use conventional versioning, preserve compatibility
within major versions, and publish deprecation timelines.

## Testing

Cover units, integrations, contracts, load, security, and failures. Use
production-like staging with representative dummy data. Exercise deployment,
rollback, and resilience.

## Compliance and governance

APIs serving important business functions or handling sensitive data MUST meet
applicable regulations and operate under clear governance. Review privacy
compliance, classify data, apply least privilege, define design reviews and
lifecycle gates, and monitor usage.
