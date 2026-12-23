# TS-10: Releasing

<!--
Compact version of TS-10 for AI agents.

Apply when planning, approving, rolling out or documenting production releases
for products and services. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent approvals, rollout thresholds or safe rollback points. Flag
missing release criteria and recovery plans for clarification.

Source: https://kieranpotts.com/standards/010
-->

Control production risk through the frequency and size of releases, the way
changes reach consumers and the ability to respond to regressions.

## Release cadence

Choose cadence by software type, tolerance for change and governance. Large
scheduled releases suit independent installations or stringent controls but
complicate diagnosis. Release trains ship ready changes on a predictable
schedule. Continuous deployment delivers small verified changes automatically
and needs strong checks and monitoring. Use meaningful versions for discrete
releases. Frequent deployments may favor dates, build tags or commit
identifiers.

## Release strategies

All-at-once cutovers can suit low-risk systems. With availability constraints,
large audiences or high stakes, use risk controls.

- Rolling deployments replace batches. Define rate, health gates and failure
  policy. Halt or automatically roll back unhealthy batches.
- Canaries expose a subset first. Observe results before expanding or
  withdrawing.
- Blue-green deployments switch traffic between two environments and allow rapid
  switchback at additional cost.
- Feature flags separate deployment and exposure. Use sparingly for incomplete
  trunk work, experiments, staged activation or emergency disabling. Define
  lifetimes and remove flags and dead paths once stable.

## Release approval and governance

Choose approval mechanisms to suit risk and cadence. Options include review,
linked change tickets, advisory boards and automated policy gates. Preserve
required human approval. Assign authority by role and document scope, sequence
and delegation.

Approvals MUST be auditable and traceable. Record version, source tag or commit,
artifact references, approver identities and roles, timestamps and justified
exceptions. Follow retention policy.

Governance MUST NOT impede emergency response. Document and rehearse minimal
emergency approvals, retrospective review and audit completion. Track use and
investigate frequent exceptions.

## Rollback

Retain previous artifacts for rapid redeployment. Schema migrations SHOULD
remain backward compatible across at least one release. Add new fields,
transition writes and reads, then remove old fields. Make data migrations
idempotent. Consider rolling forward with a targeted fix when persisted state
has diverged. Document and rehearse recovery.

## Change freezes

Announce freeze dates and scope to affected teams in advance, for instance
around peak traffic, reduced staffing or audits. Define critical changes and
document exceptions.

## Release documentation

Write versioned notes during development for every production release. Address
user outcomes, API changes, operational impacts and notable fixes according to
audience. Release notes MUST highlight breaking changes prominently. Link
migration guides with specific version transitions, every break, examples,
ordering constraints, downtime and available tooling. Publish where consumers
look. Use GitHub Releases when GitHub is the main distribution channel.

Maintain a separate human-reviewed `CHANGELOG.md` alongside each change. Prefer
Keep a Changelog categories or a flat list for small releases. Make every
version dated, linkable and newest first. Promote the top `[Unreleased]` section
in the version commit. State whether SemVer applies. Consistent commits can
support generation.

Publish minimum deprecation notice periods and warn early through documentation
and code where supported. Specify affected functionality, effective release,
removal schedule or criteria, replacement, migration link and useful rationale.

Coordinate discoverable security advisories with fixes. Give an identifier,
severity, affected versions and conditions, corrected versions, mitigations and
appropriate credit. Publish reporting procedures and expected response times in
`SECURITY.md`.
