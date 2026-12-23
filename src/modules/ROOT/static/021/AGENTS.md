# TS-21: HTTP APIs

<!-- 📝 DRAFT -->

<!--
Compact version of TS-21 for AI agents.

Apply when designing, implementing, documenting, or evolving HTTP APIs. You
SHOULD consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT invent resource ownership, authentication policies, or retry
guarantees. You SHOULD flag unclear contracts and conflicting response rules for
clarification.

Source: https://kieranpotts.com/standards/021
-->

HTTP APIs SHOULD model resources with REST conventions, and add actions where
they simplify client integration.

TS-20 (Network APIs) covers network services generally.

## General design principles

Interactions SHOULD be stateless, uniform, and cacheable.

Services SHOULD be layered.

Full hypermedia navigation is OPTIONAL.

Contracts SHOULD be stable, discoverable, reusable, and independent of
implementation.

Services MUST respect domain ownership.

Services MUST integrate through other domains' APIs.

Services SHOULD emit strictly conforming responses.

Strict request validation is RECOMMENDED.

## Authentication and authorization

Both authentication and authorization SHOULD be implemented, even internally.

Secured endpoints MUST use supported schemes over encrypted connections.

OAuth 2.0 is RECOMMENDED for delegated access.

Basic authentication MAY suit simple internal or machine integrations.

APIs SHOULD use TLS 1.2 or higher for both.

The `X-Api-Key` header is RECOMMENDED for API keys.

Keys MUST expire.

Keys MUST be revocable.

Outbound keys MUST NOT be committed to version control.

## Security

APIs SHOULD validate and sanitize all inputs, even trusted ones.

Personally identifiable information (PII) MUST NOT appear in URLs.

Internal diagnostics MUST NOT appear in errors.

## HTTP methods

Application methods SHOULD be limited to GET, HEAD, POST, PUT, PATCH, DELETE,
and QUERY.

GET, HEAD.

QUERY MUST be free of side effects.

GET SHOULD be paired with a bodyless HEAD.

GET is RECOMMENDED for queries that fit in a URL.

For complex reads, POST is RECOMMENDED unless QUERY works end to end.

QUERY cache keys MUST include the request body.

## HTTP status codes

APIs SHOULD return only documented, appropriate statuses.

A 204 response MUST be empty.

APIs SHOULD use 406 for unacceptable representations and 415 for unsupported
input types.

APIs SHOULD include `Retry-After` where appropriate for 429 and 503.

## URLs

APIs MUST use SemVer (semantic versioning) for versions.

The recommended URL form is `/v1/namespace/resource-types/id`.

Namespaces SHOULD be customer-oriented nouns.

Names SHOULD be lowercase, hyphenated nouns, plural for collections and
singular for individual types.

URLs SHOULD be documented without trailing slashes.

Both forms SHOULD be accepted without redirects.

URLs SHOULD stay under 2048 characters, including queries.

APIs SHOULD reject unparseably long URLs with 414.

## Collections

Collections SHOULD exclude unauthorized resources.

Collections MAY return partial representations.

Large sets SHOULD be paginated.

APIs SHOULD validate `page` and `per_page`, defaulting to page 1 and a
documented size.

A page beyond the range SHOULD return 200 with empty results.

Navigation links SHOULD preserve parameters.

Links SHOULD omit first and last when using `page_token`, and omit previous on
page one.

Expensive totals SHOULD be opt-in.

Repeated singular filters are RECOMMENDED.

Where plural lists are justified, values SHOULD be separated by commas, with
escaping documented.

APIs SHOULD use `q` for search, `start_time` and `end_time` or field-specific
time bounds, and `sort_by` and `sort_order` for sorting.

Sort defaults SHOULD be documented.

The standard's pagination guidance recommends 400 for invalid values, while its
collection statuses say "404 Bad Request". The two conflict, so teams SHOULD
clarify which applies.

Atomic, homogeneous bulk actions are RECOMMENDED, with `items` and ordered
results.

APIs SHOULD document atomicity and use consistent error pointers.

For partial batches, the standard suggests 200 with item errors. That
conflicts with the general rule against errors in 2xx bodies.

APIs SHOULD use 202 for asynchronous acceptance.

## Resources

Resource IDs SHOULD be domain-owned.

Resource IDs MUST NOT be database sequences.

Globally unique UUIDs are RECOMMENDED.

Child lookups SHOULD be scoped to their parents.

A lookup SHOULD return 200 when the resource is found, and normally 404
otherwise.

APIs SHOULD advertise supported byte ranges via `Accept-Ranges: bytes`.

Creation by POST requires server-assigned IDs, and creation by PUT requires
client-assigned IDs.

Creation SHOULD return 201 with the representation and a self link in the
body.

Required inputs SHOULD be minimized.

Servers SHOULD ignore calculated fields on PUT.

Clients SHOULD expect them to be omitted on POST and PATCH.

PUT replaces a resource, and PATCH updates it partially.

APIs SHOULD document whether partial update, Merge Patch, or JSON Patch formats
are supported.

Invalid updates SHOULD return 400.

Updates normally return 204. That differs from the general header guidance,
which favors returning full representations.

DELETE requests MUST omit bodies.

Successful deletions MUST return 204, even on repeats.

Multipart form data is RECOMMENDED for standalone files.

The response SHOULD return metadata.

Files and related data SHOULD be combined using multipart mixed or related.

## Sub-resources and sub-collections

Top-level resources are RECOMMENDED.

Child types SHOULD be named explicitly between IDs.

Unique singleton components SHOULD be managed through their parent.

## Safeness and idempotency

GET, HEAD, PUT.

DELETE MUST be idempotent.

Idempotent PATCH is strongly RECOMMENDED.

Teams SHOULD favor naturally repeatable operations, and defer external work
where possible.

Mutations SHOULD be keyed as needed, using unique client IDs, preferably
UUIDv4, in `X-Request-Id`.

Servers SHOULD echo keys in `X-Request-Id`.

Servers SHOULD lock atomically under SERIALIZABLE isolation.

Servers SHOULD return 409 for an active attempt with the same key, and 422 when
inputs changed.

Servers SHOULD replay completed responses, including failures.

Servers SHOULD release failed locks where appropriate.

Genuinely non-idempotent work requires durable phases.

Local changes SHOULD be committed with recovery points between external
mutations, including queue writes.

Processing SHOULD resume forward from checkpoints.

An indeterminate failure of an unprotected external call SHOULD be recorded as
permanent, unless it is explicitly safe to retry.

Servers SHOULD complete abandoned requests and reap old keys, initially after
around 72 hours.

## Actions

Actions SHOULD use POST, except GET for read-only retrieval.

Action names SHOULD be terminal, verb-first, lowerCamelCase names under
`actions`.

Namespace actions MUST stay within their domain.

Cross-domain actions SHOULD be placed at the root.

Composite actions SHOULD be atomic, and link affected resources.

Teams SHOULD reify useful histories, and paginate complex POST searches.

## Asynchronous operations

Synchronous processing is RECOMMENDED.

For long tasks, APIs SHOULD return 202 with discoverable status links.

On completion, status checks for creation SHOULD redirect via 303 and
`Location`.

APIs MAY offer a shared webhook and a paginated `/operations` collection.

An operation's GET response MUST expose `status`, which is one of
`not_started`, `running`, `succeeded`, or `failed`, plus `create_time` and
`update_time`, and progress when it can be estimated.

Cancellation via DELETE is OPTIONAL.

Where offered MUST be idempotent.

## Concurrency control

APIs SHOULD use ETags and `If-Match`, documenting the behavior when the header
is omitted.

On 412, clients SHOULD refetch and reconcile, with bounded retries.

Servers SHOULD honor supported `If-None-Match` with 304 for unchanged content.

## Health check endpoints

An unversioned root health endpoint is RECOMMENDED.

It SHOULD return `application/health+json`, with `status` of `pass` or `warn`
for 2xx and 3xx responses, and `fail` for 4xx and 5xx responses.

One-hour caching MAY be used.

## Headers

Header names SHOULD be handled case-insensitively.

Responses SHOULD include a GMT `Date` header on all responses, `Content-Type`
for bodies, and UTF-8 for text.

APIs SHOULD negotiate `Accept` and indicate language.

X-prefixed names are RECOMMENDED for custom headers.

APIs SHOULD forward relevant custom context downstream.

APIs SHOULD provide caching guidance.

Hypermedia SHOULD be kept in bodies, not in Link headers.

Browser APIs MUST handle `Origin` on every applicable response.

Browser APIs MUST match OPTIONS preflights.

APIs SHOULD document the supported `Prefer` consistency choices and defaults,
and report the preferences applied.

APIs SHOULD NOT combine minimal returns with `fields`.

## Payloads

JSON Schema 2020-12 is RECOMMENDED.

Payload conventions are RECOMMENDED as follows: `lower_snake_case` names,
plural names for arrays, booleans without prefixes, uppercase underscore enum
values, bounded strings and arrays, signed 32-bit integers, and strings for
decimals or larger integers.

Absent fields SHOULD be omitted.

Business objects SHOULD be extensible.

Schemas SHOULD prefer `allOf` and `readOnly`.

Clients MUST tolerate evolving values.

Clients MUST ignore member order.

The suggested nonempty response envelope requires `resources`, which may be
empty, grouping `items` by namespaced type.

Each item needs an `id`.

The envelope SHOULD support attributes, metadata, related resources in the
same container, and links with a lowercase `rel` and an absolute, opaque
`href`.

Expandable relations SHOULD be documented.

2xx statuses MUST be reserved for success.

Dependency errors SHOULD be remapped.

APIs SHOULD use 400 for invalid input and 422 for semantic failures.

JSON errors MUST include `name`, `debug_id`, and a problem-focused `message`.

Errors SHOULD include links.

4xx errors SHOULD provide `details`, with the issue, the value, and the field,
as a JSON Pointer or a parameter name with its path or query location.

Teams SHOULD maintain shared error catalogs, declarations, and examples.

The error schema enforces fewer fields than the prose describes.

## Versioning and managing breaking changes

Changes SHOULD preserve accepted values, required parameters, types, methods,
statuses, and meanings.

Optional fields MAY be added, without changing defaults.

Clients MUST ignore unknown response fields.

Servers SHOULD reject unknown request fields with 400.

Teams SHOULD document the lifecycle of each version: planned, beta, live,
deprecated, or retired.

Breaking changes MUST be justified, and released as a new major version with
migration support.

One live version is RECOMMENDED, with a published deprecation window before
retirement.

Unused live or deprecated versions MAY be retired immediately.

Superseded minor versions SHOULD be retired directly.

Specifications SHOULD highlight deprecated elements using the `x-deprecated`
schemas defined in TS-21.

APIs SHOULD signal affected exchanges with a custom response header.

Clients MUST NOT act on the value of that header.

Elements SHOULD be supported throughout the major version, or until they are
unused.

## Documentation and interface definition

APIs SHOULD be documented thoroughly.

An executable interface definition SHOULD be versioned alongside the
implementation.

Teams SHOULD choose design-first development, or verify code-generated
definitions against behavior.

## Common types

Types SHOULD be shared.

Money MUST use an ISO 4217 `currency_code` and a string `value`.

Percentages SHOULD be decimal strings, in percentage units.

APIs SHOULD use ISO 3166-1 alpha-2 country codes, BCP 47 language tags, and
international address components.

APIs SHOULD return RFC 3339 timestamps in UTC.

Time zones MUST NOT be inferred from offsets.

Zone-free local dates, `YYYY-MM` months.

ISO 8601 durations and intervals SHOULD be preserved as they are.

## Alternative HTTP API styles

Teams MAY consider HAL, JSON:API, Siren, Ion, OData, or JSON-LD for
specialized representations.

Teams MAY consider JSON-RPC for action-heavy APIs.
