# TS-60: GitHub Actions

<!-- 📝 DRAFT -->

<!--
Compact version of TS-60 for AI agents.

Apply when authoring or reviewing GitHub Actions workflows, actions, and
runners. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT assume event data, contributors, or third-party actions are
trusted. You SHOULD flag missing permissions and runner boundaries for
clarification.

Source: https://kieranpotts.com/standards/060
-->

Teams SHOULD compose small automation units, with explicit triggers and limited
access.

Teams SHOULD review what each event can execute, and which resources it can
reach.

## YAML syntax

TS-30 (YAML) SHOULD apply throughout.

Block sequences are RECOMMENDED for evolving lists, such as trigger branches.

Authors SHOULD account for YAML punctuation in workflow expressions.

## Designing workflows and actions

Teams SHOULD reuse actions, workflows, and templates.

Workflow, job.

Step names SHOULD be clear and consistent.

Steps SHOULD have unique names.

Secrets and variables SHOULD be named so that their purpose is clear in
context, or have an adjacent explanation.

Workflows SHOULD specify activity types and filters explicitly.

Each job SHOULD have one concern, broken into discrete steps.

Teams SHOULD test all combinations of triggers, conditions, and dependencies.

Expressions SHOULD be wrapped in `${{ }}`, even in `if`.

An expression with a leading `!` MUST be wrapped, or escaped with quotes or
parentheses.

Repository variables SHOULD have fallbacks.

Scripts MUST validate secrets, and fail the step if they are missing.

## Performance optimization

Teams SHOULD minimize setup and dependencies.

Teams SHOULD prefer simple shell composites, then JavaScript, then lightweight
containers where necessary.

Teams SHOULD cache dependencies and reusable artifacts where safe.

Jobs SHOULD set an appropriate `timeout-minutes`.

Concurrency groups that cancel superseded work are RECOMMENDED, especially for
expensive runs.

## Security

Sensitive values MUST use GitHub Secrets.

Sensitive values SHOULD NOT be hard-coded, even privately.

Teams SHOULD prefer primitive values, restrict editors, rotate secrets
regularly, remove unused secrets, mask generated values, and check action logs
and code for leaks.

Teams MAY consider automated secret detection.

OIDC (OpenID Connect) is RECOMMENDED for cloud access, with a dedicated
least-privilege role, repository-restricted trust, and short-lived job
credentials.

For cross-repository access, teams SHOULD NOT use classic personal access
tokens (PATs).

GitHub App credentials, or a narrowly scoped, regularly rotated fine-grained
PAT, are RECOMMENDED.

TS-60 recommends a generic shared account for PATs.

Workflows SHOULD explicitly minimize `GITHUB_TOKEN` permissions, by job or
workflow.

The `GITHUB_TOKEN` MUST NOT be passed to untrusted software.

Workflows SHOULD keep environment variables at step scope, widening only for
sharing.

Titles, bodies, reviews, comments, page names, commit metadata, refs.

Labels MUST be treated as untrusted.

Workflows SHOULD NOT interpolate untrusted values directly into scripts.

JavaScript or container actions that take arguments are RECOMMENDED.

An intermediate environment variable with quoted shell expansion reduces risk,
but does not sanitize input.

Scanning workflow code is RECOMMENDED.

Teams MUST audit open source actions before use.

Maintained, verified Marketplace actions are RECOMMENDED.

Teams SHOULD compare `action.yml` with the implementation, and pin the audited
commit SHA.

Disabling automatic runs for forks and outside contributors is RECOMMENDED.

Maintainers MUST review external changes before triggering CI.

`pull_request_target` SHOULD be restricted to tasks such as labels and
comments.

`pull_request_target` MUST NOT check out, build, or run repository code.

`pull_request_target` SHOULD NOT save caches.

Self-hosted runners MUST run private code only.

Self-hosted runners SHOULD be restricted to trusted users and private
repositories.

Teams SHOULD isolate ephemeral jobs under low-privilege accounts, and monitor
them.

Pinned GitHub-hosted runner versions are RECOMMENDED, updated as they retire.
