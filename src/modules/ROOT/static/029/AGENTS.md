# TS-29: JSON Schema

<!--
Compact version of TS-29 for AI agents.

Apply when defining, composing, validating, publishing, or versioning JSON data
contracts. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not invent accepted values, schema identifiers, or validator behavior. Flag
uncertain compatibility and enforcement requirements for clarification.

Source: https://kieranpotts.com/standards/029
-->

JSON Schema describes and constrains JSON instances. Distinguish the language
draft from the version of the data model.

## Content type

Prefer `application/schema+json` over HTTP.

## Versions

Prefer Draft 2020-12 for new projects.

## Validation keywords

Prefer dedicated keywords over patterns. Declare types, fixed values with
`const`, and choices with `enum`. Bound string lengths, numeric ranges and
multiples, property counts, and array sizes. Specify required properties and
uniqueness explicitly.

## Applicator keywords

Compose subschemas with `allOf`, `anyOf`, `oneOf` for exclusive alternatives,
and `not`. Apply schemas to named, pattern-matched, or additional properties.
Use `prefixItems` for positional arrays, `items` for remaining elements, and
`contains` to require matches.

## Schema identification

Every document root MUST declare `$schema`. Externally referenced schemas also
require a root `$id`. Omit IDs on inline-only schemas. Use `$comment` for
author notes, `$defs` for local reuse, and `$anchor` for stable named
references. Avoid dynamic references for ordinary reuse. Custom metaschemas are
discouraged and MUST declare root `$vocabulary` with required or optional
flags.

## Unevaluated keywords

For composed schemas, prefer closing objects with
`unevaluatedProperties: false` to account for properties evaluated through
other subschemas. Use `unevaluatedItems` similarly for arrays.

## Conditional validation

Use `if` to select `then` or `else`. Either branch MAY be omitted. Prefer
`dependentRequired` for accompanying properties and `dependentSchemas` for
whole-object rules triggered by presence.

## Annotations

Publish titles, descriptions, examples, and applicable defaults. Defaults do
not insert data. Signal retirement with `deprecated` and directional use with
`readOnly` or `writeOnly`.

## Format

Document whether formats are enforced. Draft 2020-12 treats them as annotations
by default. For portable enforcement, declare Format Assertion in a custom
metaschema or validate independently.

## Content keywords

Describe encoded strings with `contentEncoding`, `contentMediaType`, and
`contentSchema`. Treat them as annotations.

## Cross-references

Prefer one snake_case file per entity with suffix .schema.json. Use `$ref` to
share structures and resolve external references at build time for consumers.

## JSON Hyper-Schema

Use a small consistent set of registered link relations, including self where
relevant. Provide enough links for navigation, simple URI templates, required
variables, template pointers, target schemas and hints, and readable titles.

## OpenAPI

OpenAPI adds HTTP-specific concepts for describing resource APIs.

## JSON-LD (JSON for Linked Data)

Use `@context` and `@type` to link entities to shared vocabulary. Reuse
Schema.org where suitable.

## JSON Pointer

Prefer slash-separated paths with zero-based array indexes. Empty string
identifies the document. Escape tilde as `~0` and slash as `~1`. Avoid special
characters in names. Prefer JSON Patch for partial updates using add, remove,
replace, move, copy, and test.

## JSON Type Definition (JTD)

Prefer JSON Schema generally. Migrate only when constraints fit JTD without
loss. Choose exactly one form per schema from empty, type, enum, elements,
properties/optionalProperties, values, discriminator, or ref. Objects default
closed. Allow nullable and metadata. References MUST target root definitions in
the same document.

## Schema versioning

Version durable models explicitly. Change in place only when every previously
valid instance remains valid. Publish breaking changes under new IDs and carry
the version in data.

## Best practices

Centralize shared types. Validate schemas against metaschemas and test
representative instances in CI. Use consistent names, plural homogeneous
arrays, singular names otherwise, shallow linked models, and companion
documentation.

## Modeling patterns

Use strings for money, structured phone numbers unless display-only, and
vendor-prefixed custom formats. Share error and envelope schemas with stable
error codes, messages, and appropriate details.

## Useful links

Consider Hyperjump for validation and SchemaStore for configuration schemas.
Prefer established validators such as Ajv, Python jsonschema, and Go's
santhosh-tekuri/jsonschema. Avoid substituting Joi or Zod where portability
matters.
