# TS-3: Design Docs

<!-- 📝 DRAFT -->

<!--
Compact version of TS-3 for AI agents.

Apply when documenting architecture, reviewing technical decisions or auditing
an implementation. You SHOULD consult the full standard for details, examples,
and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent production topology, review outcomes or rejected
alternatives. You SHOULD flag missing or ambiguous evidence for clarification.

Source: https://kieranpotts.com/standards/003
Reference implementation: https://github.com/kieranpotts/design
Reference implementation: https://github.com/kieranpotts/rfc
Reference implementation: https://github.com/kieranpotts/audits
-->

Design artifacts capture architecture, technical reasoning, and structural
health at a level above the code.

Externally observable requirements belong in the software requirements
specification (SRS), not in the design docs.

## Overview

Teams SHOULD maintain at least three types of design artifact.

The first type is living design docs, which describe the system as it is.

The second type is a chronological archive of decisions, in the form of
requests for comments (RFCs) or architecture decision records (ADRs).

The third type is independent architecture audits.

Standalone components SHOULD keep these artifacts close to the code.

Large systems that span multiple repositories SHOULD keep design artifacts in
separate repositories.

## Design docs

The trunk branch MUST describe the current production system.

Changes to the design docs SHOULD merge only once the corresponding code and
configuration are live.

Design docs SHOULD describe the system without recording decisions.

Significant decisions MUST be linked to their RFCs or ADRs.

Design docs SHOULD be organized into views.

The conceptual view describes the landscape. The logical view describes
responsibilities and relationships. The development view describes code
organization. The process view describes runtime interactions. The physical
view describes deployments. The technical view describes the versioned stack.

Key flows SHOULD be traced in scenarios.

Shared concepts SHOULD be described once.

Design docs SHOULD include a concise technical glossary.

Domain definitions belong in the SRS. The design docs MAY summarize them, with
links back to the SRS.

## Requests for comments (RFCs)

Each RFC MUST cover one atomic decision.

An RFC MAY reference or generate narrower ADRs.

An RFC SHOULD be used when there is uncertainty, contention, a need for senior
input, an overlooked cross-cutting concern, a need for institutional memory, or
effects on multiple technical stakeholders.

An RFC SHOULD NOT be written for obvious, uncontested designs.

An RFC SHOULD start with the business problem and a small group of relevant
engineers.

The group SHOULD explore options together.

Prototypes SHOULD be time-boxed.

Prototypes SHOULD use realistic workloads.

Negative results SHOULD be recorded as well as positive ones.

An RFC SHOULD be written conversationally.

An RFC for a bounded improvement SHOULD run to 1–3 pages.

One for a larger design SHOULD run to 10–20 pages.

A much longer proposal SHOULD be split.

The recommended order of an RFC's content is below. An RFC MAY deliberately
omit or add sections.

1.  Establish objective context and scope.
2.  List goals and explicit non-goals.
3.  Explain the design from overview to detail.
4.  Weigh serious alternatives. Every rejection MUST have reasons.
5.  Address cross-cutting obligations, linking companion RFCs if appropriate.

Each RFC SHOULD be classified as covering one of: architecture, process,
technology, or tooling.

An RFC moves from "draft" through "proposed" to either "accepted" or
"rejected".

An accepted RFC then moves to "implemented". An accepted RFC is authorized for
implementation.

An RFC MAY later become "superseded" by a newer RFC.

Rejected proposals SHOULD be preserved permanently.

Every RFC SHOULD have a separate discussion thread for all review feedback.

Pull request comments SHOULD be reserved for document edits.

Authors SHOULD seek out affected stakeholders and specialists directly,
without blocking on wider review.

A rejection SHOULD be explained with evidence of immaturity, poor wider fit,
overriding constraints, or failed evaluation.

Design changes from accepted RFCs MUST be reflected in the design docs before
shipment.

An RFC MUST NOT be deleted.

Implemented and rejected RFCs SHOULD be treated as immutable.

A decision SHOULD be revisited through a new RFC, with links maintained to the
amendments.

## Architecture audits

An audit SHOULD assess the as-built system independently of the intended
architecture.

An audit SHOULD NOT report documentation drift.

An audit SHOULD prioritize findings, cite files and lines, and describe
observed costs.

A finding MAY suggest a fix.

A finding SHOULD NOT develop a replacement design.

An audit SHOULD include security and privacy review.

Alternatively, that review SHOULD be handled separately through threat modeling
in a risk register.

## Format and tooling

Documents SHOULD move into version control once collaborative drafts
stabilize.

Version control SHOULD record links to canonical shared documents.

Lightweight markup SHOULD be preferred: Markdown for shorter documents and
AsciiDoc for structured ones.

Diagrams SHOULD be authored as text where practical, with exports treated as
secondary.

Each document SHOULD have a descriptive name and creation date.

Each document SHOULD follow the local numbering sequence.

## Best practices

Artifacts SHOULD be kept discoverable.

Requirements, decisions.

Prototypes SHOULD be linked.

Teams SHOULD engage specialists early.

Teams SHOULD capture durable trade-offs.

Teams SHOULD reconcile drift from production before the next merge.

Teams SHOULD NOT duplicate code in design artifacts.

Teams SHOULD revisit old RFCs after a year or two to learn from outcomes.
