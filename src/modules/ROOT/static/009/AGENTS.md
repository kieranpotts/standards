# TS-9: Version Control

<!-- 📝 DRAFT -->

<!--
Compact version of TS-9 for AI agents.

Apply when managing Git repositories, commits, branches, integrations and
release pipelines. You SHOULD consult the full standard for details, examples,
and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent branch permissions, issue references or release versions.
You SHOULD flag unclear protection and history-rewrite rules for clarification.

Source: https://kieranpotts.com/standards/009
-->

Git records the evolution of a component.

A trunk is a permanent line of development or promotion.

The reference repository is the authoritative upstream copy.

## Introduction

Teams SHOULD adapt the workflow to their actual process.

Version control SHOULD be integrated with issue tracking and CI/CD (continuous
integration and delivery).

## Objectives

The workflow SHOULD support simple, scalable collaboration.

Each supported major version MUST have an independent development, testing,
readiness, and release pipeline.

Branches SHOULD be short-lived.

Stable builds SHOULD be ready for immediate automated deployment.

Teams SHOULD be able to reproduce past versions.

Teams SHOULD be able to check each commit quickly.

Teams SHOULD preserve a readable, machine-parseable changelog, for provenance
and automation.

## Repositories

Each repository MUST have one central reference.

Contributors MUST work in local clones.

SSH is RECOMMENDED for access.

When forking, `origin` SHOULD point to the clone source and `upstream` to the
reference repository.

Each component's code, configuration, tests, requirements, documentation.

Infrastructure SHOULD be grouped under one owning team.

Teams SHOULD encourage internal contributions with ownership review, phasing
access in as accountability permits.

A monorepo is REQUIRED for components that are always built, tested, run, and
deployed together.

A monorepo is RECOMMENDED for changes that must be synchronized.

Components in a monorepo SHOULD stay compatible and be versioned together.

Repository names SHOULD be short, lowercase, and hyphenated, with consistent
team or project prefixes.

Every revision SHOULD be reproducible with automated dependencies, ideally in a
development container.

Applications MUST operate without errors when external services disappear.

Installed packages SHOULD NOT be kept in Git.

Lockfiles MUST be committed.

Every repository MUST include a `.gitattributes` file at its root.

The file SHOULD normalize text with `* text=auto eol=lf`.

When retrofitting normalization, one contributor MUST run
`git add --renormalize .` at the root, commit the result, and distribute it.

Every repository SHOULD include a `.gitignore` for generated, local, and
sensitive files, an `.editorconfig`, and a documented AUTHORS file.

Inactive repositories SHOULD be archived, with the reason, date, and successor
recorded in the README.

A repository SHOULD be deleted only for a positive reason.

## Commits

The commit log is the source of truth for how a codebase evolved, and it often
outlasts issue trackers and decision logs.

Commits SHOULD be small, stable, atomic changes that include relevant tests.

Commits SHOULD separate concerns and layers, unless stability requires a larger
change.

Every commit MUST have exactly one type.

The types are:

- `behavior`: adds, changes, deprecates, or removes user-facing behavior.
- `quality`: changes a runtime quality that is measurable from outside the
  system, such as latency, throughput, or security.
- `fix`: resolves a bug, regression, vulnerability, or incident.
- `step`: completes part of a larger change, with no user-facing effect yet.
- `refactor`: improves internal design or structure, preserving behavior and
  qualities.
- `style`: changes presentation only, such as whitespace or line wrapping.
- `maintenance`: upkeep, such as dependency, CI, test, or documentation changes.
- `chore`: housekeeping too small to track as an issue.
- `version`: prepares a numbered release.
- `merge`: records an explicit merge.
- `revert`: reverts an earlier commit.

Non-executable repositories MAY add `create`, `update`, and `delete`.

A message has a header, an optional body, and optional footers:

```txt
<type>: <description>[ - <flag>]

[<body>]

[<footers>]
```

Only the header is REQUIRED.

Commit messages SHOULD use American English and US-ASCII characters.

The type and description MUST be separated by a colon and exactly one space, for
example `fix: restore session expiry`.

The header MUST include a description in lowercase, including names and
acronyms, that starts with a letter or a digit and does not end with a period.

The description SHOULD use the imperative mood and present tense, completing the
sentence "If applied, this commit will …".

The description SHOULD start with a verb, although a `fix` MAY name only the
problem and a `version` MAY give only the version number.

Besides lowercase ASCII letters, digits, and spaces, the description MUST use
only this punctuation: `` ` ' " - . , : ; / ( ) # + * _ & % = < > @ ``.

Version numbers in `version` commits MAY include uppercase letters.

The header MUST NOT include a Conventional Commits scope or `!` marker, as in
`fix(parser)!: handle empty input`.

The header SHOULD aim for 50 characters.

The header MUST NOT exceed 72 characters, except in `merge` and `revert`
commits.

Issue numbers SHOULD NOT appear in the header.

Headers SHOULD make `git log --oneline` a readable summary of the history.

A header MAY end with an uppercase flag after a spaced hyphen, as in
`behavior: remove legacy login - BREAKING`.

The standard flags are `BREAKING`, `INCOMPAT`, `WIP`, `EXPERIMENT`, and
`TEMPORARY`, and projects MAY add others.

An external breaking change that requires user communication MUST carry the
`BREAKING` flag.

An internal incompatibility, such as a changed function signature, SHOULD be
marked `INCOMPAT`.

The body of a `BREAKING` or `INCOMPAT` commit SHOULD describe the change, why
the interface had to break, and the consequences.

Callers SHOULD be updated together.

Disposable commits SHOULD use the `TEMPORARY` flag.

The `WIP` and `EXPERIMENT` flags are covered under Workflows.

The optional body MUST be separated from the header by a blank line.

The optional footers SHOULD be separated from the preceding text by a blank
line.

The body SHOULD explain motivation, context, rejected alternatives, and
deliberate omissions that the diff cannot convey.

The body SHOULD NOT repeat what Git records, such as the list of changed files.

The body SHOULD use full sentences, in paragraphs separated by blank lines.

The body MAY include Markdown-style bullet lists, with hanging indents.

Body lines SHOULD NOT exceed 72 characters.

Each footer has the form `<key>: <value>`, on its own line.

It is RECOMMENDED to capitalize only the first word of a footer key, as in
`Reviewed-by`.

It is RECOMMENDED to cross-reference relevant issues and PRs in footers.

`Closes` conventionally closes the issue when the commit reaches the default
branch, where the hosting provider supports it, whereas `Refs` only references
it.

The `Closes` key SHOULD be repeated for each issue, because providers typically
close only one issue per keyword.

Where the issue tracker is not integrated with the repository host, issue
references SHOULD use full URLs.

Footer parsers MUST ignore key case and preserve repeated values in order.

Merge headers MAY be customized, while retaining the default bodies.

A revert commit SHOULD repeat the original header after `revert: `, omit the
body, and use only a `Reverts` footer containing the original hash.

## Branches

Only the integration trunk, `dev`, is REQUIRED.

Teams SHOULD use `latest/dev` as the default branch from the start.

Trunks MUST remain append-only.

The history of trunks and release branches MUST NOT be rewritten.

Force pushes to trunks and release branches MUST be disabled.

Active trunks MUST NOT be deleted.

All fixes MUST originate on `dev` and flow forward, including reverts.

Fast tests SHOULD run on development.

Expensive checks SHOULD run on optional `test` trunks.

Verified work SHOULD be promoted only to the `ready` trunk, which is
RECOMMENDED for non-trivial systems.

Commits MUST NOT be made directly to downstream trunks.

All working branches MUST start from `dev`.

A branch name SHOULD give its purpose, an optional issue ID, and a short
description, for example `temp/42-fix-login`.

A temporary branch description MUST use only lowercase letters, digits, and
hyphens, within Git ref rules.

A branch description SHOULD target 50 characters, with a maximum of 72
excluding the ID prefix.

Branch ownership SHOULD match assignment.

A branch MUST NOT mix unrelated changes.

The `epic/` prefix SHOULD be used for shared, extended work.

Integrated branches SHOULD be deleted, and stale branches reviewed
periodically.

Branches under the `spike/` prefix hold experiments and MUST NOT be integrated.

A spike branch SHOULD be deleted after recording its findings, or else clearly
archived and excluded from cleanup.

## Releases

A version commit SHOULD be derived on `dev`, following TS-11 (Versioning).

After QA, the version commit SHOULD be annotated with a tag such as `v1.2.0`,
signed where applicable.

The `ready` trunk SHOULD be fast-forwarded to that exact tag, and `release` to
`ready`.

Tags SHOULD be pushed explicitly, alongside trunks.

Pre-releases leave both trunks unchanged.

A failed tagged release SHOULD be fixed under a new version.

Continuous deployments MAY index artifacts by commit.

Only for unique release artifacts, a team SHOULD branch from the ready version
commit, as `release/1.2.0`, add only those artifacts, and tag the tip.

The release branch MUST NOT contain fixes.

The tag SHOULD be pushed explicitly, the artifacts stored externally, and the
branch deleted without merging back.

Compiled outputs MUST stay outside Git, in artifact storage.

## Environments

Development maps to integration, testing to isolated QA, readiness to staging,
and release to production.

Builds, deployments, checks.

Feedback SHOULD be automated.

Production checks SHOULD be limited to safe monitoring.

Environment settings and flags SHOULD be externalized.

Preview environments SHOULD use scrubbed or synthetic data and mandatory
environment-scoped secrets.

## Integrations

Promotions SHOULD be fast-forward-only.

Personal temporary work SHOULD be rebased onto development at least daily,
tested, and fast-forwarded.

An explicit merge after a rebase MAY support one-step reversal.

Development SHOULD be merged into shared epics regularly, and each epic then
squashed into development.

An epic's squash message MUST preserve `BREAKING` or, failing that, `INCOMPAT`,
where present.

The squash message SHOULD list subjects oldest first.

Squashed source branches MUST be deleted promptly.

Conflicts SHOULD be resolved deliberately.

Blanket use of `-X ours` or `-X theirs` in application code MUST NOT occur.

Narrow exceptions MAY be made where there is a predictable winner.

## Long-term support

Parallel prefixes, such as `latest/` and `v2/`, SHOULD be used for supported
lines.

Fixes SHOULD be made on the latest line first, then cherry-picked back to older
development trunks.

The number of supported lines SHOULD be limited.

LTS branches MAY be deleted at end of life.

## Workflows

Internal contributors SHOULD prefer direct, stable increments.

Contributors SHOULD run fast hooks.

Direct development commits MUST build and pass tests.

Pulls on development MUST use rebase.

Local branches SHOULD track the identically named upstream branches.

Fork contributors SHOULD use pull requests (PRs).

TS-9 restricts rebasing to unpublished branches, yet also describes rewriting
pushed working branches with `--force-with-lease`. The two statements conflict,
so teams SHOULD clarify before rewriting published work.

Any rewrite of shared work MUST be coordinated with all contributors.

A commit with a broken build or tests MUST be flagged `WIP` and cleaned up
before integration.

A `WIP` commit MUST NOT be pushed to trunks.

TS-9 permits `WIP` on temporary and epic branches, yet also requires passing
tests on every epic commit. Teams SHOULD clarify before using `WIP` on epics.

Experimental commits MUST appear only on temporary, epic, or spike branches.

Experimental commits MUST NOT reach development, even by squash.

## Worktrees

Teams SHOULD prefer sibling worktrees that share a hidden `.bare` repository
and a root `.git` pointer file.

The fetch refspec SHOULD be configured for remote branches.

Each worktree SHOULD check out a different branch.

## Git configuration

The following settings are RECOMMENDED: `init.defaultBranch=dev`,
`merge.ff=only`, `pull.rebase=true`, `push.autoSetupRemote=true`,
`commit.gpgSign=true`, `core.autocrlf=false`, `core.eol=lf`, and
`rerere.enabled=true`.

Explicit merges into epics MAY be allowed.

Teams MAY use aliases and a commit template.

## PR config

PRs SHOULD be reserved chiefly for forks and epic integration.

PRs MUST target the appropriate development trunk.

Repository configuration SHOULD reject downstream targets and enforce merge
strategies where supported.

Team CODEOWNERS and two reviewers are RECOMMENDED for substantive changes.

PRs SHOULD use commit-style titles, checklists, verification steps, and visual
evidence for UI changes.

Draft PRs MAY be used for early discussion.

Spike PRs SHOULD be closed without merging.

## Continuous integration and delivery

Teams SHOULD integrate stable increments of one to two days.

Unfinished features SHOULD be hidden behind flags or abstractions.

Teams MUST expedite review and keep mainlines releasable.

Teams SHOULD automate checks at every promotion, coordinate interface changes,
and test for semantic conflicts.

## Security

Secrets and personally identifiable information (PII) MUST NOT enter Git.

Secrets SHOULD be injected at runtime and scanned for, both locally and in CI.

Commits SHOULD be signed and verified.

Trunks SHOULD be protected.

Privileges SHOULD be restricted by role, and obsolete access removed promptly.

Protected SSH keys or short-lived scoped tokens are RECOMMENDED.

Where passphrases are impractical, keys SHOULD be secured locally, without
public cloud backups, with expiry set within twelve months where supported.

Teams SHOULD audit and retain logs, and alert on sensitive operations.

Teams SHOULD review dependencies, commit lockfiles, and test
geographically separate backups.

## Miscellaneous guidelines

Symlinks SHOULD NOT be used.

Any committed symlink MUST be relative.

Any committed symlink MUST stay inside the repository.

Long-lived clones SHOULD periodically run `git gc`, `git remote prune origin`,
and `git fsck`.
