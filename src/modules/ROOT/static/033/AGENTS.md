# TS-33: Java

<!-- 📝 DRAFT -->

<!--
Compact version of TS-33 for AI agents.

Apply when writing, reviewing, testing, or documenting Java code and its use of
platform APIs. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent supported JDK versions, framework constraints, or API
contracts. You SHOULD flag missing or ambiguous compatibility and lifecycle
requirements for clarification.

Source: https://kieranpotts.com/standards/033
-->

TS-33 adapts Google's Java style guide, alongside TS-7 (Code Design), TS-13
(Functional Testing), and TS-57 (Logging, Monitoring, Observability).

Established, consistent local style is RECOMMENDED.

Alternative designs MAY suit the problem or framework.

Pitfall markers in the standard do not change requirement levels.

## Terminology

Class-like constructs include classes, interfaces, records, enums, and
annotation types.

Members include fields, methods, constructors, and nested classes.

Block-like constructs include bodies and initializers.

Comments explain implementation, whereas Javadoc specifies APIs.

## Source files

A `.java` filename MUST match its main type exactly.

One type per file is RECOMMENDED, within roughly 2,000 lines.

Files MUST use UTF-8, LF line endings, and spaces.

Other whitespace SHOULD be escaped with standard escapes, then Unicode
escapes.

Printable Unicode is RECOMMENDED.

Unfamiliar escapes SHOULD be explained.

File contents SHOULD be ordered as: required notices, package, imports, the
main type, and any tightly coupled helpers that are not shared.

The public type SHOULD come first.

Sections and top-level constructs SHOULD be separated by one blank line.

Packages are REQUIRED, except in `module-info.java`.

Directives in `module-info.java` SHOULD follow the order `requires`
(`transitive static`), `exports`, `opens`, `uses`, `provides`.

`package-info.java` MUST NOT contain types.

TS-33 also permits JDK 25 compact source files without packages, for teaching
and small programs, despite its general package requirement.

## Naming conventions

Identifiers SHOULD use English, preferably American.

Identifiers SHOULD be restricted to ASCII letters, digits, and limited
underscores.

Package segments SHOULD be lowercase alphanumeric.

Reversed domains are RECOMMENDED for distributed code.

Types SHOULD use UpperCamelCase.

Methods, fields, variables.

Parameters SHOULD use lowerCamelCase.

Singular nouns are RECOMMENDED for entities, and verbs for methods.

Type variables SHOULD be `T` or `RequestT`.

`UPPER_SNAKE_CASE` SHOULD be reserved for deeply immutable, side-effect-free
`static final` constants.

Test names MUST match the build's test discovery, usually `*Test`.

JUnit methods MAY separate phrases with underscores.

## Code style

Indentation SHOULD use consistent spaces, preferably two per level.

Four spaces per level MAY be used instead.

Continuation lines SHOULD be indented by four additional spaces.

Each line SHOULD contain one statement.

Lines SHOULD target 80 columns.

Lines SHOULD wrap beyond 120 where practical.

Package and import statements MUST NOT be wrapped.

Line breaks SHOULD come before chained dots and ternary operators.

Commas SHOULD stay attached to the preceding token.

Braces SHOULD follow the K&R style, with exceptions for readability.

Control statement bodies MUST always use braces.

Members SHOULD be separated by one blank line, except for grouped fields.

Comments SHOULD be aligned.

Code SHOULD NOT have trailing whitespace.

Clarifying parentheses SHOULD be retained.

## Programming constructs

Explicit imports are RECOMMENDED, with static imports before ordinary imports
in separate ASCII-sorted groups.

Each variable SHOULD be declared on its own line, except in loop headers.

Variables SHOULD be initialized near their use.

Code SHOULD avoid shadowing and nested assignments.

`var` SHOULD be used only for obvious, short-lived types.

Diamond or generic calls combined with `var` require arguments that supply the
type.

Overloads SHOULD be grouped.

Visibility SHOULD be minimized.

Explicit API constructors, final classes.

Immutable fields are RECOMMENDED.

Constructors MUST NOT invoke overridable methods during initialization.

Code MUST NOT override `finalize`.

Code MUST NOT mutate hash keys.

A class that overrides `equals` MUST override `hashCode`, using only the
equality fields.

Validated records with defensive copies.

Sealed closed hierarchies, are RECOMMENDED.

Extension APIs MUST NOT be sealed.

Enums MUST have final, immutable state and no setters.

Code MUST NOT persist enum ordinals or depend on them.

Declaration annotations SHOULD be placed before modifiers, and type annotations
immediately before types.

Class annotations SHOULD each be on a separate line.

`@Override` is REQUIRED wherever legal, except for deprecated parents.

Warnings SHOULD be fixed, or narrowly suppressed with justification.

Static members SHOULD be accessed through their class.

Resources MUST be closed deterministically.

Separate try-with-resources declarations are RECOMMENDED, and they are
mandatory for resource streams.

Other releases SHOULD be protected immediately with `finally`.

A `finally` block MUST NOT return or transfer control out of itself.

Bounded executors are RECOMMENDED for CPU work.

Virtual threads, one per blocking task, with separate resource limits, are
RECOMMENDED for blocking work.

Code SHOULD arrange shutdown and inspect submitted futures.

Tasks MUST NOT wait within the same fixed pool.

Repeating tasks that need continuity MUST log and catch failures.

Blocking future stages SHOULD use async methods with explicit executors.

Errors in detached chains SHOULD be handled.

Compound updates SHOULD be atomic.

Code MUST NOT modify a map within its atomic callbacks.

When locking, all accesses SHOULD be guarded by the same lock.

Code MUST NOT lock on strings, boxed primitives, or value-based objects.

Code SHOULD loop around `wait`, and remove thread-local values in `finally`.

Narrow exception handling is RECOMMENDED.

Unchecked failures SHOULD be used at boundaries.

Public preconditions SHOULD be explicit.

Production checks MUST NOT rely on assertions.

Empty catch blocks SHOULD be explained.

Code SHOULD preserve interruption.

Unavoidable outer broad catches SHOULD be documented and recorded.

Switch expressions MUST use arrows.

Switches SHOULD be exhaustive.

Switches SHOULD include `default`, unless they cover all enum or sealed cases
with missing-case checks.

Fall-through SHOULD be marked.

New lambda interfaces MUST have `@FunctionalInterface`.

Simple sequential pipelines are RECOMMENDED.

Parallel streams MUST avoid blocking and shared mutable state.

Parallel streams MUST use associative reduction.

## Types

Literals SHOULD use an uppercase `L` suffix.

Multiline text blocks are RECOMMENDED.

Array brackets SHOULD be placed on the type.

Raw generic types MUST NOT be used.

General interfaces are RECOMMENDED, with producer `extends` and consumer
`super`.

Safe varargs SHOULD be marked only if the array is neither written nor exposed.

Internal collections SHOULD be protected.

Code SHOULD avoid structural edits during enhanced iteration, unless supported.

Values SHOULD be compared by equality methods, with enum identity permitted.

Comparators MUST NOT subtract integers.

Comparators SHOULD break ties between sorted keys.

`Locale.ROOT` SHOULD be used for machine text, and localized collation for
human text.

Code SHOULD widen types before overflow.

`BigDecimal`, built from strings or with `valueOf`, is RECOMMENDED for exact
decimals.

Code SHOULD specify scale and rounding, or a context, unless division
terminates exactly.

JSpecify `@NullMarked` and build checks are RECOMMENDED.

Nullable fields, parameters.

Returns SHOULD be annotated, even private ones.

Without annotations, code SHOULD document null returns.

Code SHOULD check before unboxing.

Methods MUST NOT return a null `Optional`.

Empty collections are RECOMMENDED over null.

`Optional` SHOULD be reserved for returns.

## Implementation comments

Comments SHOULD explain rationale, in aligned `/* ... */` sentences.

Comments SHOULD use single interior spaces, or separate multiline delimiters.

`//` plus one space SHOULD be reserved for temporary code, trailing
explanations, and fall-through.

Comments MUST NOT be boxed.

## Javadoc

Javadoc SHOULD document visible contracts and complex helpers.

Obvious or inherited descriptions MAY be omitted.

Javadoc SHOULD have one blank line before it, except at the start of a file.

Javadoc SHOULD be placed immediately before declarations and annotations.

Javadoc SHOULD distinguish overloads, specify concurrency guarantees, and
separate usage from contracts.

From JDK 23, Markdown `///` comments with one space are RECOMMENDED.

Earlier targets MUST use classic HTML Javadoc, with aligned stars, paragraph
tags, and `{@code}`.

Markdown Javadoc SHOULD use backticks.

Javadoc SHOULD start with a concise summary.

Javadoc MUST NOT use curly quotes.

Nonempty block tags SHOULD be placed separately, after the prose, in the order:
author, version, parameter, return, throws, see, since, serialization, and
deprecated.

Parameters SHOULD follow declaration order and project coverage rules.

Javadoc SHOULD cover checked and actionable unchecked failures.

`@deprecated` MUST be paired with `@Deprecated`.

`@deprecated` SHOULD explain replacements.

Package images SHOULD be stored under `doc-files/<class>-<n>.<ext>`.

## Java API specifications

For simple persistence, JPA is RECOMMENDED.

JPA entities MUST have no-argument constructors, and overridable classes and
methods.

Enums SHOULD be stored as stable strings or codes.

Lazy associations, fetched per query.

Optimistic versioning are RECOMMENDED.

Code MUST NOT edit version fields, hash generated IDs, or merge entities that
were built from requests.

Equality SHOULD be proxy-safe, using `instanceof` and getters.

Production MUST use versioned migrations, without automatic schema changes.

Native serialization SHOULD NOT be used.

Legacy reads MUST use trusted data and a restrictive `ObjectInputFilter`.

Code MUST NOT allow untrusted selection of classes, format strings, or
regexes.

Code SHOULD prevent pathological regex matching.

Code SHOULD bind query values.

`SecureRandom` SHOULD be used for unpredictable secrets, and
`MessageDigest.isEqual` on secret bytes.

Code SHOULD check paths, including archive entries, with `Path.startsWith`
after resolution, preventing link and replacement attacks.

Java APIs, or `ProcessBuilder` with separate validated arguments, are
RECOMMENDED for running programs.

Untrusted input MUST NOT choose programs or enter shell commands.

Code SHOULD block external XML access, and stop on unsupported required
protections.

HTTP clients SHOULD set connect and request timeouts.

Through JDK 25, clients SHOULD separately bound problematic body delays.

From JDK 26, clients SHOULD budget body time.

Code SHOULD specify encoding through JDK 17, and always for non-UTF-8.

Code SHOULD specify local timezones.

Alternatives to reflection are RECOMMENDED.

New code MUST NOT use deprecated APIs.

Production diagnostics MUST NOT go to the console.

Code SHOULD defer log formatting.
