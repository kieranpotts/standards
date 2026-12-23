# TS-11: Versioning

<!-- 📝 DRAFT -->

<!--
Compact version of TS-11 for AI agents.

Apply when selecting release identifiers, calculating version bumps or tagging
distributed software. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent compatibility commitments or experimental status. You SHOULD
flag unclear consumer impact and release history for clarification.

Source: https://kieranpotts.com/standards/011
-->

Components that others consume SHOULD use a consistent versioning scheme.

Version identifiers communicate change, and bind source revisions to released
artifacts.

## Choosing a versioning scheme

Semantic Versioning (SemVer) SHOULD be the default, particularly for stable
public contracts.

Calendar Versioning (CalVer) is RECOMMENDED when timing matters most and
compatibility commitments are softer.

Separate audiences MAY use different schemes.

Where two schemes are used, both identifiers MUST map unambiguously to the same
tag and artifact.

## Semantic versioning

TS-11 recommends SemVer 2.0.0, and defines project-specific rules for the
major, minor, and patch increments. The rules refer to commit types, which are
defined in TS-9 (Version Control).

A release SHOULD apply the highest matching bump.

Manual version selection MUST follow the same rules.

A major bump is for `BREAKING` changes. These include any change that requires
consumer action to avoid disruption, including configuration, GUI, or tooling
changes.

A minor bump is for compatible user-facing `behavior`, `fix`, and `quality`
changes, including bug fixes.

A patch bump is for internal `refactor`, `style`, `maintenance`, `chore`,
`create`, `update`, or `delete` changes.

`INCOMPAT` alone MUST NOT trigger a major bump. Commits are classified by
type.

Commits of type `step`, `version`, `merge`, and `revert`, and changelog-only
commits, are ignored.

Both sides of a revert within the same release are disregarded.

Explicitly opt-in experimental features MAY change incompatibly without a major
bump.

The instability of an experimental feature MUST be documented, visible on
discovery, and communicated in release notes.

Normal rules resume once the feature stabilizes.

A deprecation announcement is a minor change, and a removal is a major change.

Behavior MUST remain unchanged during the notice period.

## Calendar versioning

Date granularity SHOULD match the release cadence, for example `2025.07.14`.

Calendar versioning SHOULD NOT be combined with other schemes in one
identifier.

The same tagging, pre-release, and metadata rules apply.

## Tagging

Every release MUST have a permanent annotated Git tag prefixed by `v`, such as
`v1.2.3`.

The tag SHOULD be signed where commit signing is used.

The verified version commit SHOULD be tagged before the `ready` and `release`
trunks are promoted.

Annotated tags SHOULD be pushed explicitly, or with `--follow-tags`.

A published tag MUST NOT be moved, deleted, or recreated against another
commit.

Mistakes SHOULD be corrected with a new version.

Artifacts MUST share the tag identifier.

Published version strings MAY omit the `v` prefix.

## Version zero

Unstable `v0.x.x` builds SHOULD be reserved for previews and prototypes.

SemVer compliance is OPTIONAL for version zero.

Breaking changes MAY retain major version zero.

## Pre-release versions

A pre-release version SHOULD append a hyphen, a stage, a dot, and a zero-based
counter, for example `1.2.3-rc.0`.

The stage, such as alpha, beta, rc, canary, dev, or next, SHOULD be chosen
according to the pipeline and ecosystem.

Registry channel tags are separate metadata.

## Build metadata

Optional metadata after `+`, as in `1.2.3+sha.5114f85`, MAY identify a build or
source where traceability requires it.

Metadata MUST NOT affect version precedence.

## LTS releases

Long-term support (LTS) versions MAY append a space and `LTS` for display.

## Named releases

User-facing releases MAY supplement version numbers with names, such as
"Autumn 2025".
