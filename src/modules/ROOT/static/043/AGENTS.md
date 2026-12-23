# TS-43: Relational Databases and SQL

<!--
Compact version of TS-43 for AI agents.

Apply when designing relational schemas, distributing data, writing SQL, or
reviewing manual database changes. Consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

Do not invent dialect capabilities, key semantics, or production identifiers.
Flag missing or ambiguous consistency and rollback requirements for
clarification.

Source: https://kieranpotts.com/standards/043
-->

TS-43 covers relational databases across engines. Check dialect-specific
behavior before using engine-specific syntax or relying on a particular query
plan.

## Sharding

Horizontal partitions split rows, vertical partitions split columns. Choose
range, hash or composite shard keys around common queries, data distribution and
growth. Balance load, minimize cross-shard joins and transactions, and account
for consistency trade-offs. Route quickly and reliably in the application,
middleware or database.

## SQL style and formatting

Remove redundant clauses, quotes and parentheses. Uppercase reserved words and
prefer full standard forms. Right-align root keywords and left-align details
across a vertical space. Place clauses, joins, `AND` and `OR` conditions,
statements and long list items on separate lines. Indent joins on the detail
side. Give subqueries their own alignment and close on a separate aligned line.

Space around `=` and after commas. Avoid padding inside parentheses or before
punctuation. Group logical sections with blank lines. Explain unclear intent
with `/* ... */` or a separate `--` comment with a space after the marker.

## Naming conventions

Default to `snake_case` unless established conventions differ. Names MUST start
with a letter, use only letters, digits and single separating underscores, and
never end in underscores. Prefer meaningful unquoted names under 30 characters,
avoiding reserved words, obscure abbreviations and Hungarian prefixes.

Prefer collective table nouns and singular lowercase columns, allowing proper
nouns. Never give both the same name. Describe join relationships and suffix
lookup tables `_lookup`. Use descriptive column suffixes such as `_id`,
`_status`, `_total`, `_num`, `_name`, `_seq`, `_date`, `_tally`, `_size` and
`_addr`.

Where suffixes prove insufficient, consider `<type>_<subject>_<modifier>` with
optional modifier. Prefixes such as `id`, `uuid`, `is`, `n`, `dt`, `tm` and
`cat` MUST each imply one consistent format across tables.

Use `AS`. Aliases MUST relate clearly to their objects. Prefer initials with
numeric disambiguation. Name computed fields like stored columns. Procedure
names MUST contain a verb.

## Indexes

Index tables expected to exceed a few rows. Match common queries and put the
highest-cardinality field first per TS-43.

## Columns, keys, and schema definition

Order applicable columns as `id`, `uuid`, `logged_at`, alphabetical foreign
keys, logical groups, `created_at`, `updated_at`, `deleted_at`.

Every table MUST have a key. Add a primary key when justified. Prefer UUIDs for
distributed generation and auto-incrementing integers for compact foreign-key
targets. Reserve `id` for the primary key, allowing qualified names for
composite or aggregate keys. Choose stable, consistently typed, verifiable keys.

Model relations directly. Avoid entity-attribute-value and inherited object
hierarchies. Defaults MUST match column types. Put primary keys first, column
constraints near their fields and table constraints last. Name constraints
descriptively except where generated key names suffice. Separate `CHECK` clauses
and enforce patterns and ranges.

Order `ON DELETE` before `ON UPDATE`. Restrict deletion for independent
entities, cascade dependent rows, set optional references to null and use
default fallback sparingly. Avoid sentinel IDs. Check the engine's constraint
and index removal syntax.

## Data types

Prefer portable types and consistent units. Use `CHAR`, `CLOB` or `VARCHAR` for
text, dedicated binary types for bytes, `NUMERIC` or `DECIMAL` for precision and
floating point only where approximation is acceptable. Match ISO 8601 components
to `DATE`, `TIME` and `TIMESTAMP`. Avoid timestamps for calendar-only dates.

## Joins and queries

Inner joins require matches. Left and right joins preserve one side and can find
missing matches with `IS NULL`. Cross joins produce every pair. Use `USING` for
matching column names. Model many-to-many links with a composite key of both
foreign keys.

Consider join versus subquery cost. Paginate with limits and offsets. Obtain
totals separately with matching filters, invalidate cached counts on change or
weigh vendor optimizations. Prefer `BETWEEN`, `IN`, `CASE` and standard
functions. Reconsider schemas forcing unions or temporary tables.

Avoid immediate separate reads after writes because replicas can lag. Return
written values directly or read the primary.

## Transactions and consistency

Protect atomicity, consistency, isolation and durability. BASE favors
availability with eventual convergence. Choose according to tolerable failures
under partition. Use database locking or multiversion concurrency control.
Write-ahead logs support recovery. Distributed two-phase commit requires all
participants to prepare before committing.

Choose the weakest safe isolation. Read uncommitted permits dirty reads, read
committed permits non-repeatable reads and repeatable read can permit phantoms.
Use `SERIALIZABLE` for sensitive check-then-write races and retry entire aborted
transactions safely. Also enforce invariants such as uniqueness directly with
constraints.

## Manually executed SQL scripts

Data changes and migrations MUST include rollback scripts. Provide them for
other scripts where possible. Filenames MUST show execution order.

Validate inputs first with `SELECT` (REQUIRED). Never assume common IDs across
environments or hard-code environment-specific ones. Manual `UPDATE` and
`DELETE` statements MUST include `LIMIT` and at least two predicates, even for
primary keys. Prefer indexed filters and verify exactly the intended changes
afterward with `SELECT`.
