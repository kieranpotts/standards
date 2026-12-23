# TS-60: GitHub Actions

<!--
Compact version of TS-60 for AI agents.

Apply when authoring or reviewing GitHub Actions workflows, actions, and
runners. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not assume event data, contributors, or third-party actions are trusted.
Flag missing permissions and runner boundaries for clarification.

Source: https://kieranpotts.com/standards/060
-->

Compose small automation units with explicit triggers and limited access.
Review what each event can execute and which resources it can reach.

## YAML syntax

Apply TS-30 throughout. Prefer block sequences for evolving lists such as
trigger branches. Account for YAML punctuation in workflow expressions.

## Designing workflows and actions

Reuse actions, workflows, and templates. Choose clear, consistent workflow,
job, and step names. Steps SHOULD have unique names. Name secrets and variables
so their purpose is clear in context or add an adjacent explanation.

Specify activity types and filters explicitly. Give each job one concern, break
it into discrete steps, and test all trigger, condition, and dependency
combinations. Wrap expressions in `${{ }}` even in `if` (RECOMMENDED). Leading
`!` MUST be wrapped or escaped with quotes or parentheses.

Repository variables SHOULD have fallbacks. Scripts MUST validate secrets and
fail the step if missing.

## Performance optimization

Minimize setup and dependencies. Prefer simple shell composites, then
JavaScript, then lightweight containers where necessary. Cache dependencies and
reusable artifacts where safe. Set appropriate job `timeout-minutes` and use
concurrency groups to cancel superseded work, especially expensive runs
(RECOMMENDED).

## Security

Sensitive values MUST use GitHub Secrets. Avoid hard-coding even privately.
Prefer primitive values, restrict editors, rotate regularly, remove unused
secrets, mask generated values, and check action logs and code for leaks.
Consider automated secret detection.

Prefer OIDC for cloud access with a dedicated least-privilege role,
repository-restricted trust, and short-lived job credentials. For
cross-repository access, avoid classic PATs. Prefer GitHub App credentials or a
narrowly scoped, regularly rotated fine-grained PAT. TS-60 recommends a generic
shared account for PATs.

Workflows SHOULD explicitly minimize `GITHUB_TOKEN` permissions by job or
workflow. Never pass it to untrusted software. Workflows SHOULD keep
environment variables at step scope, widening only for sharing.

Treat titles, bodies, reviews, comments, page names, commit metadata, refs, and
labels as untrusted. Avoid direct script interpolation. Prefer JavaScript or
container actions taking arguments. An intermediate environment variable with
quoted shell expansion reduces risk but does not sanitize input. Scan workflow
code (RECOMMENDED).

Teams MUST audit open source actions before use. Prefer maintained, verified
Marketplace actions. Compare `action.yml` with implementation and pin the
audited commit SHA.

Disable automatic fork and outside contributor runs (RECOMMENDED). Maintainers
MUST review external changes before triggering CI. Restrict
`pull_request_target` to tasks such as labels and comments. It MUST NOT check
out, build, or run repository code and SHOULD NOT save caches.

Self-hosted runners MUST run private code only. Restrict to trusted users and
private repositories. Isolate ephemeral jobs under low-privilege accounts and
monitor them. Prefer pinned GitHub-hosted runner versions and update as they
retire.
