# TS-25: Technical Documentation

<!--
Compact version of TS-25 for AI agents.

Apply when planning, authoring, publishing, or maintaining technical
documentation. Consult the full standard for details, examples, and exceptions.
The full standard takes precedence over this summary.

Do not invent software behavior, ownership, or release history. Flag missing
audiences, versions, and evidence for clarification.

Source: https://kieranpotts.com/standards/025
-->

Documentation serves different readers and changes at different rates. Choose a
form, audience, and owner for each artifact. See TS-26 for prose.

## Types of documentation

Distinguish user, architecture and design, process, operational, onboarding,
and historical material (REQUIRED). Prefer separate artifacts and locations.
User documentation MUST stay synchronized with releases affecting the product
surface.

## Audiences

Each unit MUST address a specific audience. Distinguish maintainers,
accountable codeowners, contributors, newcomers, operators, and users. Assume
less prior knowledge for newcomers. Keep user guidance in the README and direct
contributors and maintainers to CONTRIBUTING.

## Determining value

Document answers stakeholders need but cannot quickly find themselves.
Prioritize recurring questions, support requests, and onboarding obstacles.

## Location

Favor expressive code, inline explanations, and adjacent version-controlled
documents. Separate systems of record tend to drift.

## Docs-as-code

Integrate writing with development. Review lightweight markup alongside code,
automate builds and publication, and test links and examples where practical.
DocOps applies operational practices to this workflow.

## Publications

Generate formats from one authoritative source per documentation type. Provide
discovery paths from repositories, registries, CLI help, API references, and
related material. Use stable URLs and linkable headings. Preserve deep links
across versions, introduce prerequisites first, and avoid truncation.

Published documentation MUST work with assistive technology, keyboard
navigation, magnification, and high contrast. Use semantic markup, alternative
text, and cues beyond color. Design presentation deliberately.

## Tooling

Assess authoring and publishing tools for reviewability, automation,
versioning, discoverability, extensibility, and hosting. Prefer Markdown or
AsciiDoc. Supplement generated reference material with handwritten rationale
and workflows.

## Ownership

Every type MUST have clear ownership. Code owners SHOULD update reference
material alongside behavior changes. Mark unmaintainable records historical.

## Content

Cover one narrow topic per document (REQUIRED). State unavoidable gaps up front
(REQUIRED). Remove stale material regularly. Order prerequisites before
dependent material, support scanning, use examples, and follow a consistent
style guide. Repeat business logic where readers need it while minimizing
duplication.

## READMEs

Orient readers with purpose, maintenance status, minimum setup, and common
usage. Link to deeper material. READMEs MUST NOT duplicate separately
maintained documentation.

## API documentation

Generate from code where practical. Handwritten descriptions MUST reflect
actual behavior. Specify inputs with types and optionality, outputs, errors,
and side effects per operation (REQUIRED).

## Diagrams

Illustrate complex structures or flows and supply equivalent prose. Prefer
diagrams as code. Retain editable sources for opaque images where available.

## Changelogs

Follow Keep a Changelog conventions. Group user-relevant changes by release,
newest first, then by category. Separate security updates. Generation from
structured history is optional.

## Process artifacts

Describe current software in system documentation. Separate proposals, plans,
and other process records from it (REQUIRED), preferably in distinct locations.

## Embedded documentation

Use microcopy, hints, contextual help, empty states, tours, and progressive
disclosure. Clarity MUST come first. Label actions consistently in user
language so controls stand alone. Explain failures and recovery plainly without
blame.
