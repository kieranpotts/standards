# TS-44: Non-Relational (NoSQL) Databases

<!--
Compact version of TS-44 for AI agents.

Apply when choosing, modeling, or operating non-relational databases for a
service. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not invent access frequencies, write volumes, or consistency guarantees. Flag
missing or ambiguous workload and recovery requirements for clarification.

Source: https://kieranpotts.com/standards/044
-->

NoSQL covers multiple non-relational models. Choose a model by access pattern
before selecting a vendor. TS-43 covers relational alternatives and consistency
theory, TS-46 distributed data and TS-45 migrations.

## Data models

Use key-value stores for known-key lookups such as sessions and caches. Values
are opaque so querying other fields may need scans or separate indexes. Document
engines index fields within semi-structured aggregates such as orders containing
line items.

Wide-column stores organize sparse rows by key and column family. They suit
heavy writes and predictable queries such as time series. Graph databases favor
multi-hop relationship traversal for recommendations or permissions. Use search
engines as secondary indexes for text, ranking and facets. Never rely on one
alone for irreplaceable data.

## Schema and modeling

Enumerate queries and frequencies first. Design for dominant reads and writes.
Embed bounded related data always read with its parent and never queried
separately. Reference shared, large, unbounded or independently accessed data to
simplify updates at the cost of extra lookups.

Duplication MUST deliberately benefit a known important read. Keep all copies
synchronized, including tables shaped for different queries. Group data
requiring atomic updates within one aggregate, often the engine's atomicity
boundary.

## Consistency and replication

Tune replica acknowledgments per operation where possible. More acknowledgments
improve consistency at the cost of latency and partition availability. Prefer
session guarantees when clients only need to see their own writes, using a
consistent replica or overlapping quorums.

Leader-follower replication simplifies ordering but concentrates writes and
requires failover. Multi-leader and leaderless deployments improve partition
tolerance while introducing concurrent writes. Design for rare or mergeable
conflicts, such as append-only updates. Vector clocks detect concurrent changes
for application resolution. Merge deterministically where possible. Use
last-write-wins only if losing an update is harmless.

## Selecting a database

Keep persistence behind each service API. Weigh the operating, monitoring,
backup, security and staffing cost of every additional engine (REQUIRED). Avoid
adding a technology for marginal gains when an existing one fits adequately.

Consider NoSQL for genuinely variable records, predictable lookups, current
write scaling needs beyond a relational primary or relationship traversal.
Prefer relational defaults for stable schemas, ad hoc queries or strict
cross-entity transactions.

Compare consistency guarantees, shard placement and scaling, driver maturity,
operational experience, then support for every required query, filter and
ordering.

## Operational considerations

Create indexes for every identified field or combination before its query enters
production (REQUIRED). Match composite and sort keys to actual filter and
ordering combinations.

Databases MUST have backup and point-in-time recovery strategies independent of
replication, which propagates accidental corruption too. Monitor replication
lag, hot partitions or keys, storage and compaction.

Applications still impose an implicit schema. New readers MUST handle existing
records correctly until older shapes migrate or expire. Treat rewriting stored
records as a migration.
