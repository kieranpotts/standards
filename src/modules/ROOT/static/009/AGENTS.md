# TS-9: Version Control

<!--
Compact version of TS-9 for AI agents.

Apply when managing Git repositories, commits, branches, integrations and
release pipelines. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent branch permissions, issue references or release versions. Flag
unclear protection and history-rewrite rules for clarification.

Source: https://kieranpotts.com/standards/009
-->

Git records the evolution of a component. A trunk is a permanent line of
development or promotion. The reference repository is the authoritative upstream
copy.

## Introduction

Adapt the workflow to the team's actual process. Integrate version control,
issue tracking and CI/CD.

## Objectives

Support simple, scalable collaboration. Each supported major version MUST have
an independent development, testing, readiness and release pipeline. Keep
branches short-lived and stable builds ready for immediate automated deployment.
Reproduce past versions, check each commit quickly and preserve a readable,
machine-parseable changelog for provenance and automation.

## Repositories

Each repository MUST have one central reference. Contributors MUST work in local
clones. Prefer SSH, with `origin` pointing to the clone source and `upstream` to
the reference when forking.

Group each component's code, configuration, tests, requirements, documentation
and infrastructure under one owning team. Encourage internal contributions with
ownership review, phasing access in as accountability permits. A monorepo is
REQUIRED for components always built, tested, run and deployed together. Prefer
it for synchronized changes. Keep components compatible and versioned together.

Use short lowercase hyphenated domain names with consistent team or project
prefixes. Reproduce every revision with automated dependencies, ideally a
development container. Applications MUST operate without errors when external
services disappear. Keep installed packages out of Git. Lockfiles MUST be
committed.

Every repository MUST include `.gitattributes` at its root. Normalize text with
`* text=auto eol=lf`. When retrofitting normalization, one contributor MUST run
`git add --renormalize .` at the root, commit and distribute the result. Include
`.gitignore` for generated, local and sensitive files, `.editorconfig` and a
documented AUTHORS file. Archive inactive repositories with reason, date and
successor in README. Delete only for a positive reason.

## Commits

Prefer small stable atomic changes including relevant tests. Separate concerns
and layers unless stability requires a larger change. Every commit MUST have one
type. Use `behavior`, `quality`, `fix`, `step`, `refactor`, `style`,
`maintenance`, `chore`, `version`, `merge` or `revert`. Non-executable
repositories can add `create`, `update` and `delete`.

Only the header is required. Use American English and ASCII, for example
`fix: restore session expiry`. Include a lowercase imperative description
without terminal punctuation. Aim for 50 characters, never exceed 72.

Append flags as in `behavior: remove legacy login - BREAKING`. External breaks
requiring user communication MUST carry `BREAKING`. Mark internal
incompatibility `INCOMPAT` and update callers together. Use `TEMPORARY` for
disposable commits. See Workflows for `WIP` and `EXPERIMENT`.

Separate optional body and footers with blank lines. Explain motivation and
alternatives in sentences wrapped at 72. Reference issues in footers, using full
URLs without integration. Footer parsers MUST ignore key case and preserve
repeated values in order. Customize merge headers while retaining default
bodies. Reverts SHOULD quote the original header after `revert: `, omit the body
and use only a `Reverts` footer with the original hash.

## Branches

Only the integration trunk `dev` is REQUIRED. Prefer `latest/dev` as default
from the start. Trunks MUST remain append-only. Trunk and release-branch history
MUST NOT be rewritten. Force pushes there MUST be disabled. Never delete active
trunks. All fixes MUST originate on `dev` and flow forward, including reverts.
Run fast tests on development, expensive checks on optional `test` trunks and
promote verified work only to `ready`, recommended for non-trivial systems.
Never commit directly to downstream trunks.

All working branches MUST start from `dev`. Name by purpose, optional issue ID
and short description, for example `temp/42-fix-login`. Temporary descriptions
MUST use only lowercase letters, digits and hyphens within Git ref rules. Target
50 characters, maximum 72 excluding ID prefix. Match ownership to assignment.
Never mix unrelated changes.

Use `epic/` for shared extended work. Delete integrated branches and review
stale ones periodically. `spike/` experiments MUST NOT be integrated. Delete
after recording findings or clearly archive and exclude from cleanup.

## Releases

Derive a version commit on `dev` per TS-11. After QA, annotate the version
commit with a tag such as `v1.2.0`, signed where applicable. Fast-forward
`ready` to that exact tag and `release` to `ready`. Push tags explicitly
alongside trunks. Pre-releases leave both trunks unchanged. Fix failed tagged
releases under new versions. Continuous deployments can index artifacts by
commit.

Only for unique release artifacts, branch from the ready version commit as
`release/1.2.0`, add those artifacts alone and tag the tip. The branch MUST NOT
contain fixes. Push the tag explicitly, store artifacts externally and delete
the branch without merging back. Compiled outputs MUST stay outside Git in
artifact storage.

## Environments

Map development to integration, testing to isolated QA, readiness to staging and
release to production. Automate builds, deployments, checks and feedback. Limit
production checks to safe monitoring. Externalize environment settings and
flags. Use scrubbed or synthetic preview data and mandatory environment-scoped
secrets.

## Integrations

Prefer fast-forward-only promotions. Rebase personal temporary work onto
development at least daily, test and fast-forward. An explicit merge after
rebase can support one-step reversal. Merge development into shared epics
regularly, then squash into development. Epic squash messages MUST preserve
`BREAKING` or, failing that, `INCOMPAT` where present. List subjects oldest
first. Squashed source branches MUST be deleted promptly.

Resolve conflicts deliberately. Blanket `-X ours` or `-X theirs` in application
code is forbidden. Narrow exceptions require a predictable winner.

## Long-term support

Use parallel prefixes such as `latest/` and `v2/`. Fix latest first and
cherry-pick back to older development trunks. Limit supported lines.
LTS branches MAY be deleted at end of life.

## Workflows

Prefer direct stable increments for internal contributors. Run fast hooks.
Direct development commits MUST build and pass tests. Pulls on development MUST
use rebase. Track identically named upstream branches. Fork contributors use
pull requests (PRs). TS-9 both restricts rebasing to unpublished branches and
describes rewriting pushed working branches with `--force-with-lease`. Clarify
before rewriting published work. Coordinate any shared rewrite with all
contributors.

Broken builds or tests MUST be flagged `WIP` and cleaned up before integration.
Never push WIP to trunks. TS-9 permits WIP on temporary and epic branches yet
requires passing tests on every epic commit. Clarify before using WIP on epics.
Experimental commits belong only on temporary, epic or spike branches and MUST
NOT reach development even by squash.

## Worktrees

Prefer sibling worktrees sharing a hidden `.bare` repository and root `.git`
pointer. Configure the fetch refspec for remote branches. Check out a different
branch per worktree.

## Git configuration

Prefer `init.defaultBranch=dev`, `merge.ff=only`, `pull.rebase=true`,
`push.autoSetupRemote=true`, `commit.gpgSign=true`, `core.autocrlf=false`,
`core.eol=lf` and `rerere.enabled=true`. Allow explicit merges into epics.
Consider aliases and a commit template.

## PR config

Reserve PRs chiefly for forks and epic integration. PRs MUST target the
appropriate development trunk. Reject downstream targets in configuration and
enforce merge strategies where supported. Prefer team CODEOWNERS and two
reviewers for substantive changes. Use commit-style titles, checklists,
verification steps and visual evidence for UI changes. Drafts support early
discussion. Close spike PRs without merging.

## Continuous integration and delivery

Integrate stable one-to-two-day increments, hiding unfinished features behind
flags or abstractions. Teams MUST expedite review and keep mainlines releasable.
Automate checks at every promotion, coordinate interface changes and test for
semantic conflicts.

## Security

Secrets and PII MUST NOT enter Git. Inject secrets at runtime. Scan
locally and in CI. Sign and verify commits, protect trunks, restrict privileges
by role and promptly remove obsolete access. Favor protected SSH keys or
short-lived scoped tokens. Where passphrases are impractical, secure keys
locally without public cloud backups and set expiry within twelve months where
supported.

Audit and retain logs, alert on sensitive operations, review dependencies,
commit lockfiles and test geographically separate backups.

## Miscellaneous guidelines

Avoid symlinks. Committed ones MUST be relative and stay inside the repository.
Periodically run `git gc`, `git remote prune origin` and `git fsck` on
long-lived clones.
