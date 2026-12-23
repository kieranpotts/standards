# TS-51: Amazon Web Services (AWS)

<!-- 📝 DRAFT -->

<!--
Compact version of TS-51 for AI agents.

Apply when managing AWS accounts, identities, resources, and networks. You
SHOULD consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT invent account boundaries, tag owners, or CIDR allocations. You
SHOULD flag missing conventions and conflicting constraints for clarification.

Source: https://kieranpotts.com/standards/051
-->

Consistent resource metadata, identity policies, and network boundaries help
teams automate governance and keep workloads isolated across AWS accounts.

## Identity and access management

The AWS root account SHOULD be reserved for root-only operations.

Other work SHOULD use non-root identities.

The root account MUST be protected with a strong password and multi-factor
authentication (MFA).

The root account SHOULD have no access keys.

Its activity SHOULD trigger alerts.

Teams SHOULD delegate administration, and enable non-root billing access as
needed.

Teams SHOULD use IAM (Identity and Access Management) for users, groups, roles,
and policies.

Policies MAY attach directly to users.

Groups are RECOMMENDED.

IAM Identity Center centralizes identities, federation, and single sign-on
(SSO).

AWS Organizations groups accounts under a management account.

Product subaccounts ease delegation and future expansion.

## Resource naming conventions

Names MUST follow a consistent, machine-readable format across accounts.

Names SHOULD lead with purpose, omit supplementary metadata, accommodate
resource-specific subsets, and remain provider-neutral where practical.

Name components SHOULD be short, lowercase, ASCII alphanumeric.

Single hyphen separators are RECOMMENDED.

Components SHOULD NOT contain hyphens.

TS-51 suggests these components, in order: organization, account, project,
description, environment, resource, location, instance, and suffix.

A consistent registered business or trademark prefix is RECOMMENDED.

An account identifier is REQUIRED in multi-account organizations.

Single accounts MAY omit the account identifier, or identify a business unit.

Names MUST include the project, unless the account identifies it.

An optional module distinguishes components.

Environment is required for environment-specific resources, unless otherwise
identified.

Names SHOULD use common abbreviations.

Resource type is REQUIRED.

A generic enumeration is RECOMMENDED, or the provider's convention, such as the
AWS ARN (Amazon Resource Name) service field.

Teams SHOULD check local rules before validating names.

The standard's template calls one field "description", and its table calls the
same field "module". Some abbreviations also differ from the table's
constraints. For example, the table specifies three or four letters for
environments, yet the examples include `qa` and `stage`.

Names SHOULD include location, for potential cross-location replicas.

Location SHOULD use provider regions without hyphens, and optionally an
availability zone letter.

Global resources MAY omit location.

Redundant instances SHOULD have three-digit numbers.

Where uniqueness matters, a random suffix is RECOMMENDED.

Global buckets often use account IDs.

One example name is `hackscorp-arundel-publicapi-prod-vm-useast1a-001`.

## Resource tagging strategy

Tags SHOULD carry supplementary metadata, and reflect organizational needs.

Teams SHOULD identify stakeholders.

Each organization SHOULD assign owners per use case, including grouping, cost
allocation, compliance, automation, and IAM conditions.

Teams SHOULD start small, distinguish required, conditional, and optional tags,
and audit and enforce coverage.

Cost tags have no retroactive effect.

AWS-style lowercase hyphenated keys.

Consistent colon-delimited business and account prefixes, are RECOMMENDED.

Tags are case-sensitive.

Tags are case-sensitive, and SHOULD use American spelling.

## Environment isolation

Separate accounts per environment simplify isolation.

Within product accounts, distinct production and pre-production roles.

Environment tags enforced by IAM, are RECOMMENDED.

Production and pre-production VPCs SHOULD be separate, without peering.

Teams SHOULD use private data and processing subnets.

NAT gateways, routes, RDS instances, DynamoDB tables, buckets, KMS keys,
parameter paths.

Secrets SHOULD be separate by environment.

Terraform state SHOULD be kept in separate buckets, with different access
policies.

## Virtual private clouds (VPCs)

A VPC SHOULD use an RFC 1918 private range, with a prefix from `/16` through
`/28`.

Teams SHOULD NOT use `172.17.0.0/16`, to prevent service conflicts.

Subnets SHOULD be smaller than their VPC.

Subnets MUST NOT overlap within a VPC.

Teams SHOULD standardize sizing where helpful.

Teams SHOULD plan capacity for growth, excluding the first four addresses and
the last address of each subnet.
