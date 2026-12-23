# TS-29: JSON Schema

<!-- 📝 DRAFT -->

<!--
Compact version of TS-29 for AI agents.

Apply when defining, composing, validating, publishing, or versioning JSON data
contracts. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent accepted values, schema identifiers, or validator behavior.
You SHOULD flag uncertain compatibility and enforcement requirements for
clarification.

Source: https://kieranpotts.com/standards/029
-->

JSON Schema is a vocabulary for describing and constraining JSON instances.

Teams SHOULD distinguish the language draft from the version of the data model.

## Content type

Schemas SHOULD be served as `application/schema+json` over HTTP.

## Versions

Draft 2020-12 is RECOMMENDED for new projects.

## Validation keywords

Dedicated keywords SHOULD be preferred over patterns.

Schemas SHOULD declare types, fixed values with `const`, and choices with
`enum`.

Schemas SHOULD bound string lengths, numeric ranges and multiples, property
counts, and array sizes.

Schemas SHOULD specify required properties and uniqueness explicitly.

## Applicator keywords

Subschemas SHOULD be composed with `allOf`, `anyOf`, `oneOf` for exclusive
alternatives, and `not`.

Schemas SHOULD apply to named, pattern-matched, or additional properties.

`prefixItems` SHOULD be used for positional arrays, `items` for the remaining
elements, and `contains` to require matches.

## Schema identification

Every document root MUST declare `$schema`.

Externally referenced schemas MUST also declare a root `$id`.

Inline-only schemas SHOULD omit IDs.

`$comment` SHOULD be used for author notes, `$defs` for local reuse, and
`$anchor` for stable named references.

Dynamic references SHOULD NOT be used for ordinary reuse.

Custom metaschemas are NOT RECOMMENDED.

A custom metaschema MUST declare a root `$vocabulary`, with required or
optional flags.

## Unevaluated keywords

For composed schemas, closing objects with `unevaluatedProperties: false` is
RECOMMENDED, because it accounts for properties evaluated through other
subschemas.

`unevaluatedItems` SHOULD be used similarly for arrays.

## Conditional validation

`if` SHOULD select `then` or `else`.

Either branch MAY be omitted.

`dependentRequired` is RECOMMENDED for accompanying properties.

`dependentSchemas` is RECOMMENDED for whole-object rules triggered by
presence.

## Annotations

Schemas SHOULD publish titles, descriptions, examples, and applicable defaults.

Defaults do not insert data.

Schemas SHOULD signal retirement with `deprecated`, and directional use with
`readOnly` or `writeOnly`.

## Format

Schemas SHOULD document whether formats are enforced.

Draft 2020-12 treats formats as annotations by default.

For portable enforcement, teams SHOULD declare Format Assertion in a custom
metaschema, or validate independently.

## Content keywords

Encoded strings SHOULD be described with `contentEncoding`, `contentMediaType`,
and `contentSchema`.

These keywords are annotations.

## Cross-references

One snake_case file per entity, with the suffix `.schema.json`, is
RECOMMENDED.

`$ref` SHOULD be used to share structures.

External references SHOULD be resolved at build time for consumers.

## JSON Hyper-Schema

Hyper-Schema SHOULD use a small, consistent set of registered link relations,
including `self` where relevant.

Schemas SHOULD provide enough links for navigation, simple URI templates,
required variables, template pointers, target schemas and hints, and readable
titles.

## OpenAPI

OpenAPI adds HTTP-specific concepts for describing resource APIs.

## JSON-LD (JSON for Linked Data)

`@context` and `@type` SHOULD be used to link entities to shared vocabulary.

Schema.org SHOULD be reused where suitable.

## JSON Pointer

Slash-separated paths with zero-based array indexes are RECOMMENDED.

The empty string identifies the whole document.

A tilde MUST be escaped as `~0` and a slash as `~1`.

Names SHOULD NOT contain special characters.

JSON Patch is RECOMMENDED for partial updates, using add, remove, replace,
move, copy, and test operations.

## JSON Type Definition (JTD)

JSON Schema is RECOMMENDED in general.

Teams SHOULD migrate to JTD only when their constraints fit JTD without loss.

Each JTD schema MUST use exactly one form, from empty, type, enum, elements,
properties and optionalProperties, values, discriminator, or ref.

JTD objects default to closed.

Schemas MAY allow nullable and metadata.

References MUST target root definitions in the same document.

## Schema versioning

Durable models SHOULD be versioned explicitly.

A schema SHOULD change in place only when every previously valid instance
remains valid.

Breaking changes SHOULD be published under new IDs.

The version SHOULD be carried in the data.

## Best practices

Shared types SHOULD be centralized.

CI SHOULD validate schemas against their metaschemas, and test representative
instances.

Names SHOULD be consistent.

Homogeneous arrays SHOULD have plural names, and other properties singular
names.

Models SHOULD be shallow and linked, with companion documentation.

## Modeling patterns

Money SHOULD use strings.

Phone numbers SHOULD be structured, unless they are display-only.

Custom formats SHOULD be vendor-prefixed.

Error and envelope schemas SHOULD be shared, with stable error codes,
messages, and appropriate details.

## Useful links

Hyperjump MAY be considered for validation, and SchemaStore for configuration
schemas.

Established validators, such as Ajv, Python jsonschema.

Go's santhosh-tekuri/jsonschema, are RECOMMENDED.

Joi or Zod SHOULD NOT be substituted where portability matters.
