# TS-58: Docker

<!-- 📝 DRAFT -->

<!--
Compact version of TS-58 for AI agents.

Apply when writing Dockerfiles and reviewing image builds or container
operation. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT assume approved images, versions, or health criteria. You SHOULD
flag unclear service boundaries and credential sources for clarification.

Source: https://kieranpotts.com/standards/058
-->

Docker images SHOULD be small, repeatable, and easy to operate.

TS-62 (Make) covers exposing Docker commands through a self-documenting
Makefile.

## Base images

Containers SHOULD use an organization-approved library of base images, for
consistent security and compliance.

Lightweight Linux distributions, such as Alpine, are RECOMMENDED.

## Build process

Builds SHOULD minimize image size, and remove unnecessary artifacts within the
same layer.

Instructions SHOULD be ordered to preserve cache hits.

Builds SHOULD copy dependency manifests and lockfiles, then install
dependencies, and only then copy frequently edited sources.

Multi-stage builds are RECOMMENDED, to separate environment needs and reduce
production exposure.

## Image tags

Teams SHOULD publish immutable versions, and bump them for changes.

Consumers SHOULD prefer specific versions when consuming images.

If following the latest tag is intentional, `:latest` SHOULD be written
explicitly.

## Image labels

Metadata SHOULD follow Label Schema.

Labels are OPTIONAL.

All images SHOULD include `org.label-schema.schema-version`, typically `1.0`.

Other recommended fields under that prefix include `build-date` (in RFC 3339
format), `name`, `description` (300 characters maximum), `vcs-url`, `vcs-ref`,
`version`, and `docker.cmd`.

Images SHOULD supply current values as needed.

## Security

Secrets SHOULD NOT be stored in containers, because image layers can expose
them.

Teams SHOULD mount credentials at runtime, and follow TS-52 (Security and
Secrets Management).

## Monitoring

Application containers SHOULD include frequent production health checks.

Health checks SHOULD be limited to the container and its application, such as a
local HTTP probe.

The standard mentions database ports as an example, but explicitly advises
against monitoring dependent services.

## Running multiple processes

Each container SHOULD run one service.

Separate containers SHOULD be connected through networks and volumes.

The main `ENTRYPOINT` or `CMD` process MAY fork workers.

Is responsible for managing its children.

If the main process cannot reap children reliably, teams SHOULD use `--init`.

Where multiple services are necessary, teams SHOULD use a wrapper script or a
process manager such as `supervisord`.
