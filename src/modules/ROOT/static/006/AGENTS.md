# TS-6: Distributed System Design

<!-- 📝 DRAFT -->

<!--
Compact version of TS-6 for AI agents.

Apply when designing distributed systems, extracting services or evaluating
failure and recovery behavior. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent delivery guarantees, failure budgets or consistency targets.
You SHOULD flag missing or ambiguous service contracts for clarification.

Source: https://kieranpotts.com/standards/006
-->

Distributed systems connect independently deployable components over a network.

Teams SHOULD evaluate guarantees and failure modes across the entire system.

## Fundamentals

Every remote call MUST anticipate slow, silent, and partial failures, late
success, and no response.

Interservice traffic MUST be authenticated.

Sensitive traffic MUST be encrypted.

Code MUST NOT hard-code addresses or assume fixed peers.

Capacity plans MUST include transport costs.

Designs SHOULD allow for finite bandwidth, variable latency, heterogeneous
links, and independent administrators.

Teams SHOULD observe production through logs, metrics, and traces.

Teams SHOULD track trends in failure rates.

Systems SHOULD be designed to survive unfamiliar faults, in addition to
investigating serious incidents.

## Managing state

Teams SHOULD favor stateless services.

Sessions, workflows, and caches that are required for correctness count as
state.

Stateful components SHOULD be minimized.

Each new system of record SHOULD be reviewed.

State SHOULD be secured and coordinated wherever it moves.

## Consistency and availability

Each replicated data set MUST have a documented partition policy.

Under a network partition, a system either refuses requests that it cannot
serve consistently (CP), or continues serving potentially stale data (AP).

Even without partitions, strong consistency MUST coordinate replicas before
acknowledging writes.

Minimizing latency requires relaxing coordination and accepting possible
divergence.

Teams SHOULD choose the weakest consistency that is tolerable.

Linearizability respects real time. Sequential consistency preserves a global
order. Causal consistency orders related events. Eventual consistency promises
convergence after writes stop.

Delivery guarantees SHOULD be decided separately from consistency.

## Consensus and coordination

Teams SHOULD prefer one owning service and datastore per fact, with optimistic
version checks or idempotency.

Consensus SHOULD be reserved for critical coordination, such as leader
elections or commit decisions.

Teams SHOULD use established implementations of the Raft or Paxos consensus
algorithms.

A quorum cluster that lacks a majority MUST stop writes.

Majority election and replicated logs protect committed decisions against
minority failures.

Distributed locks MUST have expiring leases.

For operations that are unsafe to repeat, the protected resource MUST enforce
monotonically increasing fencing tokens, to reject stale lock holders.

## Idempotency and delivery semantics

Systems MUST explicitly define retry behavior.

Every retriable operation MUST be idempotent or protected against duplicate
effects.

At-most-once delivery risks losing messages.

Systems SHOULD default to at-least-once delivery with idempotent processing,
which achieves an exactly-once effect.

Where needed, callers SHOULD reuse a unique key per logical operation,
preferably a UUID.

On a repeated request, the receiver SHOULD store and return the first result.

Key retention SHOULD be bounded to cover realistic retries, commonly 24 hours.

Receivers MUST NOT assume ordering without an explicit transport guarantee and
one verified ordered source.

Where order matters, receivers SHOULD otherwise detect duplicates and
reordering using sequences or timestamps.

## Distributed transactions and sagas

Cross-service operations MUST plan for partial recovery.

Two-phase commit SHOULD NOT be used by default, because participants hold locks
pending the decision of a common coordinator.

A saga combines local transactions with compensating actions.

Compensations MUST be retryable and idempotent.

Event choreography is RECOMMENDED for sagas of two or three steps where loose
coupling dominates.

Orchestration is RECOMMENDED for longer or branching flows.

Orchestrator state MUST survive restarts.

Outbox events SHOULD be committed alongside business data.

A separate publisher SHOULD retry until delivery is confirmed, and only then
mark publication complete.

## Service topology: discovery, gateways, and service mesh

Teams SHOULD prefer platform-provided server-side discovery where available.

The intermediary for server-side discovery MUST be highly available.

Client-side discovery requires discovery and load balancing in every client.

Gateways SHOULD sit at external boundaries.

A service mesh is infrastructure that handles service-to-service traffic.
Teams SHOULD adopt one when consistent cross-service behavior justifies its
operational cost.

Teams SHOULD account for the limits of sidecar proxies.

Services SHOULD standardize health and readiness endpoints, observability,
authentication and authorization in both directions, and graceful draining.

Independent implementations or shared libraries MAY provide these.

Shared concerns SHOULD move to infrastructure where practical.

Where that is impractical, upgrades SHOULD be automated across consumers.

## Resilience and blast radius

Where dependencies need isolation, separate resource pools MUST be considered.

Systems SHOULD apply backpressure with bounded queues, pull consumers, and
measured producer limits.

Systems SHOULD fail fast, shed less important traffic, propagate deadlines, and
use circuit breakers with limited probes.

Retries MUST be bounded, budgeted, backed off with jitter, and confined to one
layer.

Traffic SHOULD be restored gradually after an outage.

Capacity and autoscaling MUST respect every component on the request path.

Failover MUST cover the planned loss.

Teams SHOULD test capacity and minimize failure domains.

Teams SHOULD exercise resilience regularly with controlled fault injection.

A failed liveness check SHOULD trigger a restart.

A failed readiness check SHOULD withdraw traffic without restarting.

## Microservices at scale

Teams SHOULD weigh cumulative operating costs against coordination savings.

Unless the team invests in repeatable deployments, cross-service observability.

Clear team ownership, a modular monolith is RECOMMENDED.

Teams SHOULD reassess service boundaries periodically.

Each service SHOULD cover one complete capability, support extensions, separate
external and internal APIs, and depend on contracts.

Implementations that share a contract MUST be interchangeable for conforming
callers.

## Monolith-to-microservices migration execution

Large migrations MUST be prioritized as long-running programs.

Teams SHOULD agree continuing investment with leadership.

The migration sequence SHOULD be documented, prioritizing stable, isolated
boundaries, and revisited periodically.

Teams SHOULD introduce reversible routing, extract one capability at a time,
redirect matching requests, and repeat.

Data migrations SHOULD follow the expand-and-contract pattern, which changes a
schema in additive steps before removing the old structure (see TS-45, Data
Migrations).

For sensitive calculations, teams SHOULD compare shadow outputs against live
responses until they consistently align.

The monolith SHOULD be fully maintained while it serves traffic.

The monolith SHOULD be retired once extraction is complete.

## Continuous technology evaluation

Teams SHOULD reassess shared technology periodically for disproportionate cost,
measured scaling limits, or unmet requirements.

Build-versus-buy comparisons SHOULD use actual performance, total cost,
reliability, support, and integration.

Vendor claims SHOULD be verified against real workloads.

Teams SHOULD maintain a living system-wide technology strategy across teams.
