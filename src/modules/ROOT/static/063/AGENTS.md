# TS-63: URL Design

<!--
Compact version of TS-63 for AI agents.

Apply when designing or changing URLs for websites, web applications, and HTTP
APIs. Consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

Do not assume resource identity, deployment domains, or redirect destinations.
Flag ambiguous URL contracts for clarification.

Source: https://kieranpotts.com/standards/063
-->

URLs form a user interface for people and API clients. Make addresses readable,
predictable, durable, and shareable.

## Anatomy of a URL

Use RFC 3986 for grammar and the WHATWG standard for browser parsing.
Production requires HTTPS. Links and documentation SHOULD use it too. Omit
default ports. Services SHOULD avoid nonstandard production ports. Scheme and
host ignore case but SHOULD be lowercase. Treat paths, queries, and fragments
as case-sensitive except for percent-encoding hex case. Authors SHOULD write
path segments and parameter names in lowercase.

## Path design

Prefer meaningful lowercase words and digits with hyphen separators. Avoid
implementation details and opaque codes in human-facing URLs. Minimize depth,
typically up to three or four segments for websites and five or six for
hierarchical APIs.

Canonical paths SHOULD reserve trailing slashes for collections. Services
SHOULD accept either spelling without redirecting. Omit extensions unless
meaningful for downloads or format variants. Identifiers SHOULD come last.
Sequential IDs MAY be used but prefer readable slugs for people.

## Query strings

Paths identify resources, including distinct collections such as
`/categories/web/articles`. Queries control selection, sorting, pagination, and
representation. Use short descriptive lowercase names and consistent
separators, preferably hyphens. Choose one boolean convention, flags or
explicit values. Prefer `?verbose=true` for APIs.

Reserved characters in query data MUST be percent-encoded. Encode spaces as `+`
in form encoding and `%20` elsewhere. Services SHOULD accept both.

## Fragments

Fragments stay on the client. HTML SHOULD use heading-based or explicit stable
IDs. APIs SHOULD NOT depend on fragments for request parameters.

## Permanence

Published URLs SHOULD resolve for the resource's lifetime. Keep technology,
organizational changes, and incidental dates out of paths. Intrinsic dates such
as daily archives are appropriate. Preserve website URLs through edits. Version
breaking API changes in the path per TS-21.

Moved resources SHOULD have indefinite `301 Moved Permanently` redirects.
Permanently removed resources without replacements MAY return `410 Gone`.

## Pre-production environments

Pre-production SHOULD NOT be publicly addressable. Resolve codenames with
environment-specific nonstandard suffixes through internal DNS or local `hosts`
entries. Avoid `.dev`, a real HTTPS-only domain.
