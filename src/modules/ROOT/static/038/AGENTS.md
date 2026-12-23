# TS-38: Node.js Applications

<!-- 📝 DRAFT -->

<!--
Compact version of TS-38 for AI agents.

Apply when building, configuring, deploying, or operating Node.js applications.
You SHOULD consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

You MUST NOT invent runtime targets, module compatibility, or shutdown
deadlines. You SHOULD flag missing or ambiguous platform and configuration
requirements for clarification.

Source: https://kieranpotts.com/standards/038
-->

TS-38 covers the runtime behavior of Node.js applications.

TS-36 (ECMAScript) covers the language, TS-21 (HTTP APIs) covers HTTP APIs,
TS-52 (Security and Secrets Management) covers secrets, and TS-49 (Cloud
Platform Engineering) covers deployment.

## Module system

Applications MUST declare `"type"` in `package.json` as `"module"` or
`"commonjs"`.

ESM (ECMAScript modules) are RECOMMENDED for new applications.

New CommonJS applications require a specific reason.

Existing CommonJS applications MAY retain it where migration costs outweigh the
benefits.

A file MUST NOT mix `require()` and `import`.

Interoperability boundaries SHOULD be minimized.

ESM MUST use `import()` for lazy or conditional loading.

Computed CommonJS paths that impair static analysis SHOULD be avoided.

`.js` is RECOMMENDED for the declared format.

Overrides MUST use `.mjs` for ESM or `.cjs` for CommonJS.

Built-in modules MUST be imported with the `node:` prefix.

## Package management

Applications MUST commit their lockfile.

Applications MUST declare Node.js constraints in `engines`.

Applications MUST separate runtime `dependencies` from build, test, and lint
`devDependencies`.

Caret ranges are RECOMMENDED, unless local patches or breaking updates justify
exact versions.

Teams MAY consider multi-stage container builds.

CI MUST install with frozen resolution, such as `npm ci`.

CI MUST scan for known vulnerabilities.

Scanning MUST NOT replace review before adding a package.

## Configuration and environment

Non-secret, environment-specific values SHOULD be injected through environment
variables.

Applications MUST parse and validate `process.env` once at startup, into typed
configuration.

A missing required value, or an invalid value, MUST trigger an immediate
nonzero exit with an error that identifies the variable.

Local development MAY load a `.env` file.

The `.env` file MUST be ignored by Git.

Deployments MUST NOT rely on it.

A safe `.env.example` that covers every variable name SHOULD be committed.

Production secrets MUST NOT travel through plain environment variables.

## Process lifecycle and signals

Long-running processes MUST shut down gracefully on `SIGTERM`.

Graceful shutdown SHOULD stop accepting work, drain requests, and release
resources.

A forced exit SHOULD be set before the orchestrator's grace period ends.

Applications MUST handle `uncaughtException` and `unhandledRejection` by
logging full context and exiting.

Applications SHOULD rely on external supervision to restart compromised
processes.

A process MUST NOT resume serving after such an error.

## Error handling and logging

Code SHOULD distinguish expected operational failures from programming bugs,
preferably via custom error classes.

Code SHOULD handle anticipated failures, and favor restarting after bugs.

A central handler MUST inspect `isOperational`.

Operational errors can expose `statusCode` and `message`.

Other errors SHOULD be logged in full, and answered with a generic 500 that
exposes no internals.

Logs MUST be structured.

Logs SHOULD include correlation IDs from `warn` level upward.

`console.log` MUST stay strictly local, and off shared branches.

## Stateless scaling

CPU-intensive work blocks the event loop.

Applications MUST scale horizontally behind a load balancer, using independent
stateless processes.

Request-dependent sessions, cache data.

Counters SHOULD be externalized into shared stores.

Applications MUST NOT rely on in-process threading for scaling.

`worker_threads` SHOULD be reserved for isolated, expensive computations.

Single-host `cluster` MAY use multiple cores.

One process per container is RECOMMENDED, with the orchestrator scaling
replicas across hosts.
