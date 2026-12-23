# TS-11: Versioning

<!--
Compact version of TS-11 for AI agents.

Apply when selecting release identifiers, calculating version bumps or tagging
distributed software. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent compatibility commitments or experimental status. Flag unclear
consumer impact and release history for clarification.

Source: https://kieranpotts.com/standards/011
-->

Use a consistent versioning scheme for components consumed by others. Version
identifiers communicate change and bind source revisions to released artifacts.

## Choosing a versioning scheme

Default to Semantic Versioning (SemVer), particularly for stable public
contracts. Prefer Calendar Versioning (CalVer) when timing matters most and
compatibility commitments are softer. Separate audiences MAY use different
schemes, but both identifiers MUST map unambiguously to the same tag and
artifact.

## Semantic versioning

TS-11 recommends SemVer 2.0.0 and defines these project-specific increments for
major, minor and patch. Apply the highest matching bump. Manual selection MUST
follow the same rules.

- Major for `BREAKING`. Include any change requiring consumer action to avoid
  disruption, including configuration, GUI or tooling changes.
- Minor for compatible user-facing `behavior`, `fix` and `quality` changes,
  including bug fixes.
- Patch for internal `refactor`, `style`, `maintenance`, `chore`, `create`,
  `update` or `delete` changes.

`INCOMPAT` alone MUST NOT trigger a major bump. Classify by type. Ignore `step`,
`version`, `merge`, `revert` and changelog-only commits. Disregard both sides of
a same-release revert.

Explicitly opt-in experimental features MAY change incompatibly without a major
bump. Instability MUST be documented, visible on discovery and communicated in
release notes. Normal rules resume at stabilization. Deprecation announcements
are minor, removals major. Behavior MUST remain unchanged during notice.

## Calendar versioning

Match date granularity to cadence, for example `2025.07.14`. Avoid combining
schemes in one identifier. Apply the same tagging, pre-release and metadata
rules.

## Tagging

Every release MUST have a permanent annotated Git tag prefixed by `v`, such as
`v1.2.3`. Sign where commit signing is used. Tag the verified version commit
before promoting readiness and release trunks. Push annotated tags explicitly or
with `--follow-tags`.

Published tags MUST NOT move, be deleted or be recreated against another commit.
Correct mistakes with a new version. Artifacts MUST share the tag identifier.
Published version strings MAY omit the prefix.

## Version zero

Reserve unstable `v0.x.x` builds for previews and prototypes. SemVer compliance
is optional and breaking changes MAY retain major zero.

## Pre-release versions

Append a hyphen, stage, dot and zero-based counter, for example `1.2.3-rc.0`.
Choose alpha, beta, rc, canary, dev or next according to pipeline and ecosystem.
Registry channel tags are separate metadata.

## Build metadata

Optional metadata after `+`, as in `1.2.3+sha.5114f85`, can identify a build or
source when traceability requires it. Metadata MUST NOT affect precedence.

## LTS releases

Long-term support versions MAY append a space and `LTS` for display.

## Named releases

User-facing releases MAY supplement version numbers with names such as “Autumn
2025”.
