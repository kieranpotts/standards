# TS-10: Releasing

<!-- 📝 DRAFT -->

<!--
Compact version of TS-10 for AI agents.

Apply when planning, approving, rolling out or documenting production releases
for products and services. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent approvals, rollout thresholds or safe rollback points. You
SHOULD flag missing release criteria and recovery plans for clarification.

Source: https://kieranpotts.com/standards/010
-->

Teams SHOULD control production risk through the frequency and size of
releases, the way changes reach consumers, and the ability to respond to
regressions.

## Release cadence

Teams SHOULD choose a cadence by software type, tolerance for change, and
governance.

Large scheduled releases suit independent installations or stringent controls,
but they complicate diagnosis.

Release trains ship ready changes on a predictable schedule.

Continuous deployment delivers small verified changes automatically. It needs
strong checks and monitoring.

Discrete releases SHOULD use meaningful versions.

Frequent deployments MAY favor dates, build tags, or commit identifiers
instead.

## Release strategies

All-at-once cutovers can suit low-risk systems.

Where there are availability constraints, large audiences, or high stakes,
teams SHOULD use risk controls.

Rolling deployments replace instances in batches.

Teams SHOULD define the rate, health gates, and failure policy of rolling
deployments.

Teams SHOULD halt or automatically roll back unhealthy batches.

Canary releases expose a subset of users first. Teams SHOULD observe results
before expanding or withdrawing the release.

Blue-green deployments switch traffic between two environments, which allows
rapid switchback at additional cost.

Feature flags separate deployment from exposure. Teams SHOULD use them
sparingly, for incomplete trunk work, experiments, staged activation, or
emergency disabling.

Teams SHOULD define each flag's lifetime.

Teams SHOULD remove the flag and dead code paths once the feature is stable.

## Release approval and governance

Teams SHOULD choose approval mechanisms to suit risk and cadence.

Options include review, linked change tickets, advisory boards, and automated
policy gates.

Required human approval MUST be preserved.

Authority SHOULD be assigned by role, with scope, sequence, and delegation
documented.

Approvals MUST be auditable and traceable.

The record SHOULD include the version, the source tag or commit, artifact
references, approver identities and roles, timestamps, and justified
exceptions.

Teams SHOULD follow their retention policy for these records.

Governance MUST NOT impede emergency response.

Minimal emergency approvals, retrospective review.

Audit completion SHOULD be documented and rehearsed.

Teams SHOULD track the use of exceptions and investigate frequent ones.

## Rollback

Previous artifacts SHOULD be retained for rapid redeployment.

Schema migrations SHOULD remain backward compatible across at least one
release.

For a schema change, teams SHOULD add new fields, transition writes and reads,
and only then remove old fields.

Data migrations SHOULD be idempotent.

Teams MAY roll forward with a targeted fix when persisted state has diverged.

Recovery SHOULD be documented and rehearsed.

## Change freezes

Freeze dates and scope SHOULD be announced to affected teams in advance, for
instance around peak traffic, reduced staffing, or audits.

Critical changes SHOULD be defined, and exceptions documented.

## Release documentation

Versioned release notes SHOULD be written during development, for every
production release.

Notes SHOULD address user outcomes, API changes, operational impacts, and
notable fixes, according to the audience.

Release notes MUST highlight breaking changes prominently.

Migration guides SHOULD link to specific version transitions, and cover every
break, with examples, ordering constraints, downtime, and available tooling.

Release notes SHOULD be published where consumers look.

GitHub Releases SHOULD be used when GitHub is the main distribution channel.

A separate, human-reviewed `CHANGELOG.md` SHOULD be maintained alongside each
change.

The changelog SHOULD use Keep a Changelog categories, or a flat list for small
releases.

Every version entry SHOULD be dated and linkable, with the newest first.

The top `[Unreleased]` section SHOULD be promoted in the version commit.

The changelog SHOULD state whether SemVer (semantic versioning) applies.

Consistent commit messages can support generating the changelog.

Teams SHOULD publish minimum deprecation notice periods, and warn early
through documentation and code where supported.

A deprecation notice SHOULD specify the affected functionality, the effective
release, the removal schedule or criteria, the replacement, a migration link,
and useful rationale.

Security advisories SHOULD be coordinated with fixes, and be discoverable.

An advisory SHOULD give an identifier, severity, affected versions and
conditions, corrected versions, mitigations, and appropriate credit.

Reporting procedures and expected response times SHOULD be published in
`SECURITY.md`.
