# TS-51: Amazon Web Services (AWS)

<!--
Compact version of TS-51 for AI agents.

Apply when managing AWS accounts, identities, resources, and networks. Consult
the full standard for details, examples, and exceptions. The full standard
takes precedence over this summary.

Do not invent account boundaries, tag owners, or CIDR allocations. Flag missing
conventions and conflicting constraints for clarification.

Source: https://kieranpotts.com/standards/051
-->

Consistent resource metadata, identity policies, and network boundaries help
teams automate governance and keep workloads isolated across AWS accounts.

## Identity and access management

Reserve root for root-only operations. Other work SHOULD use non-root
identities. Protect root with a strong password and MFA. It SHOULD have no
access keys and activity SHOULD trigger alerts. Delegate administration and
enable non-root billing access as needed.

Use IAM for users, groups, roles, and policies. Policies MAY attach directly to
users but groups are RECOMMENDED. IAM Identity Center centralizes identities,
federation, and SSO. AWS Organizations groups accounts under a management
account. Product subaccounts ease delegation and future expansion.

## Resource naming conventions

Names MUST follow a consistent, machine-readable format across accounts. They
SHOULD lead with purpose, omit supplementary metadata, accommodate
resource-specific subsets, and remain provider-neutral where practical. Keep
components short, lowercase ASCII alphanumeric. Single hyphen separators are
RECOMMENDED and components SHOULD NOT contain hyphens.

TS-51 suggests organization, account, project, description, environment,
resource, location, instance, and suffix in order. A consistent registered
business or trademark prefix is RECOMMENDED. An account identifier is REQUIRED
in multi-account organizations. Single accounts MAY omit it or identify a
business unit. Include the project (REQUIRED unless the account identifies it).
An optional module distinguishes components.

Environment is required for environment-specific resources unless otherwise
identified. Use common abbreviations. Resource type is REQUIRED. Prefer a
generic enumeration or follow the provider's convention, such as the AWS ARN
service field. Check local rules before validating names. The template calls
one field description and the table calls it module. Some abbreviations differ
from the table constraints. For example, the table specifies three or four
letters for environments, yet the examples include `qa` and `stage`.

Names SHOULD include location for potential cross-location replicas, using
provider regions without hyphens and optionally an AZ letter. Global resources
MAY omit location. Redundant instances SHOULD have three-digit numbers. Where
uniqueness matters, a random suffix is RECOMMENDED. Global buckets often use
account IDs. One example is `hackscorp-arundel-publicapi-prod-vm-useast1a-001`.

## Resource tagging strategy

Tags SHOULD carry supplementary metadata and reflect organizational needs.
Identify stakeholders. Each organization SHOULD assign owners per use case,
including grouping, cost allocation, compliance, automation, and IAM
conditions. Start small, distinguish required, conditional, and optional tags,
and audit and enforce coverage. Cost tags have no retroactive effect.

AWS-style lowercase hyphenated keys and consistent colon-delimited business and
account prefixes are RECOMMENDED. Tags are case-sensitive and SHOULD use
American spelling.

## Environment isolation

Separate accounts per environment simplify isolation. Within product accounts,
distinct production and pre-production roles and environment tags enforced by
IAM are RECOMMENDED. Keep production and pre-production VPCs separate without
peering.

Use private data and processing subnets. Separate NAT gateways, routes, RDS
instances, DynamoDB tables, buckets, KMS keys, parameter paths, and secrets by
environment. Keep Terraform state in separate buckets with different access
policies.

## Virtual private clouds (VPCs)

Choose an RFC 1918 range with a prefix from `/16` through `/28`. Avoid
`172.17.0.0/16` to prevent service conflicts. Subnets SHOULD be smaller than
their VPC and MUST NOT overlap within it. Standardize sizing where helpful.
Teams SHOULD plan capacity for growth, excluding the first four and last
address of each subnet.
