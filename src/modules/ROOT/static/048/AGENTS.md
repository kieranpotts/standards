# TS-48: Environment Variables

<!--
Compact version of TS-48 for AI agents.

Apply when configuring applications across deployments. Consult the full
standard for details, examples, and exceptions. The full standard takes
precedence over this summary.

Do not invent credentials or deployment values. Flag unclear defaults and
required inputs for clarification.

Source: https://kieranpotts.com/standards/048
-->

Environment variables let operators change deployment configuration
independently of application code across languages and platforms.

## What counts as config

Config varies between deploys, including per-developer or per-instance
settings. Anything that publishing the repository would expose about a
deployment, such as credentials or internal hostnames, MUST move into
environment variables. Invariant routing, templating, and module wiring SHOULD
NOT be externalized.

## Core requirements

Environment-specific configuration MUST live in environment variables.
Applications SHOULD supply sensible production-optimized defaults. Security
credentials MUST default to empty. Treat configuration as external input.
Values MUST be validated and sanitized before use, potentially against a
schema.

## Granularity

Variables MUST control independent concerns, one per setting. Use
`DATABASE_URL` with a different value per deployment. Prefixing names with
`STAGING_` or `PRODUCTION_` multiplies controls and invites omissions. Named
deployment environments can still govern branch deployment.
