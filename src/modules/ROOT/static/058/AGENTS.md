# TS-58: Docker

<!--
Compact version of TS-58 for AI agents.

Apply when writing Dockerfiles and reviewing image builds or container
operation. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not assume approved images, versions, or health criteria. Flag unclear
service boundaries and credential sources for clarification.

Source: https://kieranpotts.com/standards/058
-->

Keep images small, repeatable, and easy to operate. TS-62 covers exposing
Docker commands through a self-documenting Makefile.

## Base images

Containers SHOULD use an organization-approved library of base images for
consistent security and compliance. Lightweight Linux distributions such as
Alpine are RECOMMENDED.

## Build process

Builds SHOULD minimize image size and remove unnecessary artifacts within the
same layer. Order instructions to preserve cache hits. Copy dependency
manifests and lockfiles, install dependencies, then copy frequently edited
sources. Multi-stage builds are RECOMMENDED to separate environment needs and
reduce production exposure.

## Image tags

Publish immutable versions and bump them for changes (RECOMMENDED). Prefer
specific versions when consuming images. Write `:latest` explicitly if
following the latest tag is intentional.

## Image labels

Metadata SHOULD follow Label Schema. Labels are OPTIONAL. Include
`org.label-schema.schema-version` on all images (RECOMMENDED), typically v1.0.
Other recommended fields under that prefix include `build-date` (RFC 3339),
`name`, `description` (300 characters maximum), `vcs-url`, `vcs-ref`,
`version`, and `docker.cmd`. Supply current values as needed.

## Security

Secrets SHOULD NOT be stored in containers. Image layers can expose them. Teams
SHOULD mount credentials at runtime and follow TS-52.

## Monitoring

Application containers SHOULD include frequent production health checks limited
to the container and its application, such as a local HTTP probe. The text
mentions database ports as an example but explicitly advises against monitoring
dependent services.

## Running multiple processes

Each container SHOULD run one service. Connect separate containers through
networks and volumes. The main `ENTRYPOINT` or `CMD` process MAY fork workers
and is responsible for managing children. Use `--init` if it cannot reap them
reliably. Where multiple services are necessary, use a wrapper script or a
process manager such as `supervisord`.
