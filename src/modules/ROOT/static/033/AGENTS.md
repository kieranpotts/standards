# TS-33: Java

<!--
Compact version of TS-33 for AI agents.

Apply when writing, reviewing, testing, or documenting Java code and its use of
platform APIs. Consult the full standard for details, examples, and exceptions.
The full standard takes precedence over this summary.

Do not invent supported JDK versions, framework constraints, or API contracts.
Flag missing or ambiguous compatibility and lifecycle requirements for
clarification.

Source: https://kieranpotts.com/standards/033
-->

TS-33 adapts Google's Java style guide alongside TS-7, TS-13 and TS-57. Prefer
established consistent local style. Alternative designs MAY suit the problem or
framework. Pitfall markers do not change requirement levels.

## Terminology

Class-like constructs include classes, interfaces, records, enums and annotation
types. Members include fields, methods, constructors and nested classes.
Block-like constructs include bodies and initializers. Comments explain
implementation. Javadoc specifies APIs.

## Source files

A `.java` filename MUST match its main type exactly. Prefer one type per file
and stay within roughly 2,000 lines. Require UTF-8, LF and spaces. Escape other
whitespace with standard then Unicode escapes. Prefer printable Unicode and
explain unfamiliar escapes.

Order required notices, package, imports, main type and any tightly coupled
unshared helpers. Public type first. Separate sections and top-level constructs
with one blank line. Require packages except in `module-info.java`, whose
directives follow `requires` (`transitive static`), `exports`, `opens`, `uses`,
`provides`. Keep types out of `package-info.java`. TS-33 also permits JDK 25
compact files without packages for teaching and small programs despite its
general package requirement.

## Naming conventions

Use English, preferably American. Restrict identifiers to ASCII letters, digits
and limited underscores. Use lowercase alphanumeric package segments and favor
reversed domains for distributed code. Use UpperCamelCase for types and
lowerCamelCase for methods, fields, variables and parameters. Prefer singular
nouns for entities, verbs for methods and `T` or `RequestT` for type variables.

Reserve `UPPER_SNAKE_CASE` for deeply immutable, side-effect-free static final
constants. Tests MUST match build discovery, usually `*Test`. JUnit methods MAY
separate phrases with underscores.

## Code style

Use consistent spaces, preferably two per level (four permitted), plus four for
continuations. One statement per line. Target 80 columns and wrap beyond 120
where practical. Never wrap packages or imports. Break before chained dots and
ternary operators. Keep commas attached.

Use K&R braces with readability exceptions. Always brace control bodies.
Separate members with one blank line except grouped fields. Align comments,
avoid trailing whitespace and retain clarifying parentheses.

## Programming constructs

Prefer explicit static then ordinary imports in separate ASCII-sorted groups.
Declare one variable per line except loop headers. Initialize near use. Avoid
shadowing and nested assignments. Use `var` only for obvious short-lived types.
Diamond or generic calls with `var` require arguments supplying the type.

Group overloads, minimize visibility and prefer explicit API constructors, final
classes and immutable fields. Never invoke overridable methods during
initialization, override `finalize` or mutate hash keys. Override `hashCode`
with `equals`, using only equality fields.

Prefer validated records with defensive copies and sealed closed hierarchies.
Never seal extension APIs. Enums require final immutable state and no setters.
Never persist or depend on ordinals.

Place declaration annotations before modifiers and type annotations immediately
before types. Use separate class annotation lines. Require legal `@Override`
except deprecated parents. Fix warnings or narrowly suppress with justification.
Class-qualify static access.

Close resources deterministically, preferably with separate try-with-resources
declarations, mandatory for resource streams. Immediately protect other releases
with `finally`. Never return or transfer control out of it.

Prefer bounded executors for CPU work and virtual threads per blocking task with
separate resource limits. Arrange shutdown, inspect submitted futures and never
wait within the same fixed pool. Repeating tasks needing continuity MUST log and
catch failures. Blocking future stages require async methods with explicit
executors. Handle detached chain errors.

Make compound updates atomic. Never modify a map within its atomic callbacks.
Guard all accesses with the same lock when locking. Never lock on strings, boxed
primitives or value-based objects. Loop around `wait` and remove thread-local
values in `finally`.

Prefer narrow handling, unchecked failures at boundaries and explicit public
preconditions. Never rely on assertions for production checks. Explain empty
catches, preserve interruption and document and record unavoidable outer broad
catches.

Switch expressions require arrows. Ensure exhaustiveness and include default
unless covering all enum or sealed cases with missing-case checks. Mark
fall-through. New lambda interfaces require `@FunctionalInterface`. Prefer
simple sequential pipelines. Parallel streams MUST avoid blocking and shared
mutable state and use associative reduction.

## Types

Use uppercase `L`, prefer multiline text blocks and place array brackets on
types. Never use raw generic types. Prefer general interfaces, producer
`extends` and consumer `super`. Only mark safe varargs if the array is neither
written nor exposed. Protect internal collections and avoid structural edits
during enhanced iteration unless supported.

Compare values by equality methods, permitting enum identity. Never subtract
integers in comparators. Break sorted-key ties. Use `Locale.ROOT` for machine
text and localized collation for humans. Widen before overflow. Prefer
`BigDecimal` from strings or `valueOf` for exact decimals, specifying scale and
rounding or context unless division terminates exactly.

Prefer JSpecify `@NullMarked` and build checks. Annotate nullable fields,
parameters and returns even privately. Without annotations document null
returns. Check before unboxing. Never return null Optional. Prefer empty
collections and reserve Optional for returns.

## Implementation comments

Explain rationale in aligned `/* ... */` sentences. Use single interior spaces
or separate multiline delimiters. Reserve `//` plus one space for temporary
code, trailing explanations and fall-through. Never box comments.

## Javadoc

Document visible contracts and complex helpers. Obvious or inherited
descriptions MAY be omitted. Leave one blank line before Javadoc except at file
start. Place immediately before declarations and annotations. Distinguish
overloads, specify concurrency guarantees and separate usage from contracts.

Prefer Markdown `///` with one space from JDK 23. Earlier targets require
classic HTML with aligned stars, paragraph tags and `{@code}`. Use backticks in
Markdown. Start with a concise summary. Never use curly quotes.

Place nonempty block tags separately after prose in author, version, parameter,
return, throws, see, since, serialization and deprecated order. Follow
declaration order for parameters and project coverage rules. Cover checked and
actionable unchecked failures. Pair `@deprecated` with `@Deprecated` and explain
replacements. Store package images under `doc-files/<class>-<n>.<ext>`.

## Java API specifications

For simple persistence prefer JPA. Entities require no-argument constructors,
overridable classes and methods and stable enum strings or codes. Prefer lazy
associations fetched per query and optimistic versioning. Never edit versions,
hash generated IDs or merge request-built entities. Use proxy-safe equality via
`instanceof` and getters. Production requires versioned migrations without
automatic changes.

Avoid native serialization. Legacy reads require trusted data and restrictive
`ObjectInputFilter`. Never allow untrusted class selection, format strings or
regexes. Prevent pathological matching. Bind query values. Use `SecureRandom`
for unpredictable secrets and `MessageDigest.isEqual` on secret bytes.

Check paths including archive entries with `Path.startsWith` after resolution,
preventing link and replacement attacks. Prefer Java APIs or `ProcessBuilder`
with separate validated arguments. Never let untrusted input choose programs or
enter shell commands. Block external XML access and stop on unsupported required
protections.

Set HTTP connect and request timeouts, separately bounding problematic body
delays through JDK 25 and budgeting body time from 26. Specify encoding through
JDK 17 and always for non-UTF-8. Specify local timezones. Prefer alternatives to
reflection. New code MUST NOT use deprecated APIs. Never send production
diagnostics to the console. Defer log formatting.
