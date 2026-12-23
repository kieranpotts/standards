# TS-43: Relational Databases and SQL

<!-- 📝 DRAFT -->

<!--
Compact version of TS-43 for AI agents.

Apply when designing relational schemas, distributing data, writing SQL, or
reviewing manual database changes. You SHOULD consult the full standard for
details, examples, and exceptions. The full standard takes precedence over this
summary.

You MUST NOT invent dialect capabilities, key semantics, or production
identifiers. You SHOULD flag missing or ambiguous consistency and rollback
requirements for clarification.

Source: https://kieranpotts.com/standards/043
-->

TS-43 covers relational databases across engines.

Teams SHOULD check dialect-specific behavior before using engine-specific
syntax, or relying on a particular query plan.

## Sharding

Horizontal partitions split rows, and vertical partitions split columns.

Teams SHOULD choose range, hash, or composite shard keys around common queries,
data distribution, and growth.

Teams SHOULD balance load and minimize cross-shard joins and transactions.

Teams SHOULD account for consistency trade-offs.

Routing SHOULD be fast and reliable, in the application, middleware, or
database.

## SQL style and formatting

SQL SHOULD NOT contain redundant clauses, quotes, or parentheses.

Reserved words SHOULD be uppercase, and full standard forms preferred.

Root keywords SHOULD be right-aligned, and details left-aligned, across a
vertical space.

Clauses, joins, `AND` and `OR` conditions, statements.

Long list items SHOULD each be on separate lines.

Joins SHOULD be indented on the detail side.

Subqueries SHOULD have their own alignment, and close on a separate aligned
line.

`=` SHOULD have spaces around it.

Commas SHOULD be followed by a space.

SQL SHOULD NOT pad inside parentheses or before punctuation.

Logical sections SHOULD be grouped with blank lines.

Unclear intent SHOULD be explained with a `/* ... */` comment.

Alternatively, unclear intent MAY be explained with a separate `--` comment with
a space after the marker.

## Naming conventions

`snake_case` SHOULD be the default, unless established conventions differ.

Names MUST start with a letter.

Names MUST use only letters, digits, and single separating underscores.

Names MUST NOT end in underscores.

Meaningful, unquoted names under 30 characters are RECOMMENDED.

Names SHOULD NOT use reserved words, obscure abbreviations, or Hungarian
prefixes.

Collective nouns are RECOMMENDED for tables.

Singular lowercase nouns for columns, though proper nouns MAY be used.

A table and a column MUST NOT have the same name.

Names SHOULD describe join relationships.

Lookup tables SHOULD be suffixed `_lookup`.

Column names SHOULD use descriptive suffixes such as `_id`, `_status`,
`_total`, `_num`, `_name`, `_seq`, `_date`, `_tally`, `_size`, and `_addr`.

Where suffixes are insufficient, teams MAY consider
`<type>_<subject>_<modifier>`, with an optional modifier.

Prefixes such as `id`, `uuid`, `is`, `n`, `dt`, `tm`.

`cat` MUST each imply one consistent format across tables.

Aliases SHOULD use `AS`.

Aliases MUST relate clearly to their objects.

Initials with numeric disambiguation are RECOMMENDED for aliases.

Computed fields SHOULD be named like stored columns.

Procedure names MUST contain a verb.

## Indexes

Tables that are expected to exceed a few rows SHOULD be indexed.

Indexes SHOULD match common queries, with the highest-cardinality field first,
per TS-43.

## Columns, keys, and schema definition

Applicable columns SHOULD be ordered as: `id`, `uuid`, `logged_at`,
foreign keys in alphabetical order, logical groups, `created_at`, `updated_at`,
and `deleted_at`.

Every table MUST have a key.

A primary key SHOULD be added when justified.

UUIDs are RECOMMENDED for distributed generation, and auto-incrementing
integers for compact foreign-key targets.

`id` SHOULD be reserved for the primary key, with qualified names allowed for
composite or aggregate keys.

Keys SHOULD be stable, consistently typed, and verifiable.

Relations SHOULD be modeled directly.

Designs SHOULD NOT use entity-attribute-value or inherited object hierarchies.

Defaults MUST match column types.

Definitions SHOULD put primary keys first, column constraints near their
fields, and table constraints last.

Constraints SHOULD have descriptive names, except where generated key names
suffice.

`CHECK` clauses SHOULD be separate.

`CHECK` clauses SHOULD enforce patterns and ranges.

`ON DELETE` SHOULD come before `ON UPDATE`.

Deletion SHOULD be restricted for independent entities, cascaded for dependent
rows, and set to null for optional references.

Default fallback SHOULD be used sparingly.

Sentinel IDs SHOULD be avoided.

Teams SHOULD check the engine's syntax for removing constraints and indexes.

## Data types

Portable types and consistent units are RECOMMENDED.

Text SHOULD use `CHAR`, `CLOB`, or `VARCHAR`.

Bytes SHOULD use dedicated binary types.

Precise values SHOULD use `NUMERIC` or `DECIMAL`.

Floating point SHOULD be used only where approximation is acceptable.

ISO 8601 components SHOULD match `DATE`, `TIME`, and `TIMESTAMP`.

Timestamps SHOULD NOT be used for calendar-only dates.

## Joins and queries

Inner joins require matches.

Left and right joins preserve one side, and can find missing matches with
`IS NULL`.

Cross joins produce every pair.

`USING` SHOULD be used for matching column names.

Many-to-many links SHOULD be modeled with a composite key of both foreign
keys.

Teams SHOULD consider the cost of a join versus a subquery.

Queries SHOULD paginate with limits and offsets.

Totals SHOULD be obtained separately, with matching filters.

Teams SHOULD either invalidate cached counts on change, or weigh vendor
optimizations.

`BETWEEN`, `IN`, `CASE`.

Standard functions are RECOMMENDED.

Teams SHOULD reconsider schemas that force unions or temporary tables.

Code SHOULD NOT issue an immediate, separate read after a write, because
replicas can lag.

Code SHOULD return written values directly, or read the primary.

## Transactions and consistency

Transactions SHOULD protect atomicity, consistency, isolation, and durability
(ACID).

BASE (basically available, soft state, eventual consistency) favors
availability, with eventual convergence.

Teams SHOULD choose between them according to the failures they can tolerate
under partition.

Databases use locking or multiversion concurrency control.

Write-ahead logs support recovery.

Distributed two-phase commit requires all participants to prepare before
committing.

Teams SHOULD choose the weakest safe isolation level.

Read uncommitted permits dirty reads, read committed permits non-repeatable
reads, and repeatable read can permit phantoms.

`SERIALIZABLE` SHOULD be used for sensitive check-then-write races.

An aborted transaction SHOULD be retried in its entirety, where safe.

Invariants, such as uniqueness, SHOULD also be enforced directly with
constraints.

## Manually executed SQL scripts

Data changes and migrations MUST include rollback scripts.

Other scripts SHOULD provide rollback scripts where possible.

Filenames MUST show the execution order.

Scripts MUST validate inputs first with `SELECT`.

Scripts MUST NOT assume common IDs across environments, or hard-code
environment-specific ones.

Manual `UPDATE` and `DELETE` statements MUST include `LIMIT` and at least two
predicates, even for primary keys.

Indexed filters are RECOMMENDED.

Afterward, operators SHOULD verify with `SELECT` that exactly the intended
changes were made.
