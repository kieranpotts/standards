# TS-59: Terraform

<!--
Compact version of TS-59 for AI agents.

Apply when writing, organizing, testing, or deploying Terraform and OpenTofu
configurations. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not assume state paths, credentials, account boundaries, or safe replacement
of live resources. Flag unclear deployment and migration decisions for
clarification.

Source: https://kieranpotts.com/standards/059
-->

TS-59 focuses on the community CLI and OpenTofu. HCL describes desired
infrastructure declaratively. State connects those definitions to real
resources.

## HCL style guide

HCL SHOULD follow Terraform style. Use UTF-8, normalize to LF, indent two
spaces, and generally limit lines to 120 columns except single-line variable
and output strings. Prefer lower snake case, one blank line between blocks
unless closely grouped, and aligned consecutive single-line assignments.

Write American English sentences above code with `#`. Short trailing comments
MAY aid clarity and `//` MAY temporarily disable code. Heredocs MAY hold
multiline strings. Imported content SHOULD live in `scripts/` or `files/`. Run
`terraform fmt` (add `-recursive` for subdirectories) and `terraform validate`
before commit (RECOMMENDED). TFLint MAY enforce extensions.

## Version control

Teams SHOULD keep one authoritative repository. Hosted repositories MUST be
private. Never commit `.terraform/`, state, or state backups. Exclude sensitive
variable files. The suggested ignore list includes `*.local.hcl`,
`terraform.tfvars`, and auto-loaded variable files.

Teams SHOULD commit `.terraform.lock.hcl` and avoid hand edits. Run
`terraform init` first after pulling (RECOMMENDED). Use
`terraform init -upgrade` for upgrades.

## Secrets

Secrets MUST NOT be hard-coded. Credentials MUST come from the environment or a
secure vault. Prefer `TF_VAR_` environment variables for other secrets. Apply
output MUST conceal secrets via `sensitive = true`. State can still contain
plaintext. Encrypt it at rest. TS-59 mentions encrypted state in private Git
but separately prohibits committing state to source repositories.

## Remote state and back-ends

Secure remote storage is RECOMMENDED for collaboration. Remote state MUST be
private, encrypted at rest, and locked with `use_lockfile` to prevent
concurrent applies. Confirm back-end support.

## Provisioners

Teams SHOULD keep scripts separate and minimal, preferably under `scripts/`.
Use them only where Terraform lacks support because it cannot manage the
resulting resources.

## Organizing Terraform code

Make definitions easy to find. Adapt directories to environment, scale, region,
and resource group. Separate Terraform from unrelated files. Recommended root
files include `terraform.tf` for version constraints, `backend.tf`,
`providers.tf`, `main.tf`, `variables.tf`, `locals.tf`, and `outputs.tf`. Each
project MUST have one default unaliased provider configuration.

Group related resources, put dependencies first, and keep data sources near
consumers unless numerous enough for `data.tf`. Loop over genuine replicas.
Define coincidentally similar resources separately. Describe blocks wherever
supported.

Parameterize deployment differences. Variables MUST live in `variables.tf` with
descriptions. Specify types, alphabetize inputs and outputs, name booleans
positively. Numeric inputs, locals, and outputs MUST include units in their
names. Prefer root defaults and validation blocks where practical. Define
shared locals in `locals.tf` and file-specific ones at the top.

Use overrides sparingly. Adjacent comments MUST flag affected original
definitions. Prefer `*_override.tf` for larger projects. TS-59 lists both
`override.tf` and `overrides.tf` for consolidated overrides. Verify the
filename before relying on it.

Prefer flat, environment-independent modules with configurable tags. Each MUST
have a README, `variables.tf`, `main.tf`, and `outputs.tf`. Document required
and optional inputs and outputs. Complex modules SHOULD supply self-contained
documented examples. Record ownership in large shared collections. Use `moved`
blocks when extracting resources to prevent recreation.

## Testing

Start with static validation and formatting. Review plans, test real
deployments in isolated pre-production with dummy data, stage changes
dependency first, and consider blue-green cutovers for critical systems. Plan
rollback via revisions or snapshots and automate where possible. Run plans
regularly to detect drift.

## Modules

Teams SHOULD create single-purpose modules for reuse or a coherent abstraction.
Avoid shared globals and environment assumptions. Inputs MAY omit defaults.
Only roots may configure providers and back-ends. Modules SHOULD declare
minimum provider versions. The organization section suggests `terraform.tf` and
the reuse layout suggests `versions.tf`.

Version reusable modules independently. Pin external sources to releases,
review changelogs, and upgrade deliberately. Consult HashiCorp reference
architectures for enterprise deployments.

## Workspaces and state scope

Each environment SHOULD have separate state. Production and pre-production MUST
NOT share it. Prefer distinct roots and back-end paths or workspaces. CLI
workspaces suit ephemeral copies of identical configurations and SHOULD NOT
manage divergent long-lived environments. State SHOULD group only resources
with shared deployment and lifecycle, including in HCP workspaces.

## Native testing with terraform test

Prefer `terraform test` for reusable modules. Place `.tftest.hcl` files under
`tests/`. Runs share state within a file. Use `plan` for proposed values,
`apply` for real resources, and mocks for offline checks. Use `assert` with
`condition` and `error_message` to test input effects, document behavior, and
catch regressions.
