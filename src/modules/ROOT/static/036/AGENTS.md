# TS-36: ECMAScript (JavaScript/TypeScript)

<!--
Compact version of TS-36 for AI agents.

Apply when writing, reviewing, testing, or distributing JavaScript and
TypeScript for browsers and other runtimes. Consult the full standard for
details, examples, and exceptions. The full standard takes precedence over this
summary.

Do not invent runtime support, package consumers, or type guarantees. Flag
missing or ambiguous compatibility and data contracts for clarification.

Source: https://kieranpotts.com/standards/036
-->

Distinguish ECMAScript features from host APIs supplied by browsers or Node
when designing and packaging applications.

## Language fundamentals

JavaScript files MUST be UTF-8 with lowercase `.js` names, hyphens permitted and
no other punctuation in the stem. Use spaces and line terminators only. Escape
other whitespace with standard escapes where available. Never use octal escapes.
Comment nonprintables and explain printable Unicode escapes with literal
characters.

Prefer primitives and literals. Scale decimal amounts to integers or use decimal
libraries. BigInt requires native support. Use strict equality, explicit checks
where falsy values differ, `??` for nullish defaults and `?.` for optional
access. Prefer `includes`, `some`, `every`, `filter` and `map`. Iterate values
with `for...of`, object properties with `for...in`.

Terminate statements with semicolons except `for`, function declarations, `if`,
`switch`, `try` and `while`. Keep returned expressions and opening braces on
their initiating lines. Favor braced controls and new-line `else`. Never
intentionally fall through cases. Explain complex regular expressions.

## Syntax and style

Prefer two spaces, single quotes, under 80 columns and automated CI formatting
and linting. Use UpperCamelCase classes, lowerCamelCase functions and
`lower_case` variables and properties. Prefer nouns for pure operations, verbs
for side effects, `make` factories and assertion-like booleans. Prefer `const`,
then `let` for reassignment, avoiding `var` and globals. Pass or locally declare
function inputs.

Use American English sentences and `//` for ordinary comments, preferably on
separate lines. Start every JS/TS file with one multiline file docblock. Other
docblocks require one preceding blank line and immediate adjacency to
declarations. Separate descriptions from tags. Never use aligned tag columns,
HTML, contact details, `@since` or `@version`. Keep copyright and license tags
last. Examples MUST run independently. In TypeScript, omit types already
declared in the code.

Declare exported JavaScript variables with `@type`, include full unions, avoid
`any` and justify disabled checks. Document constructor parameters on
constructors. Function docblocks require one described `@returns` covering every
outcome including promises and undefined. Leave thrown types unbraced. Prefer
repository `checkJs` plus per-file check directives.

## Functions

Use expressions assigned to `const`, preferably arrows with lexical `this`.
Reserve declarations for constructors or rebindable receivers. Prefer default
and rest parameters, defaults last, and objects for non-obvious returns. Watch
closure retention. Modules usually remove the need for immediately invoked
expressions.

## Objects and classes

Never modify unowned objects including native and host APIs. Prefer dot access,
computed brackets when needed, assignment for updates and definition for
explicit attributes. Compare object identity deliberately. Provide meaningful
`toString()`.

Declare classes before use. Use native `#` privacy, never TypeScript `private`.
Favor immutable single-purpose classes, constructor injection, composition and
substitutable subclasses.

## Modules

Write ESM in `.js` or `.ts`. Necessary CommonJS exceptions require `.cjs`.
Migrate dependencies first. Prefer named exports and canonical imports, aliasing
only for conflicts. Specify relative filenames. Public libraries require
relative internal paths. Reserve the tilde source alias for in-house
applications.

Prefer ESM dependencies. Import CommonJS as a whole. Use JSON import attributes
or parse files directly. Split lazy code with `import()`. Web scripts MUST load
externally as modules or bundles. Never inline handlers. Supply server data via
component `data-*` or shared head metadata.

## Packages and tooling

Require `package.json` with explicit `type`, Markdown README, plain-text license
and API `lib/` or CLI `bin/` or both. Public packages require unique names and
registry versions. Prefer scopes, `"type": "module"`, published file allowlists
and explicit exports preserving prior entry points for compatibility. Libraries
targeting CommonJS require stateless hybrid distributions with conditional
exports.

Prefer separate package and repository manifests for production and peer
dependencies versus development tools and scripts. Repository manifests MUST set
`private` true. Prefer narrower development engines, one package manager (Yarn),
workspaces, local installs and minimal transpilation. Keep packages cohesive and
dependencies acyclic. Test installation and consumption before publishing.

## Dependency management

Minimize dependencies, prefer maintained LTS versions and inject dependencies.
Audit before adoption and every upgrade. Require regression coverage and manual
end-to-end testing even for patches and regenerated locks. Track major releases
and upgrade SLA dependencies before end of life. Schedule maintenance early in
release cycles.

Prefer patch ranges in production, manually adopting needed minor and major
versions. Carets MAY suit development. Prefer committing application runtime
dependencies where practical for reproducibility.

## TypeScript

Use TypeScript to check all JavaScript, including JSDoc where appropriate.
Standalone JavaScript packages MUST export `.d.ts` declarations. Favor a
supported ECMAScript-like subset for applications benefiting from conversion.
Guard uncertain values and use non-null assertions sparingly. Prefer definite
assignment when guaranteed for all instances.

## Asynchronous programming

Prefer promises and `async` functions. Never use async callbacks in `forEach` or
similar APIs that ignore returned promises. Use sequential loops, async
iterators or concurrent promises. Choose `all` for collective success,
`allSettled` for every outcome, `race` for first settlement or `any` for first
fulfillment. Avoid redundant promise constructors. Hide asynchronous
initialization behind consuming methods.

## Functional programming

Compose pure, predictable transformations where practical. Isolate effects,
favor immutable updates and consider copying costs. For currying prefer fixed
arity, iterators first and data last. Too few arguments require throwing an
Error or returning a function accepting the rest. Exit recursion at its base
case.

## Runtimes

Prefer supported Node LTS baselines. Short-lived targets require business
justification. Dropping major Node support requires a package major release.
Declare engines, use `node:` imports and prefer promise APIs. Detect required
host features directly. Prefer portable utilities and validate dates by
timestamp.

## Architecture and design

Favor TypeScript across suitable tiers while accounting for common dependency
and runtime failures. Share only host-independent logic and contracts in
versioned packages. Keep changes additive while older clients remain. Validate
all external inputs at runtime. Avoid confusing overloads. Separate interfaces,
application coordination, domain language and replaceable infrastructure.

## Quality assurance

Prefer isolated ESM tests with Mocha, Chai and Sinon. Limit ESLint exceptions.
Throw Error subclasses for misuse. Wrap potentially throwing code in `try` with
`catch`, `finally` or both. Never use `eval` or `with`. Measure before
optimizing. Reserve polyfills for justified essential gaps. Prefer structured
production logging.

## Barrel files

A barrel such as `index.ts` re-exports a directory's symbols for centralized
consumption. Keep explicit ESM resolution requirements in mind.
