# TS-46: Distributed Data and Caching

<!--
Compact version of TS-46 for AI agents.

Apply when designing or reviewing caches, replicas, and concurrent writes.
Consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

Do not assume a replica is current. Flag unclear ownership, freshness limits,
or conflict policies for clarification.

Source: https://kieranpotts.com/standards/046
-->

Distributing data across services, processes, or machines can improve
availability and speed. Each copy raises questions of authority, consistency,
and concurrent updates. A cache places a copy near its readers to make reads
faster or cheaper.

## Caching tradeoffs

Document why each layer is worth the memory, stale reads, added complexity, and
difficulty of profiling and debugging.

## Factors for caching

Favor frequent, expensive reads of stable data. Critical interactions SHOULD
feel instant. Cache small, flat results under short keys, such as a page of
summaries, to limit serialization and memory costs.

Avoid caching data unsafe to log. Scope sensitive entries per user or session,
encrypt where possible, and expire quickly. Bound size, choose an eviction
policy such as LRU or LFU, and monitor hit rates and eviction churn under load.

## Evaluating a cache

Roughly estimate value as access frequency × retrieval cost × stability. A low
factor undermines the case. Each key needs a benefit users can feel. Teams
SHOULD design caches as explicitly as schemas or API contracts.

## Cache freshness

For frequent reads, favor time-to-live (TTL) for stable data and explicit
invalidation for volatile data. For infrequent reads, avoid TTL on stable data
and skip caching volatile data.

A cache MUST NOT supply writes to persistent storage. A mutation MUST read the
current record from the authoritative store. Writes MUST reach that store
first, then update or invalidate caches. Keep every cache layer off the write
path. Writing back a modified stale object can silently undo newer changes.

## Distributed writes

Write-ahead logging records changes durably before application but alone cannot
reconcile conflicting updates. Pessimistic locking serializes writers for
consistency at the cost of contention, latency, and deadlock risk. Optimistic
concurrency conditions writes on the version read. One writer succeeds per
version and clients handle conflicts, merges, and retries.
