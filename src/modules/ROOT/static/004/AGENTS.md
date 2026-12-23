# TS-4: Modeling

<!-- 📝 DRAFT -->

<!--
Compact version of TS-4 for AI agents.

Apply when modeling software systems and choosing diagram types, abstraction
levels or rendering tools. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent components, dependencies or multiplicities. You SHOULD flag
missing or ambiguous relationships for clarification.

Source: https://kieranpotts.com/standards/004
-->

A model abstracts the functionality and data flow of a system for a particular
audience.

Modelers SHOULD choose the viewpoint first, and then the notation and tool.

## Modeling levels

Conceptual views show major components and interactions, in a form accessible
to non-technical stakeholders.

Logical views show functions and information flows.

Development views show static organization, artifacts, and dependencies.

Process views show concurrency and runtime communication.

Physical views map the other views onto deployment infrastructure.

Technical views identify concrete languages, runtimes, and system software.

Significant end-to-end scenarios SHOULD be traced across views.

## Text-to-diagram modeling tools

Text diagrams support version control and review, but they limit control over
layout.

Mermaid SHOULD be the default text-diagram tool, because browsers render it to
SVG and GitHub and GitLab support it natively in Markdown.

Graphviz and PlantUML are alternatives.

PlantUML needs a local Java runtime or a rendering service.

In VS Code, AsciiDoc diagrams SHOULD be rendered through Kroki: enable Kroki,
set the preview's `kroki-server-url` to the hosted or local server, and use
PlantUML literal blocks.

In VS Code, Markdown diagrams SHOULD use a dedicated PlantUML server, a
compatible extension, and `plantuml` code fences.

For that Markdown setup, `plantuml.server` SHOULD be set.

For that Markdown setup, `PlantUMLServer` SHOULD be selected for
`plantuml.render`.

Kroki is another option for Markdown.

The editor preview SHOULD be verified.

## Notations

Models SHOULD use only the subset of UML (Unified Modeling Language) needed for
clarity, with detail adapted to the audience and purpose.

Class diagrams show static structure. Sequence diagrams show interactions. Use
cases work across programming paradigms.

Models MAY sketch prospective designs or document existing implementations.

Living models SHOULD be kept aligned with the code.

One-off models SHOULD be labeled as snapshots.

A class SHOULD be divided into name, attributes, and operations.

Public, private, protected.

Package-private members SHOULD be marked with `+`, `-`, `#`, and `~`
respectively.

Interfaces SHOULD be labeled, abstract elements italicized, and static members
underlined.

A plain line shows association.

A hollow diamond at the whole shows aggregation.

A filled diamond shows composition, where the parts have dependent lifetimes.

Hollow triangles point to parents.

Dashed open arrows show dependency.

Reflexive links MAY connect a class to itself.

Multiplicity SHOULD be marked at each end of an association, for example `0..1`
or `1..*`.

In use case diagrams, stick-figure actors SHOULD connect to goal ovals.

Dashed arrows show mandatory inclusion and conditional extension.

Hollow triangles show specialization.

Textual use case analysis SHOULD be kept separate from the diagram.
