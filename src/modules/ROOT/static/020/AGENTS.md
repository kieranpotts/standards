# TS-20: Network APIs

<!-- 📝 DRAFT -->

<!--
Compact version of TS-20 for AI agents.

Apply when designing, consuming, operating, or versioning services exposed over
a network. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent contracts, traffic profiles, or service levels. You SHOULD
flag unclear delivery, privacy, and compatibility requirements for
clarification.

Source: https://kieranpotts.com/standards/020
-->

Network APIs cross process and network boundaries.

Teams SHOULD choose how services interact, and how latency and failure are
exposed to application developers.

## Inter-service communication patterns

Direct synchronous RPC (remote procedure call) SHOULD be reserved mainly for
gateways and boundaries where coupling is acceptable.

For asynchronous commands, brokers can handle delivery and retries, while the
sender still specifies the work.

Events are RECOMMENDED where possible.

Events SHOULD be self-contained business facts, published without expecting
replies.

Domain complexity SHOULD stay in services, and delivery concerns in
infrastructure.

Operations, messages.

Payloads MUST share one machine-readable contract.

The contract MUST be versioned and published for build-time resolution.

Teams SHOULD choose OpenAPI, Protocol Buffers, JSON Schema, or Avro as
appropriate.

Schema-first development is RECOMMENDED, with generated stubs and clients, and
CI compatibility checks against the published version.

Consumers SHOULD validate at ingress and tolerate unknown fields.

Producers SHOULD validate output in development, test, and staging.

Producers MAY disable production validation where generated code guarantees the
shape.

## Abstracting network APIs in application code

Remote operations SHOULD stay recognizable as such.

Hiding network calls behind local object access obscures their cost and
failure modes.

Teams SHOULD plan timeouts, retries, and fallbacks explicitly.

## Performance optimization

Responses SHOULD aim for 200 ms for critical operations, 500 ms for standard
ones, and 2 seconds for complex ones.

Client timeouts SHOULD be set at around three times the target.

Payloads SHOULD generally stay within 10 MB, and uploads within 100 MB.

Collections of more than 100 items SHOULD be paginated by default.

Payloads over 1 KB SHOULD be compressed with gzip or Brotli.

APIs SHOULD support field selection and partial updates.

Teams SHOULD cache on both sides, with deliberate invalidation.

Teams MAY offload routing and security to gateways.

## Reliability and resilience

APIs MUST standardize error responses.

Errors SHOULD use consistent statuses, actionable messages, and per-item batch
outcomes.

APIs SHOULD signal limits in headers, and distinguish throttling from
entitlements.

APIs SHOULD reject overload promptly, with 429 or 503 and `Retry-After`.

Clients MUST bound retries.

Clients MUST retry at one layer only, accounting for infrastructure.

Clients SHOULD retry only plausibly transient failures, and only for
idempotent or keyed operations.

Clients SHOULD honor `Retry-After` and use exponential backoff with jitter.

Clients SHOULD enforce a client-wide retry budget as well as per-request
limits.

Teams SHOULD track downstream latency, errors, and circuit breaker states,
which are closed, open, and half-open.

Systems SHOULD degrade gracefully.

Recovery SHOULD be tested automatically.

## Scalability

Load balancing SHOULD consider workload and proximity, with active and passive
health checks.

Stateless services are RECOMMENDED.

Stateful routing SHOULD be handled deliberately.

Teams SHOULD try read replicas and connection pooling before partitioning.

Teams SHOULD isolate resources, and scale gradually based on metrics and costs.

## Security and privacy

APIs MUST build in authentication and data protection from the start.

For stateless HTTP APIs, JSON Web Tokens (JWTs) with limited lifetimes,
fine-grained scopes.

Secure refresh are RECOMMENDED.

APIs SHOULD use TLS 1.2 or higher throughout.

APIs SHOULD validate and sanitize inputs, encode outputs, and audit security
events.

## Logging and monitoring (observability)

Teams SHOULD track latency, traffic, errors, saturation, infrastructure, and
domain metrics.

Logs MUST be highly structured.

Validated JSON, correlation IDs.

The log levels defined in TS-57 (Logging, Monitoring, Observability) are
RECOMMENDED.

Production logs SHOULD be minimal and free of private data.

Teams SHOULD enforce retention and rotation.

Teams SHOULD dashboard health, alert on degradation and service-level
agreement (SLA) violations, and define escalation procedures.

## Documentation and versioning

Teams SHOULD offer executable specifications, client examples, changelogs, an
error catalog, and migration assistance.

APIs SHOULD use conventional versioning, preserve compatibility within major
versions, and publish deprecation timelines.

## Testing

Tests SHOULD cover units, integrations, contracts, load, security, and
failures.

Teams SHOULD use production-like staging with representative dummy data.

Teams SHOULD exercise deployment, rollback, and resilience.

## Compliance and governance

APIs that serve important business functions or handle sensitive data MUST meet
applicable regulations.

APIs that serve important business functions or handle sensitive data MUST
operate under clear governance.

Teams SHOULD review privacy compliance, classify data, and apply least
privilege.

Teams SHOULD define design reviews and lifecycle gates, and monitor usage.
