# TS-38: Node.js Applications

<!--
Compact version of TS-38 for AI agents.

Apply when building, configuring, deploying, or operating Node.js applications.
Consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

Do not invent runtime targets, module compatibility, or shutdown deadlines. Flag
missing or ambiguous platform and configuration requirements for clarification.

Source: https://kieranpotts.com/standards/038
-->

TS-38 covers Node.js application runtime behavior. Consult TS-36 for the
language, TS-21 for HTTP APIs, TS-52 for secrets and TS-49 for deployment.

## Module system

Applications MUST declare `"type"` in `package.json` as `"module"` or
`"commonjs"`. Prefer ESM for new applications. New CommonJS applications require
a specific reason. Existing ones MAY retain it where migration costs outweigh
benefits.

Never mix `require()` and `import` in one file. Minimize interoperability
boundaries. ESM MUST use `import()` for lazy or conditional loading. Avoid
computed CommonJS paths that impair static analysis. Prefer `.js` for the
declared format. Overrides require `.mjs` for ESM or `.cjs` for CommonJS.
Built-ins MUST use `node:`.

## Package management

Applications MUST commit their lockfile, declare Node.js constraints in
`engines` and separate runtime `dependencies` from build, test and lint
`devDependencies`. Prefer caret ranges unless local patches or breaking updates
justify exact versions. Consider multi-stage container builds.

CI MUST install with frozen resolution such as `npm ci` and scan for known
vulnerabilities. Scanning MUST NOT replace review before adding a package.

## Configuration and environment

Inject non-secret, environment-specific values through environment variables.
Applications MUST parse and validate `process.env` once at startup into typed
configuration. Missing required or invalid values MUST trigger immediate nonzero
exit with an error identifying the variable.

Local development MAY load `.env`. It MUST be ignored by Git and deployments
MUST NOT rely on it. Commit a safe `.env.example` covering every name.
Production secrets MUST NOT travel through plain environment variables.

## Process lifecycle and signals

Long-running processes MUST shut down gracefully on `SIGTERM`. Stop accepting
work, drain requests and release resources. Set a forced exit before the
orchestrator's grace period ends.

Applications MUST handle `uncaughtException` and `unhandledRejection` by logging
full context and exiting. Rely on external supervision to restart compromised
processes. Never resume serving.

## Error handling and logging

Distinguish expected operational failures from programming bugs, preferably via
custom error classes. Handle anticipated failures and favor restarting after
bugs. A central handler MUST inspect `isOperational`. Operational errors can
expose `statusCode` and `message`. Log others in full and return a generic 500
without internals.

Logs MUST be structured. Include correlation IDs from `warn` upward. Keep
`console.log` strictly local and off shared branches.

## Stateless scaling

CPU-intensive work blocks the event loop. Applications MUST scale horizontally
behind a load balancer using independent stateless processes. Externalize
request-dependent sessions, cache data and counters into shared stores. Never
rely on in-process threading for scaling. Reserve `worker_threads` for isolated
expensive computations.

Single-host `cluster` MAY use multiple cores. Prefer one process per container
and let the orchestrator scale replicas across hosts.
