# TS-5: Application Architecture

<!--
Compact version of TS-5 for AI agents.

Apply when structuring a deployable application, selecting dependencies or
defining and retiring services. Consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

Do not invent service boundaries, consumers or retention obligations. Flag
missing deployment or ownership constraints for clarification.

Source: https://kieranpotts.com/standards/005
-->

An application deploys as one unit and may be an executable, library or service.
Clients and servers can be separate applications. Specialist GUI architecture
falls outside this scope.

## Horizontal layers

Applications SHOULD use layers with dependencies pointing down. The recommended
order from top to bottom is I/O, Kernel, Model, System and optionally Vendors.
I/O handles external interactions. All communication between I/O and deeper
layers MUST pass through the kernel. Keep it thin, coordinating work and
tracking task progress while leaving domain state to the model.

Design model data structures first. Prefer representations that simplify logic.
Put database, filesystem and network abstractions in System. Isolate third-party
details in Vendors.

## Vertical slices

A modular monolith can divide layered code by capability. Modules SHOULD NOT
call each other directly. Communicate indirectly through a system channel,
ideally with asynchronous messages or events. This keeps extraction feasible.

## Feature flags

Non-trivial applications MUST incorporate feature flags as a foundation.
Strongly prefer deploying code independently of releasing functionality. Build
bottom up and gate exposure at the UI. Start with a configurable mapping from
feature names to release states, preferably environment variables. More
sophisticated targeting enables canaries and experiments.

## Dependencies

Minimize third-party libraries and services. Each dependency, including
framework components, MUST be justified. Review development tools too. Keep
dependencies updated and prefer application-defined facades in Vendors.

Applications MUST degrade gracefully when external dependencies are unavailable
or unacceptably slow. Anticipate failures, set timeouts and adapt functionality
to preserve usable features.

Prefer proven technology. Consider changes for unsustainable cost, hard scaling
limits or unmet requirements. Compare building and buying on performance, scale,
total cost, reliability, maturity, support and interoperability. Favor portable
open standards where otherwise equal. Pilot before broad adoption. Large
organizations SHOULD coordinate evaluations.

## Application frameworks

Framework conventions can reduce ownership costs through standardization. Choose
a framework that closely matches the design you would reach independently, then
follow its conventions. Limit coupling through application-owned interfaces for
requests and framework services wherever practical.

## Services

Start with a modular monolith until boundaries stabilize. Align independently
deployable services with business capabilities, bounded contexts and team
communication. Microservice interfaces MUST be defined up front and remain
stable and backward compatible.

Treat each interface as a separate context with one shared, documented wire
representation. Services MUST translate concepts across contexts. Avoid
importing another service's internal model or sharing domain classes.

Reactive services change state only through messages. Infrastructure MUST
preserve order, account for lost messages and be highly available. Consider
command-query responsibility segregation to scale reads and writes
independently.

Accepting an antipattern MUST be deliberate and evidence-based. Name the
deviation, explain rejected alternatives, bound the risk, record the decision
and revisit it as constraints change.

## Decommissioning

Replaced or obsolete services MUST be deliberately retired. Announce the plan
early to all consumers. Identify the replacement or confirm removal with
stakeholders. Plan archival, migration or deletion against retention
obligations. Migrate every consumer, including batch jobs and third parties.
Verify any replacement is live, data handled and traffic gone before shutdown.

## Programming languages

Choose for the problem's mix of object-oriented and functional styles. Consider
type safety against overhead. Large, long-lived multi-team applications using
dynamic languages SHOULD adopt gradual typing. Match concurrency to workload.
Check domain libraries, runtime behavior in the target environment,
interoperability with existing systems and hiring and training costs.

## Cloud-ready design

Design for cloud deployment from the outset. Favor stateless processes, one per
container. Minimize environment differences and express unavoidable ones in
configuration. Remove single points of failure and account for portability and
cost.

Share capabilities through services and avoid duplicating another service's
data. Design API-first even for internal use. Every API MUST have a documented
machine-readable contract and consistent style. APIs SHOULD be versioned, serve
all consumers and support monitoring. Front ends SHOULD use only APIs to reach
back ends.
