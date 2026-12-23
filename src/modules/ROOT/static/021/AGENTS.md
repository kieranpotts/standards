# TS-21: HTTP APIs

<!--
Compact version of TS-21 for AI agents.

Apply when designing, implementing, documenting, or evolving HTTP APIs. Consult
the full standard for details, examples, and exceptions. The full standard
takes precedence over this summary.

Do not invent resource ownership, authentication policies, or retry guarantees.
Flag unclear contracts and conflicting response rules for clarification.

Source: https://kieranpotts.com/standards/021
-->

Model resources with REST conventions and add actions where they simplify
client integration. TS-20 covers network services generally.

## General design principles

Prefer stateless, uniform, cacheable interactions and layered services. Full
hypermedia navigation is optional. Keep contracts stable, discoverable,
reusable, and independent of implementation. Services MUST respect domain
ownership and integrate through other domains' APIs. Emit strictly conforming
responses and prefer strict request validation.

## Authentication and authorization

Implement both even internally. Secured endpoints MUST use supported schemes
over encrypted connections. Prefer OAuth 2.0 for delegated access. Basic MAY
suit simple internal or machine integrations. Use TLS 1.2+ for both. Prefer
`X-Api-Key` for keys. Keys MUST expire and be revocable. Never commit outbound
keys.

## Security

Validate and sanitize even trusted inputs. Keep PII out of URLs and internal
diagnostics out of errors (REQUIRED).

## HTTP methods

Limit application methods to GET, HEAD, POST, PUT, PATCH, DELETE, and QUERY.
Keep GET, HEAD, and QUERY side-effect free. Pair GET with bodyless HEAD. Prefer
GET for URL-sized queries. For complex reads prefer POST unless QUERY works end
to end. QUERY cache keys MUST include the body.

## HTTP status codes

Return only documented, appropriate statuses. Keep 204 empty. Use 406 for
unacceptable representations, 415 for unsupported input types, and
`Retry-After` where appropriate for 429 and 503.

## URLs

Use SemVer (REQUIRED). Prefer `/v1/namespace/resource-types/id`,
customer-oriented noun namespaces, lowercase hyphenated nouns, plural
collections, and singular individual types. Document without trailing slashes,
accepting both forms without redirects. Stay under 2048 characters including
queries. Reject unparseably long URLs with 414.

## Collections

Exclude unauthorized resources. Partial representations are allowed. Paginate
large sets. Validate `page` and `per_page`, defaulting to page 1 and a
documented size. Return 200 with empty results beyond range. Preserve
parameters in navigation links. Omit first/last links with `page_token` and
previous on page one. Make expensive totals opt-in.

Prefer repeated singular filters. For justified plural lists, separate by
commas and document escaping. Use `q`, `start_time`/`end_time` or
field-specific time bounds, and `sort_by`/`sort_order`. Document sort defaults.
Pagination recommends 400 for invalid values while collection statuses say “404
Bad Request”.

Prefer atomic homogeneous bulk actions with `items` and ordered results.
Document atomicity and consistent error pointers. Partial batches suggest 200
with item errors, conflicting with the general ban on errors in 2xx bodies. Use
202 for asynchronous acceptance.

## Resources

Use domain-owned IDs, never database sequences. Prefer globally unique UUIDs.
Scope child lookups to parents. Return 200 when found and normally 404
otherwise. Advertise supported byte ranges via `Accept-Ranges: bytes`.

POST creation requires server IDs, PUT creation client IDs. Return 201 with the
representation and body self link. Minimize required inputs. Ignore calculated
fields on PUT and expect omission on POST and PATCH.

PUT replaces. PATCH partially updates. Document partial, Merge Patch, or JSON
Patch formats. Return 400 for invalid updates. Updates normally return 204,
despite the general header guidance favoring full representations. DELETE
requests MUST omit bodies and successful deletions MUST return 204 even on
repeats.

Prefer multipart form data for standalone files and return metadata. Combine
files and related data using multipart mixed or related.

## Sub-resources and sub-collections

Prefer top-level resources. Name child types explicitly between IDs. Manage
unique singleton components through their parent.

## Safeness and idempotency

GET, HEAD, PUT, and DELETE MUST be idempotent. Strongly prefer idempotent
PATCH. Favor naturally repeatable operations and defer external work where
possible.

Key mutations as needed using unique client IDs, preferably UUIDv4 in
`X-Request-Id`. Echo keys there. Atomically lock under SERIALIZABLE isolation.
Return 409 for active attempts, 422 for changed inputs, and replay completed
responses including failures. Release failed locks where appropriate.

Genuinely non-idempotent work requires durable phases. Commit local changes
with recovery points between external mutations, including queue writes. Resume
forward from checkpoints. Record indeterminate unprotected external failures as
permanent unless explicitly safe to retry. Complete abandoned requests and reap
old keys, initially around 72 hours.

## Actions

Use POST except GET for read-only retrieval. Prefer terminal verb-first
lowerCamelCase names under `actions`. Namespace actions MUST stay within their
domain. Place cross-domain actions at root. Make composite actions atomic and
link affected resources. Reify useful histories and paginate complex POST
searches.

## Asynchronous operations

Prefer synchronous processing. For long tasks return 202 with discoverable
status links. On completion redirect status checks for creation via 303 and
`Location`. Consider a shared webhook and paginated `/operations`. Operation
GET MUST expose `status` (not_started, running, succeeded, failed),
`create_time`, `update_time`, and progress when estimable. Optional
cancellation via DELETE MUST be idempotent.

## Concurrency control

Use ETags and `If-Match`, documenting omission behavior. On 412 refetch and
reconcile with bounded retries. Honor supported `If-None-Match` with 304 for
unchanged content.

## Health check endpoints

Prefer an unversioned root health endpoint. Return `application/health+json`
with `status` of pass or warn for 2xx/3xx and fail for 4xx/5xx. Consider
one-hour caching.

## Headers

Handle names case-insensitively. Include GMT Date on all responses,
Content-Type for bodies, and UTF-8 for text. Negotiate Accept and indicate
language. Prefer X-prefixed custom names. Forward relevant custom context
downstream. Provide caching guidance. Keep hypermedia in bodies, never Link
headers.

Browser APIs MUST handle Origin on every applicable response and match OPTIONS
preflights. Document supported Prefer consistency choices and defaults. Report
applied preferences. Avoid combining minimal returns with `fields`.

## Payloads

Prefer JSON Schema 2020-12, lower_snake_case, plural arrays, unprefixed
booleans, uppercase underscore enum values, bounded strings and arrays, signed
32-bit integers, and strings for decimals or larger integers. Omit absent
fields. Keep business objects extensible. Prefer allOf and readOnly. Clients
MUST tolerate evolving values and ignore member order.

The suggested nonempty response envelope requires `resources` (possibly empty),
grouping `items` by namespaced type. Each item needs `id`. Support attributes,
metadata, related resources in the same container, and links with lowercase
`rel` and absolute opaque `href`. Document expandable relations.

Reserve 2xx for success. Remap dependency errors. Use 400 for invalid input,
422 for semantic failures. JSON errors need `name`, `debug_id`, and
problem-focused `message`. Include links and provide `details` for 4xx with
issue, value, and field (JSON Pointer or parameter name with path/query
location). Maintain shared error catalogs, declarations, and examples. The
error schema enforces fewer fields than the prose.

## Versioning and managing breaking changes

Preserve accepted values, required parameters, types, methods, statuses, and
meanings. Add optional fields without changing defaults. Clients MUST ignore
unknown response fields. Servers SHOULD reject unknown request fields with 400.

Document lifecycle (planned, beta, live, deprecated, retired). Justify breaking
changes and release a new major with migration support. Prefer one live version
and a published deprecation window before retirement. Unused live or deprecated
versions MAY retire immediately. Retire superseded minors directly.

Highlight deprecated elements in specifications using TS-21's `x-deprecated`
schemas. Signal affected exchanges by custom response header. Clients MUST NOT
act on its value. Support elements throughout the major version or until
unused.

## Documentation and interface definition

Document thoroughly. Version an executable interface definition alongside
implementation. Choose design-first or verify code-generated definitions
against behavior.

## Common types

Share types. Money requires ISO 4217 `currency_code` and string `value`. Prefer
decimal percentage strings in percentage units. Use ISO 3166-1 alpha-2
countries, BCP 47 languages, and international address components. Return RFC
3339 timestamps in UTC. Never infer zones from offsets. Preserve zone-free
local dates, YYYY-MM months, and ISO 8601 durations and intervals.

## Alternative HTTP API styles

Consider HAL, JSON:API, Siren, Ion, OData, or JSON-LD for specialized
representations and JSON-RPC for action-heavy APIs.
