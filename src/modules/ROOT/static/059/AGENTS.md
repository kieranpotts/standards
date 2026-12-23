# TS-59: Terraform

<!-- 📝 DRAFT -->

<!--
Compact version of TS-59 for AI agents.

Apply when writing, organizing, testing, or deploying Terraform and OpenTofu
configurations. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT assume state paths, credentials, account boundaries, or safe
replacement of live resources. You SHOULD flag unclear deployment and migration
decisions for clarification.

Source: https://kieranpotts.com/standards/059
-->

TS-59 focuses on the community Terraform CLI and OpenTofu.

HCL, the HashiCorp Configuration Language, describes desired infrastructure
declaratively.

State connects those definitions to real resources.

## HCL style guide

HCL SHOULD follow Terraform style.

Files SHOULD use UTF-8, normalized to LF, and two-space indentation.

Lines SHOULD generally be limited to 120 columns, except single-line variable
and output strings.

Lower snake case is RECOMMENDED.

Blocks SHOULD be separated by one blank line, unless closely grouped.

Consecutive single-line assignments SHOULD be aligned.

Comments SHOULD be American English sentences above code, marked with `#`.

Short trailing comments MAY aid clarity.

`//` MAY temporarily disable code.

Heredocs MAY hold multiline strings.

Imported content SHOULD live in `scripts/` or `files/`.

Running `terraform fmt` (adding `-recursive` for subdirectories) and
`terraform validate` before commit is RECOMMENDED.

TFLint MAY enforce extensions.

## Version control

Teams SHOULD keep one authoritative repository.

Hosted repositories MUST be private.

Teams MUST NOT commit `.terraform/`, state, or state backups.

Teams SHOULD exclude sensitive variable files.

The suggested ignore list includes `*.local.hcl`, `terraform.tfvars`, and
auto-loaded variable files.

Teams SHOULD commit `.terraform.lock.hcl`.

Teams SHOULD NOT edit it by hand.

Running `terraform init` first after pulling is RECOMMENDED.

Upgrades SHOULD use `terraform init -upgrade`.

## Secrets

Secrets MUST NOT be hard-coded.

Credentials MUST come from the environment or a secure vault.

`TF_VAR_` environment variables are RECOMMENDED for other secrets.

Apply output MUST conceal secrets, via `sensitive = true`.

State can still contain plaintext, so teams SHOULD encrypt state at rest.

TS-59 mentions encrypted state in private Git, but separately prohibits
committing state to source repositories. The two conflict.

## Remote state and back-ends

Secure remote storage is RECOMMENDED for collaboration.

Remote state MUST be private, encrypted at rest, and locked with
`use_lockfile` to prevent concurrent applies.

Teams SHOULD confirm back-end support for these.

## Provisioners

Provisioner scripts SHOULD be separate and minimal, preferably under
`scripts/`.

Teams SHOULD use provisioners only where Terraform lacks support, because
Terraform cannot manage the resulting resources.

## Organizing Terraform code

Definitions SHOULD be easy to find.

Directories SHOULD be adapted to environment, scale, region, and resource
group.

Terraform SHOULD be separate from unrelated files.

Recommended root files include `terraform.tf` for version constraints,
`backend.tf`, `providers.tf`, `main.tf`, `variables.tf`, `locals.tf`, and
`outputs.tf`.

Each project MUST have one default, unaliased provider configuration.

Related resources SHOULD be grouped, and dependencies placed first.

Data sources SHOULD stay near their consumers, unless numerous enough for a
`data.tf`.

Teams SHOULD loop over genuine replicas.

Coincidentally similar resources SHOULD be defined separately.

Blocks SHOULD be described wherever supported.

Deployment differences SHOULD be parameterized.

Variables MUST live in `variables.tf`, with descriptions.

Variables SHOULD specify types.

Inputs and outputs SHOULD be alphabetized.

Booleans SHOULD be named positively.

Numeric inputs, locals.

Outputs MUST include units in their names.

Root defaults and validation blocks are RECOMMENDED where practical.

Shared locals SHOULD be defined in `locals.tf`, and file-specific ones at the
top of the file.

Overrides SHOULD be used sparingly.

Adjacent comments MUST flag the original definitions that are affected.

`*_override.tf` is RECOMMENDED for larger projects.

TS-59 lists both `override.tf` and `overrides.tf` for consolidated overrides.

Teams SHOULD verify the filename before relying on it.

Flat, environment-independent modules with configurable tags are RECOMMENDED.

Each module MUST have a README, `variables.tf`, `main.tf`, and `outputs.tf`.

Modules SHOULD document required and optional inputs and outputs.

Complex modules SHOULD supply self-contained, documented examples.

Large shared collections SHOULD record ownership.

Teams SHOULD use `moved` blocks when extracting resources, to prevent
recreation.

## Testing

Testing SHOULD start with static validation and formatting.

Teams SHOULD review plans.

Teams SHOULD test real deployments in isolated pre-production environments with
dummy data.

Teams SHOULD stage changes dependency first.

Teams MAY consider blue-green cutovers for critical systems.

Teams SHOULD plan rollback via revisions or snapshots, and automate it where
possible.

Teams SHOULD run plans regularly to detect drift.

## Modules

Teams SHOULD create single-purpose modules, for reuse or a coherent
abstraction.

Modules SHOULD NOT use shared globals or environment assumptions.

Inputs MAY omit defaults.

Only root modules MAY configure providers and back-ends.

Modules SHOULD declare minimum provider versions.

The organization section suggests `terraform.tf`, and the reuse layout
suggests `versions.tf`, for these declarations.

Reusable modules SHOULD be versioned independently.

External sources SHOULD be pinned to releases, changelogs reviewed, and
upgrades made deliberately.

Teams SHOULD consult HashiCorp reference architectures for enterprise
deployments.

## Workspaces and state scope

Each environment SHOULD have separate state.

Production and pre-production MUST NOT share state.

Distinct roots and back-end paths, or workspaces, are RECOMMENDED.

CLI workspaces suit ephemeral copies of identical configurations.

CLI workspaces SHOULD NOT manage divergent, long-lived environments.

State SHOULD group only resources that share deployment and lifecycle,
including in HCP (HashiCorp Cloud Platform) workspaces.

## Native testing with terraform test

`terraform test` is RECOMMENDED for reusable modules.

`.tftest.hcl` files SHOULD be placed under `tests/`.

Runs share state within a file.

`plan` SHOULD be used for proposed values, `apply` for real resources, and
mocks for offline checks.

Tests SHOULD use `assert` with `condition` and `error_message`, to test input
effects, document behavior, and catch regressions.
