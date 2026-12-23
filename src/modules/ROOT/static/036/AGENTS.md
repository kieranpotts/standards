# TS-36: ECMAScript (JavaScript/TypeScript)

<!-- 📝 DRAFT -->

<!--
Compact version of TS-36 for AI agents.

Apply when writing, reviewing, testing, or distributing JavaScript and
TypeScript for browsers and other runtimes. You SHOULD consult the full standard
for details, examples, and exceptions. The full standard takes precedence over
this summary.

You MUST NOT invent runtime support, package consumers, or type guarantees. You
SHOULD flag missing or ambiguous compatibility and data contracts for
clarification.

Source: https://kieranpotts.com/standards/036
-->

Teams SHOULD distinguish ECMAScript language features from host APIs supplied
by browsers or Node.js, when designing and packaging applications.

## Language fundamentals

JavaScript files MUST be UTF-8, with lowercase `.js` names.

File names MAY contain hyphens.

File names MUST NOT contain other punctuation in the stem.

Source SHOULD use spaces and line terminators only as whitespace.

Other whitespace SHOULD be escaped with standard escapes where available.

Octal escapes MUST NOT be used.

Nonprintable characters SHOULD be commented.

Printable Unicode escapes SHOULD be explained with the literal characters.

Primitives and literals are RECOMMENDED.

Decimal amounts SHOULD be scaled to integers, or use decimal libraries.

BigInt requires native support.

Code SHOULD use strict equality, and explicit checks where falsy values
differ.

Code SHOULD use `??` for nullish defaults and `?.` for optional access.

`includes`, `some`, `every`, `filter`.

`map` are RECOMMENDED.

Values SHOULD be iterated with `for...of`, and object properties with
`for...in`.

Statements SHOULD end with semicolons, except those ending in `for`, function
declarations, `if`, `switch`, `try`, and `while`.

Returned expressions and opening braces SHOULD stay on their initiating lines.

Braced control statements and a new-line `else` are RECOMMENDED.

Code MUST NOT intentionally fall through `case` clauses.

Complex regular expressions SHOULD be explained.

## Syntax and style

Two spaces, single quotes.

Lines under 80 columns are RECOMMENDED.

Formatting and linting SHOULD be automated in CI.

Classes SHOULD use UpperCamelCase.

Functions SHOULD use lowerCamelCase.

Variables and properties SHOULD use `lower_case`.

Nouns are RECOMMENDED for pure operations, verbs for side effects, `make` for
factories, and assertion-like names for booleans.

`const` is RECOMMENDED, then `let` for reassignment.

Code SHOULD NOT use `var` or globals.

Function inputs SHOULD be passed in or declared locally.

Comments SHOULD use American English sentences, and `//` for ordinary
comments, preferably on separate lines.

Every JS and TS file SHOULD start with one multiline file docblock.

Other docblocks MUST be preceded by one blank line and be immediately adjacent
to the declarations they describe.

Docblocks SHOULD separate descriptions from tags.

Docblocks SHOULD NOT use aligned tag columns, HTML, contact details, `@since`,
or `@version`.

Copyright and license tags SHOULD come last.

Examples MUST run independently.

In TypeScript, docblocks SHOULD omit types that are already declared in the
code.

Exported JavaScript variables SHOULD be declared with `@type`, including full
unions.

Docblocks SHOULD NOT use `any`.

Docblocks SHOULD justify disabled checks.

Constructor parameters SHOULD be documented on the constructors.

Function docblocks MUST have one described `@returns` covering every outcome,
including promises and `undefined`.

Thrown types SHOULD be left unbraced.

Repository-wide `checkJs`, plus per-file check directives, is RECOMMENDED.

## Functions

Functions SHOULD be expressions assigned to `const`, preferably arrow functions
with lexical `this`.

Function declarations SHOULD be reserved for constructors or rebindable
receivers.

Default and rest parameters are RECOMMENDED, with defaults last.

Objects are RECOMMENDED for non-obvious returns.

Developers SHOULD watch closure retention.

Modules usually remove the need for immediately invoked function expressions.

## Objects and classes

Code MUST NOT modify objects it does not own, including native and host APIs.

Dot access is RECOMMENDED, with computed brackets when needed, assignment for
updates, and definition for explicit attributes.

Code SHOULD compare object identity deliberately.

Objects SHOULD provide a meaningful `toString()`.

Classes SHOULD be declared before use.

Classes SHOULD use native `#` privacy.

Classes MUST NOT use TypeScript `private`.

Immutable, single-purpose classes, constructor injection, composition.

Substitutable subclasses are RECOMMENDED.

## Modules

Code SHOULD be written as ESM (ECMAScript modules) in `.js` or `.ts` files.

Where CommonJS is necessary, files MUST use `.cjs`.

Dependencies SHOULD be migrated first.

Named exports and canonical imports are RECOMMENDED, aliasing only for
conflicts.

Imports SHOULD specify relative filenames.

Public libraries MUST use relative internal paths.

The tilde source alias SHOULD be reserved for in-house applications.

ESM dependencies are RECOMMENDED.

CommonJS modules SHOULD be imported as a whole.

Code SHOULD use JSON import attributes, or parse files directly.

Lazy code SHOULD be split with `import()`.

Web scripts MUST load externally, as modules or bundles.

Handlers MUST NOT be inlined.

Server data SHOULD be supplied via component `data-*` attributes or shared head
metadata.

## Packages and tooling

Packages MUST have a `package.json` with an explicit `type`, a Markdown README,
a plain-text license, and an API `lib/` directory, a CLI `bin/` directory, or
both.

Public packages MUST have unique names and registry versions.

Scopes, `"type": "module"`, published file allowlists.

Explicit exports that preserve prior entry points for compatibility are
RECOMMENDED.

Libraries targeting CommonJS MUST ship stateless hybrid distributions with
conditional exports.

Separate manifests are RECOMMENDED for the package and the repository.

The package manifest holds production and peer dependencies, and the repository
manifest holds development tools and scripts.

Repository manifests MUST set `private` to true.

Narrower development engines, one package manager (Yarn), workspaces, local
installs.

Minimal transpilation are RECOMMENDED.

Packages SHOULD be cohesive, and dependencies acyclic.

Teams SHOULD test installation and consumption before publishing.

## Dependency management

Teams SHOULD minimize dependencies, prefer maintained LTS (long-term support)
versions, and inject dependencies.

Teams SHOULD audit dependencies before adoption and at every upgrade.

Upgrades MUST have regression coverage and manual end-to-end testing, even for
patches and regenerated lock files.

Teams SHOULD track major releases.

Teams SHOULD upgrade dependencies that are bound by SLAs (service-level
agreements) before end of life.

Maintenance SHOULD be scheduled early in release cycles.

Patch ranges are RECOMMENDED in production, with needed minor and major
versions adopted manually.

Carets MAY suit development.

Committing application runtime dependencies is RECOMMENDED where practical, for
reproducibility.

## TypeScript

TypeScript SHOULD be used to check all JavaScript, including JSDoc where
appropriate.

Standalone JavaScript packages MUST export `.d.ts` declarations.

Applications that benefit from conversion SHOULD favor a supported
ECMAScript-like subset.

Code SHOULD guard uncertain values, and use non-null assertions sparingly.

Definite assignment is RECOMMENDED when it is guaranteed for all instances.

## Asynchronous programming

Promises and `async` functions are RECOMMENDED.

Code MUST NOT use async callbacks in `forEach` or similar APIs that ignore
returned promises.

Code SHOULD use sequential loops, async iterators, or concurrent promises
instead.

`all` SHOULD be chosen for collective success, `allSettled` for every outcome,
`race` for the first settlement, and `any` for the first fulfillment.

Redundant promise constructors SHOULD be avoided.

Asynchronous initialization SHOULD be hidden behind consuming methods.

## Functional programming

Pure, predictable transformations SHOULD be composed where practical.

Effects SHOULD be isolated.

Immutable updates are RECOMMENDED, with attention to copying costs.

For currying, fixed arity is RECOMMENDED, with iterators first and data last.

Too few arguments MUST either throw an Error or return a function that accepts
the rest.

Recursion MUST exit at its base case.

## Runtimes

Supported Node.js LTS baselines are RECOMMENDED.

Short-lived targets require business justification.

Dropping support for a major Node.js version requires a package major release.

Packages SHOULD declare engines, use `node:` imports, and prefer promise APIs.

Code SHOULD detect required host features directly.

Portable utilities are RECOMMENDED.

Dates SHOULD be validated by timestamp.

## Architecture and design

TypeScript SHOULD be used across suitable tiers, while accounting for common
dependency and runtime failures.

Only host-independent logic and contracts SHOULD be shared, in versioned
packages.

Changes SHOULD be additive while older clients remain.

All external inputs MUST be validated at runtime.

Confusing overloads SHOULD be avoided.

Designs SHOULD separate interfaces, application coordination, domain language,
and replaceable infrastructure.

## Quality assurance

Isolated ESM tests with Mocha, Chai.

Sinon are RECOMMENDED.

ESLint exceptions SHOULD be limited.

Misuse SHOULD throw Error subclasses.

Potentially throwing code SHOULD be wrapped in `try` with `catch`, `finally`,
or both.

Code MUST NOT use `eval` or `with`.

Teams SHOULD measure before optimizing.

Polyfills SHOULD be reserved for justified, essential gaps.

Structured production logging is RECOMMENDED.

## Barrel files

A barrel, such as `index.ts`, re-exports a directory's symbols for centralized
consumption.

Authors SHOULD keep explicit ESM resolution requirements in mind.
