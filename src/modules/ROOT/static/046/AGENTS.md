# TS-46: Distributed Data and Caching

<!-- 📝 DRAFT -->

<!--
Compact version of TS-46 for AI agents.

Apply when designing or reviewing caches, replicas, and concurrent writes. You
SHOULD consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT assume a replica is current. You SHOULD flag unclear ownership,
freshness limits, or conflict policies for clarification.

Source: https://kieranpotts.com/standards/046
-->

Distributing data across services, processes, or machines can improve
availability and speed.

Each copy of data raises questions of authority, consistency, and concurrent
updates.

A cache places a copy near its readers, to make reads faster or cheaper.

## Caching tradeoffs

Teams SHOULD document why each cache layer is worth the memory, stale reads,
added complexity, and difficulty of profiling and debugging.

## Factors for caching

Caching is RECOMMENDED for frequent, expensive reads of stable data.

Critical interactions SHOULD feel instant.

Small, flat results under short keys SHOULD be cached, such as a page of
summaries, to limit serialization and memory costs.

Data that is unsafe to log SHOULD NOT be cached.

Sensitive entries SHOULD be scoped per user or session, encrypted where
possible, and expire quickly.

Caches SHOULD be bounded in size.

Teams SHOULD choose an eviction policy, such as least recently used (LRU) or
least frequently used (LFU).

Teams SHOULD monitor hit rates and eviction churn under load.

## Evaluating a cache

Teams SHOULD roughly estimate the value of a cache as access frequency ×
retrieval cost × stability.

A low factor undermines the case for caching.

Each key needs a benefit that users can feel.

Teams SHOULD design caches as explicitly as schemas or API contracts.

## Cache freshness

For frequent reads, time-to-live (TTL) is RECOMMENDED for stable data, and
explicit invalidation for volatile data.

For infrequent reads, TTL SHOULD NOT be used on stable data.

Volatile data SHOULD NOT be cached.

A cache MUST NOT supply writes to persistent storage.

A mutation MUST read the current record from the authoritative store.

Writes MUST reach the authoritative store first, and only then update or
invalidate caches.

Every cache layer SHOULD stay off the write path.

Writing back a modified stale object can silently undo newer changes.

## Distributed writes

Write-ahead logging records changes durably before they are applied, but alone
cannot reconcile conflicting updates.

Pessimistic locking serializes writers for consistency, at the cost of
contention, latency, and deadlock risk.

Optimistic concurrency conditions writes on the version that was read.

With optimistic concurrency, one writer succeeds per version, and clients
handle conflicts, merges, and retries.
