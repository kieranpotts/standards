# TS-7: Code Design

<!-- 📝 DRAFT -->

<!--
Compact version of TS-7 for AI agents.

Apply when designing, refactoring or reviewing code, dependencies and
concurrency. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent caller guarantees, performance bottlenecks or thread-safety
assumptions. You SHOULD flag unclear contracts for clarification.

Source: https://kieranpotts.com/standards/007
-->

Code design makes software understandable and cheap to change.

Higher-level design decisions SHOULD receive proportionate attention.

## Beware the bike-shed effect

The bike-shed effect is the tendency to spend disproportionate time on trivial
design details.

Teams SHOULD agree conventions, codify them in style guides and linters, and
move on.

Developers SHOULD leave touched code a little better, through small, related
changes.

Developers SHOULD prepare the code first, keeping behavior-preserving
refactoring separately reviewable and reversible from behavior changes.

Teams SHOULD NOT let sunk-cost reasoning drive decisions.

Teams MUST own technical decisions and planning.

Teams MUST maintain quality for sustained speed.

Feature work SHOULD include enabling refactoring, testing, design, and
prototypes.

Larger technical investments SHOULD be framed in terms of business value or
risk.

## Abstraction

Designers SHOULD favor deep modules, which hide substantial complexity behind
small, precise interfaces.

Interfaces SHOULD NOT leak implementation details.

Abstractions SHOULD NOT be introduced prematurely.

Common knowledge SHOULD be extracted once the interface looks stable.

Interfaces SHOULD evolve compatibly.

Where that is impossible, a new version SHOULD be introduced alongside the old
for gradual migration.

Each architectural layer SHOULD maintain a consistent abstraction level.

## Decomposition

Related logic SHOULD be kept together.

Code SHOULD be extracted where doing so removes complexity.

Function length SHOULD be judged by comprehensibility and cohesion.

Standalone modules MAY hold behavior that otherwise has no home.

Superficially similar code SHOULD be duplicated until the shared knowledge is
clear. A third occurrence is a useful signal to consolidate.

Developers SHOULD measure before optimizing.

Developers SHOULD use a small, consistent vocabulary of patterns.

## The rule of representation

Developers SHOULD look for opportunities to move complexity from algorithms
into data structures.

A better representation can eliminate branches and make the remaining logic
obvious.

## Expressiveness

Code SHOULD read as a clear narrative.

Abstractions SHOULD be named by caller intent, using familiar domain
vocabulary consistently.

Names SHOULD stand alone.

Names SHOULD NOT carry type or scope prefixes.

Names SHOULD include units where the type does not convey them.

Code SHOULD use straightforward idioms, positive conditions, and direct
returns.

Explicit behavior SHOULD be preferred over hidden framework conventions.

Paradigms SHOULD be selected for clarity.

## Dependency management

Teams SHOULD weigh maintenance, security, build overhead, and control against
the benefits of reuse.

Teams SHOULD inspect a dependency's source.

Teams SHOULD NOT adopt dependencies reflexively, nor reinvent them
unnecessarily.

Dependencies SHOULD be injected through abstractions owned by high-level
policy.

Configuration, such as thresholds, timeouts.

Feature flags, SHOULD be supplied from high in the call stack.

Minor and patch upgrades SHOULD be applied promptly when touching components,
without causing customer-visible changes or delivery delays.

Major upgrades SHOULD be raised immediately for team discussion.

Teams SHOULD upgrade before support expires.

If upgrading before support expires proves impossible, an exception MUST be
raised.

Independently reversible updates SHOULD use separate tickets and branches.

Teams SHOULD automate detection and application of updates.

## Comments

Comments SHOULD preserve non-obvious intent, constraints, trade-offs, and the
reasons for awkward designs.

Developers MAY use comments to think through designs.

Comments SHOULD be adjacent to the code they describe, unique, and current.

Redundant comments SHOULD be removed.

A stale comment SHOULD be reviewed as a defect in the change that invalidates
it.

Operational instructions SHOULD NOT be kept inline in code.

Contracts, caller obligations.

Guarantees SHOULD use the language's native API documentation.

Incomplete work and technical debt SHOULD be marked consistently, using the
language's comment syntax.

The recommended TODO format is a brief description, such as `TODO: Handle empty
exports`, with an optional issue URL on the next line.

## Error handling

Designs SHOULD eliminate special cases.

Expected failures SHOULD be handled explicitly.

Reasonable variations SHOULD be normalized at external boundaries.

Internal assumptions SHOULD be validated strictly.

Responses SHOULD be predictable.

User-facing layers SHOULD catch and translate failures.

User-facing layers SHOULD NOT throw exceptions or reveal internals to users.

Usable functionality SHOULD be preserved after a failure.

Exception types SHOULD be minimized, and handlers centralized where recovery is
identical.

## Code structure

Public entry points SHOULD come first in a file, with private helpers below.

Related functions and fields SHOULD be grouped.

Lines SHOULD be 80–120 characters long.

Continuation lines SHOULD be indented consistently.

Developers SHOULD NOT align columns by hand.

Formatting SHOULD be automated.

Size guidelines are heuristics.

## Object-oriented design

Each class or method SHOULD have one reason to change.

Designs SHOULD support extension, depend on abstractions, and give each client
only the interface that it uses.

Subtypes and wrappers MUST accept all valid base inputs and meet all base
guarantees.

Composition SHOULD be preferred over inheritance.

Hierarchies SHOULD be shallow, and used where justified.

Polymorphism SHOULD handle varying behavior.

A method's interactions SHOULD be limited to itself, its fields, its
arguments, and objects that it creates directly.

Decisions SHOULD stay with the object that owns the state.

Behavior-rich objects SHOULD be distinguished from plain data structures.

Teams SHOULD prefer immutable value objects, dedicated collection classes, and
named boundary checks.

Instance methods SHOULD be the default.

Static utilities SHOULD be reserved for context-free operations.

## Concurrency

Concurrency code SHOULD be separated from single-threaded business logic.

Teams SHOULD prefer immutable or isolated data.

Shared mutable state MUST be synchronized.

Fields SHOULD be private.

Locks SHOULD cover only the minimal atomic section.

Classes exposed to concurrent writers, or to simultaneous reads and writes,
MUST be thread-safe.

For library use that is unknown, a library SHOULD offer both thread-safe and
unsynchronized variants, using synchronized wrappers where helpful.

Business logic SHOULD be tested deterministically.

Concurrent tests SHOULD be repeated under stress, with thread sanitizers or
analysis tools where available.

## Mental models

For tools used daily, developers SHOULD understand one layer below the usual
interface.

That means studying the source, primitives, composition rules, invariants, and
limitations.

Developers SHOULD predict behavior from this model.

Developers SHOULD investigate discrepancies as potential defects or gaps in
understanding.
