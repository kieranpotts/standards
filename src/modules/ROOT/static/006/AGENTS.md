# TS-6: Distributed System Design

<!--
Compact version of TS-6 for AI agents.

Apply when designing distributed systems, extracting services or evaluating
failure and recovery behavior. Consult the full standard for details, examples,
and exceptions. The full standard takes precedence over this summary.

Do not invent delivery guarantees, failure budgets or consistency targets. Flag
missing or ambiguous service contracts for clarification.

Source: https://kieranpotts.com/standards/006
-->

Distributed systems connect independently deployable components over a network.
Evaluate guarantees and failure modes across the entire system.

## Fundamentals

Every remote call MUST anticipate slow, silent and partial failures, late
success and no response. Interservice traffic MUST be authenticated and
sensitive traffic MUST be encrypted. Code MUST NOT hard-code addresses or assume
fixed peers. Capacity plans MUST include transport costs. Allow for finite
bandwidth, variable latency, heterogeneous links and independent administrators.

Observe production through logs, metrics and traces. Track trends in failure
rates and design to survive unfamiliar faults alongside investigating serious
incidents.

## Managing state

Favor stateless services. Count sessions, workflows and caches required for
correctness as state. Minimize stateful components, review each new system of
record and secure and coordinate state wherever it moves.

## Consistency and availability

Each replicated data set MUST have a documented partition policy. Refuse
requests that cannot be served consistently (CP) or continue serving potentially
stale data (AP). Even without partitions, strong consistency MUST
coordinate replicas before acknowledging writes. Minimizing latency requires
relaxing coordination and accepting possible divergence.

Choose the weakest tolerable consistency. Linearizability respects real time,
sequential consistency preserves a global order, causal consistency orders
related events and eventual consistency promises convergence after writes stop.
Decide delivery separately.

## Consensus and coordination

Prefer one owning service and datastore per fact, optimistic version checks or
idempotency. Reserve consensus for critical coordination such as elections or
commit decisions. Use established implementations of Raft or Paxos. A quorum
cluster without a majority MUST stop writes. Majority election and replicated
logs protect committed decisions against minority failures.

Distributed locks MUST have expiring leases. For operations unsafe to repeat,
the protected resource MUST enforce monotonically increasing fencing tokens to
reject stale holders.

## Idempotency and delivery semantics

Systems MUST explicitly define retry behavior. Every retriable operation MUST be
idempotent or protected against duplicate effects. At-most-once delivery risks
loss. Default to at-least-once delivery with idempotent processing for an
exactly-once effect.

Where needed, reuse a unique key per logical operation, preferably a UUID. Store
and return the first result on repeats. Bound retention to cover realistic
retries, commonly 24 hours. Receivers MUST NOT assume ordering without an
explicit transport guarantee and one verified ordered source. Otherwise detect
duplicates and reordering using sequences or timestamps where order matters.

## Distributed transactions and sagas

Cross-service operations MUST plan partial recovery. Avoid two-phase commit by
default because participants hold locks pending a common coordinator's decision.
Sagas combine local transactions with compensations that MUST be retryable and
idempotent. Prefer event choreography for two or three steps when loose coupling
dominates. Prefer orchestration for longer or branching flows. Orchestrator
state MUST survive restarts.

Commit outbox events alongside business data. A separate publisher retries until
confirmed delivery before marking publication complete.

## Service topology: discovery, gateways, and service mesh

Prefer platform-provided server-side discovery where available. Its intermediary
MUST be highly available. Client-side discovery requires discovery and balancing
in every client. Put gateways at external boundaries. Adopt a mesh when
consistent cross-service behavior justifies its operational cost. Account for
sidecar limits.

Standardize health and readiness endpoints, observability, authentication and
authorization both ways, and graceful draining. Allow independent
implementations or shared libraries. Move shared concerns to infrastructure
where practical or automate upgrades across consumers.

## Resilience and blast radius

Where dependencies need isolation, separate resource pools MUST be considered.
Apply backpressure with bounded queues, pull consumers and measured producer
limits. Fail fast, shed less important traffic, propagate deadlines and use
circuit breakers with limited probes. Retries MUST be bounded, budgeted, backed
off with jitter and confined to one layer. Restore traffic gradually.

Capacity and autoscaling MUST respect every component on the request path.
Failover MUST cover the planned loss. Test capacity, minimize failure domains
and exercise resilience regularly with controlled fault injection. Failed
liveness SHOULD trigger restart. Failed readiness SHOULD withdraw traffic
without restarting.

## Microservices at scale

Weigh cumulative operating costs against coordination savings. Unless the team
invests in repeatable deployments, cross-service observability and clear team
ownership, prefer a modular monolith. Reassess boundaries periodically.
Each service SHOULD cover one complete capability, support extensions, separate
external and internal APIs and depend on contracts. Implementations sharing a
contract MUST be interchangeable for conforming callers.

## Monolith-to-microservices migration execution

Large migrations MUST be prioritized long-running programs. Agree continuing
investment with leadership. Document the sequence, prioritizing stable, isolated
boundaries, and revisit it periodically. Introduce reversible routing, extract
one capability at a time, redirect matching requests and repeat. Follow TS-45
expand-and-contract for data.

For sensitive calculations, compare shadow outputs against live responses until
consistently aligned. Maintain the monolith fully while serving traffic and
retire it once extraction is complete.

## Continuous technology evaluation

Reassess shared technology periodically against disproportionate cost, measured
scaling limits or unmet requirements. Compare building and buying on actual
performance, total cost, reliability, support and integration. Verify vendor
claims against real workloads. Maintain a living system-wide technology strategy
across teams.
