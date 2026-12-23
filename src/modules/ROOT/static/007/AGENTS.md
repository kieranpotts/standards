# TS-7: Code Design

<!--
Compact version of TS-7 for AI agents.

Apply when designing, refactoring or reviewing code, dependencies and
concurrency. Consult the full standard for details, examples, and exceptions.
The full standard takes precedence over this summary.

Do not invent caller guarantees, performance bottlenecks or thread-safety
assumptions. Flag unclear contracts for clarification.

Source: https://kieranpotts.com/standards/007
-->

Use code design to make software understandable and cheap to change. Give
higher-level design decisions proportionate attention.

## Beware the bike-shed effect

Agree conventions, codify them in style guides and linters and move on. Leave
touched code a little better through small, related changes. Prepare the code
first, keeping behavior-preserving refactoring separately reviewable and
reversible from behavior changes. Avoid sunk-cost reasoning.

Teams MUST own technical decisions and planning and maintain quality for
sustained speed. Include enabling refactoring, testing, design and prototypes in
feature work. Frame larger technical investments in business value or risk.

## Abstraction

Favor deep modules that hide substantial complexity behind small, precise
interfaces. Avoid leaks and premature abstraction. Extract common knowledge once
the interface looks stable. Evolve compatibly or introduce a new version
alongside the old for gradual migration. Maintain a consistent abstraction level
within each architectural layer.

## Decomposition

Keep related logic together. Extract where doing so removes complexity, judging
function length by comprehensibility and cohesion. Allow standalone modules for
otherwise homeless behavior. Duplicate superficially similar code until shared
knowledge is clear. A third occurrence is a useful consolidation signal. Measure
before optimizing. Use a small, consistent vocabulary of patterns.

## The rule of representation

Look for opportunities to move complexity from algorithms into data structures.
A better representation can eliminate branches and make the remaining logic
obvious.

## Expressiveness

Write a clear narrative. Name abstractions by caller intent, using familiar
domain vocabulary consistently. Names SHOULD stand alone. Avoid type and scope
prefixes. Include units where types cannot. Choose straightforward idioms,
positive conditions and direct returns. Prefer explicit behavior over hidden
framework conventions and select paradigms for clarity.

## Dependency management

Weigh maintenance, security, build overhead and control against reuse. Inspect
dependency source. Avoid both reflexive adoption and unnecessary reinvention.
Inject dependencies through abstractions owned by high-level policy. Supply
configuration such as thresholds, timeouts and feature flags from high in the
call stack.

Apply minor and patch upgrades promptly when touching components, avoiding
customer-visible changes and delivery delays. Raise majors immediately for team
discussion. Upgrade before support expires. Exceptions MUST be raised if that
proves impossible. Use separate tickets and branches for independently
reversible updates and automate detection and application.

## Comments

Preserve non-obvious intent, constraints, trade-offs and reasons for awkward
designs. Use comments to think through designs. Keep them adjacent, unique and
current. Remove redundancy. Review stale comments as defects in the change that
invalidates them.

Keep operational instructions out of line. Use native API documentation for
contracts, caller obligations and guarantees. Mark incomplete work and debt
consistently using language comment syntax. The recommended TODO format requires
a brief description such as `TODO: Handle empty exports` with an optional issue
URL on the next line.

## Error handling

Design away special cases. Handle expected failures explicitly. Normalize
reasonable variations at external boundaries, validate internal assumptions
strictly and produce predictable responses. User-facing layers SHOULD catch and
translate failures without throwing exceptions or revealing internals. Preserve
usable functionality. Minimize exception types and centralize handlers where
recovery is identical.

## Code structure

Place public entry points first and private helpers below. Group related
functions and fields. Aim at 80–120 characters per line, indent continuations
consistently and avoid aligning columns by hand. Automate consistent formatting.
Treat size guidelines as heuristics.

## Object-oriented design

Keep one reason to change per class or method. Support extension, depend on
abstractions and give each client only the interface it uses. Subtypes and
wrappers MUST accept all valid base inputs and meet all base guarantees. Prefer
composition, shallow hierarchies where justified and polymorphism for varying
behavior.

Limit method interactions to self, fields, arguments and directly created
objects. Keep decisions with the object owning the state. Distinguish
behavior-rich objects from plain data structures. Prefer immutable value
objects, dedicated collection classes and named boundary checks. Default to
instance methods and reserve static utilities for context-free operations.

## Concurrency

Separate concurrency from single-threaded business logic. Prefer immutable or
isolated data. Shared mutable state MUST be synchronized. Keep fields private
and lock only the minimal atomic section. Classes exposed to concurrent writers
or simultaneous reads and writes MUST be thread-safe. For unknown library use,
offer both variants, using synchronized wrappers where helpful.

Test business logic deterministically. Repeat concurrent tests under stress with
thread sanitizers or analysis tools where available.

## Mental models

For tools used daily, understand one layer below the usual interface. Study
source, primitives, composition rules, invariants and limitations. Predict
behavior from this model and investigate discrepancies as potential defects or
gaps in understanding.
