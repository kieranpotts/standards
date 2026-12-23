# TS-3: Design Docs

<!--
Compact version of TS-3 for AI agents.

Apply when documenting architecture, reviewing technical decisions or auditing
an implementation. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent production topology, review outcomes or rejected alternatives.
Flag missing or ambiguous evidence for clarification.

Source: https://kieranpotts.com/standards/003
Reference implementation: https://github.com/kieranpotts/design
Reference implementation: https://github.com/kieranpotts/rfc
Reference implementation: https://github.com/kieranpotts/audits
-->

Design artifacts capture architecture, technical reasoning, and structural
health above the level of code.

Keep externally observable requirements separately, in the software requirements
specification (SRS), not in the design docs.

## Overview

Maintain at least three types of design artifact:

* living design docs;
* a chronological archive of decisions (RFCs and/or ADRs)l and
* independent architecture audits.

Standalone components SHOULD keep these artifacts close to the code. Large
systems spanning multiple repositories SHOULD keep design artifacts in separate
repositories.

## Design docs

Trunk MUST describe current production. Merge changes only once corresponding
code and configuration are live.

Keep descriptions decision-free.

Significant decisions MUST be linked to their RFCs/ADRs.

Organize design docs into views: the landscape (conceptual), responsibilities
and relationships (logical), code organization (development), runtime
interactions (process), deployments (physical), and versioned stack (technical).

Trace key flows in scenarios and describe shared concepts once.

Include a concise technical glossary. (Domain definitions belong in the SRS
and MAY be summarized with links back, instead.)

## Requests for comments (RFCs)

Each RFC MUST cover one atomic decision.

An RFC MAY reference or generate narrower architecture decision records (ADRs).

Use an RFC for uncertainty, contention, senior input, overlooked cross-cutting
concerns, institutional memory, or effects on multiple technical stakeholders.

Skip obvious uncontested designs.

Start with the business problem and a small group of relevant engineers. Explore
options together. Time-box any prototypes, use realistic workloads,s and record
negative as well as positive results.

Write conversationally. Aim for 1–3 pages for bounded improvements, or 10–20 for
larger designs. Split much longer proposals.

Recommended order, with deliberate omissions or additions allowed, is:

1. Establish objective context and scope.
2. List goals and explicit non-goals.
3. Explain the design from overview to detail.
4. Weigh serious alternatives. Rejections MUST have reasons.
5. Address cross-cutting obligations. (Link companion RFCs if appropriate.)

Classify each RFC as covering one of: architecture, process, technology, or
tooling.

Move an RFC from "draft" state via "proposed" to "accepted" or "rejected", then
from "accepted" to "implemented". An accepted RFC is authorized for
implementation. An RFC may also be "superseded" by a later one.

Preserve rejected proposals permanently.

Every RFC SHOULD have a separate discussion thread for all review feedback.
Reserve pull request comments for document edits. Seek affected stakeholders
and specialists directly, without blocking on wider review.

Explain rejections with evidence of immaturity, poor wider fit, overriding
constraints, or failed evaluation.

Accepted RFCs MUST reflect design changes before shipment.

Do not delete RFCs. Implemented and rejected RFCs SHOULD be treated as immutable.

Revisit decisions through new RFCs. Maintain links to amendments.

## Architecture audits

Assess the as-built system independently of intended architecture.

Avoid reporting documentation drift.

Prioritize findings, cite files and lines, and describe observed costs.

A finding MAY suggest a fix but SHOULD NOT develop a replacement design.

Include security and privacy review, or handle threat modeling separately in
a risk register.

## Format and tooling

Use version control once collaborative drafts stabilize.

Record repository links to canonical shared documents.

Prefer lightweight markup, Markdown for shorter documents and AsciiDoc for
structured ones.

Author diagrams as text where practical and treat exports as secondary.

Give each document a descriptive name and creation date and follow local
sequencing.

## Best practices

Keep artifacts discoverable.

Link requirements, decisions and prototypes.

Engage specialists early, capture durable trade-offs, reconcile production drift
before the next merge, and avoid duplicating code.

Revisit old RFCs after a year or two to learn from outcomes.
