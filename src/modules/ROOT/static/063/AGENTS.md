# TS-63: URL Design

<!-- 📝 DRAFT -->

<!--
Compact version of TS-63 for AI agents.

Apply when designing or changing URLs for websites, web applications, and HTTP
APIs. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT assume resource identity, deployment domains, or redirect
destinations. You SHOULD flag ambiguous URL contracts for clarification.

Source: https://kieranpotts.com/standards/063
-->

URLs form a user interface for people and API clients.

Teams SHOULD make addresses readable, predictable, durable, and shareable.

## Anatomy of a URL

RFC 3986 defines URL grammar, and the WHATWG standard defines browser parsing.

Production MUST use HTTPS.

Links and documentation SHOULD use HTTPS too.

URLs SHOULD omit default ports.

Services SHOULD NOT use nonstandard production ports.

Scheme and host ignore case.

Scheme and host ignore case, but SHOULD be lowercase.

Paths, queries, and fragments are case-sensitive, except for the hex case of
percent-encoding.

Authors SHOULD write path segments and parameter names in lowercase.

## Path design

Paths SHOULD use meaningful lowercase words and digits, with hyphen separators.

Human-facing URLs SHOULD NOT contain implementation details or opaque codes.

Teams SHOULD minimize depth: typically up to three or four segments for
websites, and five or six for hierarchical APIs.

Canonical paths SHOULD reserve trailing slashes for collections.

Services SHOULD accept either spelling without redirecting.

Paths SHOULD omit extensions, unless meaningful for downloads or format
variants.

Identifiers SHOULD come last.

Sequential IDs MAY be used.

Readable slugs are RECOMMENDED for people.

## Query strings

Paths identify resources, including distinct collections such as
`/categories/web/articles`.

Queries control selection, sorting, pagination, and representation.

Query names SHOULD be short, descriptive, and lowercase, with consistent
separators, preferably hyphens.

Teams SHOULD choose one boolean convention: flags or explicit values.

`?verbose=true` is RECOMMENDED for APIs.

Reserved characters in query data MUST be percent-encoded.

Spaces SHOULD be encoded as `+` in form encoding, and as `%20` elsewhere.

Services SHOULD accept both.

## Fragments

Fragments stay on the client.

HTML SHOULD use heading-based or explicit, stable IDs for fragments.

APIs SHOULD NOT depend on fragments for request parameters.

## Permanence

Published URLs SHOULD resolve for the lifetime of the resource.

Paths SHOULD NOT contain technology, organizational changes, or incidental
dates.

Intrinsic dates, such as daily archives, are appropriate.

Website URLs SHOULD be preserved through edits.

Breaking API changes SHOULD be versioned in the path, per TS-21 (HTTP APIs).

Moved resources SHOULD have indefinite `301 Moved Permanently` redirects.

Permanently removed resources without replacements MAY return `410 Gone`.

## Pre-production environments

Pre-production SHOULD NOT be publicly addressable.

Teams SHOULD resolve codenames with environment-specific, nonstandard suffixes
through internal DNS, or local `hosts` entries.

Teams SHOULD NOT use `.dev`, which is a real, HTTPS-only domain.
