# TS-5: Application Architecture

<!-- 📝 DRAFT -->

<!--
Compact version of TS-5 for AI agents.

Apply when structuring a deployable application, selecting dependencies or
defining and retiring services. You SHOULD consult the full standard for
details, examples, and exceptions. The full standard takes precedence over this
summary.

You MUST NOT invent service boundaries, consumers or retention obligations. You
SHOULD flag missing deployment or ownership constraints for clarification.

Source: https://kieranpotts.com/standards/005
-->

An application is a unit that deploys as one. It may be an executable, a
library, or a service.

Clients and servers can be separate applications.

Specialist GUI architecture falls outside the scope of this standard.

## Horizontal layers

Applications SHOULD use layers with dependencies pointing down.

The recommended order of layers, from top to bottom, is I/O, Kernel, Model,
System, and optionally Vendors.

The I/O layer handles external interactions.

All communication between the I/O layer and the deeper layers MUST pass through
the Kernel.

The Kernel SHOULD be thin, coordinating work and tracking task progress while
leaving domain state to the Model.

Teams SHOULD design the Model's data structures first, preferring
representations that simplify logic.

Database, filesystem.

Network abstractions SHOULD live in the System layer.

Third-party details SHOULD be isolated in the Vendors layer.

## Vertical slices

A modular monolith is a single deployable application whose layered code is
divided by capability into modules.

Modules SHOULD NOT call each other directly.

Modules SHOULD communicate indirectly through a system channel, ideally with
asynchronous messages or events. This keeps later extraction into separate
services feasible.

## Feature flags

Non-trivial applications MUST incorporate feature flags as a foundation.

Teams SHOULD strongly prefer deploying code independently of releasing
functionality.

Features SHOULD be built bottom up, with exposure gated at the UI.

A team SHOULD start with a configurable mapping from feature names to release
states, preferably held in environment variables.

More sophisticated targeting can later enable canary releases and experiments.

## Dependencies

Teams SHOULD minimize third-party libraries and services.

Each dependency, including framework components, MUST be justified.

Development tools SHOULD be reviewed in the same way.

Dependencies SHOULD be kept updated.

Teams SHOULD prefer application-defined facades in the Vendors layer.

Applications MUST degrade gracefully when external dependencies are unavailable
or unacceptably slow.

To degrade gracefully, applications SHOULD anticipate failures, set timeouts,
and adapt functionality to preserve the features that remain usable.

Teams SHOULD prefer proven technology.

Teams SHOULD consider changing technology for unsustainable cost, hard scaling
limits, or unmet requirements.

A build-versus-buy decision SHOULD compare performance, scale, total cost,
reliability, maturity, support, and interoperability.

Where options are otherwise equal, teams SHOULD favor portable open standards.

Teams SHOULD pilot a technology before broad adoption.

Large organizations SHOULD coordinate evaluations.

## Application frameworks

Framework conventions can reduce ownership costs through standardization.

Teams SHOULD choose a framework that closely matches the design they would
reach independently, and then follow its conventions.

Teams SHOULD limit coupling to the framework, through application-owned
interfaces for requests and framework services wherever practical.

## Services

Teams SHOULD start with a modular monolith until service boundaries stabilize.

Independently deployable services SHOULD align with business capabilities,
bounded contexts, and team communication.

Microservice interfaces MUST be defined up front.

Microservice interfaces MUST remain stable and backward compatible.

Each interface SHOULD be treated as a separate context, with one shared,
documented wire representation.

Services MUST translate concepts across contexts.

A service SHOULD NOT import another service's internal model or share domain
classes with it.

Reactive services change state only through messages.

The infrastructure behind reactive services MUST preserve message order,
account for lost messages, and be highly available.

Teams SHOULD consider command-query responsibility segregation to scale reads
and writes independently.

Accepting an antipattern MUST be deliberate and evidence-based.

When accepting an antipattern, the team SHOULD name the deviation, explain the
rejected alternatives, bound the risk, record the decision, and revisit it as
constraints change.

## Decommissioning

Replaced or obsolete services MUST be deliberately retired.

The plan SHOULD be announced early to all consumers.

Teams SHOULD identify the replacement, or confirm removal with stakeholders.

Teams SHOULD plan archival, migration, or deletion against retention
obligations.

Every consumer MUST be migrated, including batch jobs and third parties.

Before shutdown, teams SHOULD verify that any replacement is live, that data
has been handled, and that traffic has gone.

## Programming languages

Teams SHOULD choose a language to suit the problem's mix of object-oriented and
functional styles.

Teams SHOULD weigh type safety against overhead.

Large, long-lived, multi-team applications that use dynamic languages SHOULD
adopt gradual typing.

Teams SHOULD match the concurrency model to the workload.

Teams SHOULD check domain libraries, runtime behavior in the target
environment, interoperability with existing systems, and hiring and training
costs.

## Cloud-ready design

Teams SHOULD design for cloud deployment from the outset.

Teams SHOULD favor stateless processes, one per container.

Differences between environments SHOULD be minimized, and unavoidable ones
expressed in configuration.

Single points of failure SHOULD be removed.

Designs SHOULD account for portability and cost.

Services SHOULD share capabilities through services.

Services SHOULD NOT duplicate another service's data.

Teams SHOULD design API-first, even for internal use.

Every API MUST have a documented, machine-readable contract and a consistent
style.

APIs SHOULD be versioned, serve all consumers, and support monitoring.

Front ends SHOULD use only APIs to reach back ends.
