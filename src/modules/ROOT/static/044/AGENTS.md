# TS-44: Non-Relational (NoSQL) Databases

<!-- 📝 DRAFT -->

<!--
Compact version of TS-44 for AI agents.

Apply when choosing, modeling, or operating non-relational databases for a
service. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent access frequencies, write volumes, or consistency
guarantees. You SHOULD flag missing or ambiguous workload and recovery
requirements for clarification.

Source: https://kieranpotts.com/standards/044
-->

NoSQL covers multiple non-relational data models.

Teams SHOULD choose a model by access pattern before selecting a vendor.

TS-43 (Relational Databases and SQL) covers relational alternatives and
consistency theory, TS-46 (Distributed Data and Caching) covers distributed
data, and TS-45 (Data Migrations) covers migrations.

## Data models

Key-value stores SHOULD be used for known-key lookups, such as sessions and
caches.

Values in a key-value store are opaque, so querying other fields may need scans
or separate indexes.

Document engines index fields within semi-structured aggregates, such as orders
containing line items.

Wide-column stores organize sparse rows by key and column family.

Wide-column stores suit heavy writes and predictable queries, such as time
series.

Graph databases favor multi-hop relationship traversal, for recommendations or
permissions.

Search engines SHOULD be used as secondary indexes for text, ranking, and
facets.

Teams MUST NOT rely on a search engine alone for irreplaceable data.

## Schema and modeling

Teams SHOULD enumerate queries and their frequencies first.

Designs SHOULD favor the dominant reads and writes.

Related data SHOULD be embedded if it is bounded, always read with its parent,
and never queried separately.

Data SHOULD be referenced if it is shared, large, unbounded, or accessed
independently, which simplifies updates at the cost of extra lookups.

Duplication MUST deliberately benefit a known, important read.

All copies SHOULD be kept synchronized, including tables shaped for different
queries.

Data that requires atomic updates SHOULD be grouped within one aggregate, often
the engine's atomicity boundary.

## Consistency and replication

Replica acknowledgments SHOULD be tuned per operation where possible.

More acknowledgments improve consistency, at the cost of latency and partition
availability.

Session guarantees are RECOMMENDED when clients only need to see their own
writes, using a consistent replica or overlapping quorums.

Leader-follower replication simplifies ordering, but concentrates writes and
requires failover.

Multi-leader and leaderless deployments improve partition tolerance, while
introducing concurrent writes.

Designs SHOULD make conflicts rare or mergeable, such as with append-only
updates.

Vector clocks detect concurrent changes, for resolution by the application.

Conflicts SHOULD be merged deterministically where possible.

Last-write-wins SHOULD be used only if losing an update is harmless.

## Selecting a database

Persistence SHOULD be kept behind each service API.

Teams MUST weigh the operating, monitoring, backup, security, and staffing cost
of every additional database engine.

Teams SHOULD NOT add a technology for marginal gains when an existing one fits
adequately.

NoSQL MAY be considered for genuinely variable records, predictable lookups,
current write scaling needs beyond a relational primary, or relationship
traversal.

Relational defaults are RECOMMENDED for stable schemas, ad hoc queries, or
strict cross-entity transactions.

Teams SHOULD compare consistency guarantees, shard placement and scaling,
driver maturity, and operational experience, and then support for every
required query, filter, and ordering.

## Operational considerations

Indexes MUST be created for every identified field or combination before its
query enters production.

Composite and sort keys SHOULD match the actual filter and ordering
combinations.

Databases MUST have backup and point-in-time recovery strategies that are
independent of replication, because replication propagates accidental
corruption too.

Teams SHOULD monitor replication lag, hot partitions or keys, storage, and
compaction.

Applications still impose an implicit schema.

New readers MUST handle existing records correctly, until older shapes migrate
or expire.

Rewriting stored records SHOULD be treated as a migration.
