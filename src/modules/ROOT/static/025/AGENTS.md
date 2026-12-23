# TS-25: Technical Documentation

<!-- 📝 DRAFT -->

<!--
Compact version of TS-25 for AI agents.

Apply when planning, authoring, publishing, or maintaining technical
documentation. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent software behavior, ownership, or release history. You SHOULD
flag missing audiences, versions, and evidence for clarification.

Source: https://kieranpotts.com/standards/025
-->

Documentation serves different readers and changes at different rates.

Teams SHOULD choose a form, an audience, and an owner for each artifact.

TS-26 (Technical Writing Style Guide) covers prose.

## Types of documentation

Teams MUST distinguish user, architecture and design, process, operational,
onboarding, and historical material.

Separate artifacts and locations are RECOMMENDED for each type.

User documentation MUST stay synchronized with releases that affect the product
surface.

## Audiences

Each unit of documentation MUST address a specific audience.

Teams SHOULD distinguish maintainers, accountable codeowners, contributors,
newcomers, operators, and users.

Documentation SHOULD assume less prior knowledge for newcomers.

User guidance SHOULD be kept in the README.

Contributors and maintainers SHOULD be directed to CONTRIBUTING.

## Determining value

Teams SHOULD document the answers that stakeholders need but cannot quickly
find themselves.

Teams SHOULD prioritize recurring questions, support requests, and onboarding
obstacles.

## Location

Teams SHOULD favor expressive code, inline explanations, and adjacent
version-controlled documents.

Separate systems of record tend to drift.

## Docs-as-code

Writing SHOULD be integrated with development.

Lightweight markup SHOULD be reviewed alongside code.

Builds and publication SHOULD be automated.

Links and examples SHOULD be tested where practical.

DocOps applies operational practices to this workflow.

## Publications

Formats SHOULD be generated from one authoritative source per documentation
type.

Teams SHOULD provide discovery paths from repositories, registries, CLI help,
API references, and related material.

Publications SHOULD use stable URLs and linkable headings.

Deep links SHOULD be preserved across versions.

Publications SHOULD introduce prerequisites first.

Publications SHOULD NOT be truncated.

Published documentation MUST work with assistive technology, keyboard
navigation, magnification, and high contrast.

Publications SHOULD use semantic markup, alternative text, and cues beyond
color.

Presentation SHOULD be designed deliberately.

## Tooling

Teams SHOULD assess authoring and publishing tools for reviewability,
automation, versioning, discoverability, extensibility, and hosting.

Markdown or AsciiDoc is RECOMMENDED.

Generated reference material SHOULD be supplemented with handwritten rationale
and workflows.

## Ownership

Every type of documentation MUST have clear ownership.

Code owners SHOULD update reference material alongside behavior changes.

Records that cannot be maintained SHOULD be marked historical.

## Content

Each document MUST cover one narrow topic.

Each document MUST state unavoidable gaps up front.

Teams SHOULD remove stale material regularly.

Documents SHOULD order prerequisites before dependent material, support
scanning, use examples, and follow a consistent style guide.

Business logic MAY be repeated where readers need it.

Duplication SHOULD otherwise be minimized.

## READMEs

A README SHOULD orient readers with the purpose, maintenance status, minimum
setup, and common usage.

A README SHOULD link to deeper material.

A README MUST NOT duplicate separately maintained documentation.

## API documentation

API documentation SHOULD be generated from code where practical.

Handwritten descriptions MUST reflect actual behavior.

For each operation, documentation MUST specify inputs with types and
optionality, outputs, errors, and side effects.

## Diagrams

Diagrams SHOULD illustrate complex structures or flows.

Diagrams SHOULD be accompanied by equivalent prose.

Diagrams as code are RECOMMENDED.

Editable sources SHOULD be retained for opaque images where available.

## Changelogs

Changelogs SHOULD follow Keep a Changelog conventions.

Changelogs SHOULD group user-relevant changes by release, newest first, and
then by category.

Security updates SHOULD be separated.

Generation from structured history is OPTIONAL.

## Process artifacts

System documentation SHOULD describe the current software.

Proposals, plans.

Other process records MUST be separate from system documentation, preferably in
distinct locations.

## Embedded documentation

Teams SHOULD use microcopy, hints, contextual help, empty states, tours, and
progressive disclosure.

Clarity MUST come first.

Actions SHOULD be labeled consistently in user language, so that controls stand
alone.

Failures and recovery SHOULD be explained plainly, without blame.
