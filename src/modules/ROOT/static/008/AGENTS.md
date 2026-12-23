# TS-8: Issue Tracking

<!--
Compact version of TS-8 for AI agents.

Apply when opening, classifying, triaging or progressing development and
operations issues. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent ticket identifiers, severity ratings or assignees. Flag missing
goals or ambiguous local types for clarification.

Source: https://kieranpotts.com/standards/008
-->

Issues are tickets or work items. Track implementation work from proposal to
release so a team can see what is changing and who is responsible.

## Objectives

Every significant change MUST start as an issue. Use the record to prioritize
future work, coordinate parallel changes, spot conflicts and preserve decisions
and reasoning.

## Issue tracking systems

A project MUST have an authoritative issue tracker. Every significant code or
configuration change MUST begin with a new issue in the affected component's
tracker. Small chores affecting neither configuration nor behavior MAY be
exempt. Each issue MUST have a unique identifier.

Integrate trackers with repositories for cross-references, automated
transitions, closure and branch management. Broader coordination tools MAY
complement technical trackers.

Development and operations teams MUST own the trackers. Business roles MUST NOT
control them. Development teams MUST add business implementation work in
collaboration with product managers. Keep tickets short-lived. Store
requirements and architectural decisions under version control near code and
direct feature requests to discussions, particularly in open source.

## Issue types

Each issue MUST identify a clear goal and exactly one small, discrete change. A
temporary branch MAY span multiple commits. Choose a primary type by intent.
Rare overlaps MAY justify secondary types. Use custom types and templates where
available. The primary list uses Feature and Runtime where the detailed guidance
and labels use Behavior and Quality. Check local conventions.

- **Bug** — Every identified bug MUST be logged. Use one issue per bug unless a
  shared cause appears likely. Include reproduction steps, expected and actual
  results, relevant environment and evidence.
- **Dev** — Keep an incremental code or configuration change toward a larger
  goal small.
- **Epic** — Group issues jointly needed for stakeholder value. Avoid generic
  groupings. Scope to the initiative and cross repositories where appropriate.
- **Errata** — Locate the documentation or content mistake and suggest a
  correction if possible.
- **Behavior** — You MUST open a Behavior issue before adding, changing,
  deprecating, removing or replacing functionality. Define user types and
  consistent acceptance criteria. Prefer small independent stories stating
  value, actor and goal in that order. Stories MUST NOT dictate implementation.
  Keep unit testing with coding. Other tests MAY have separate tasks. Flags can
  hide increments.
- **Incident** — Record unexpected production disruption or degradation.
  Dedicated issues MUST track analysis and resolution, ideally automatically.
- **Maintenance** — Track routine housekeeping and recurring operations.
- **Quality** — Specify non-functional constraints early in dedicated issues
  with measurable targets where possible, such as recovery time.
- **Refactoring** — Include necessary local restructuring in feature or fix
  work. Track larger redesigns separately, linking dependent features. Address
  current blockers first, target predictable future blockers with standalone
  tickets and generally leave speculative debt alone.
- **Spike** — Time-box an investigation. Deliver findings, recommendations or a
  prototype.
- **Support** — Track user requests for technical help.
- **Task** — Reserve for otherwise unclassified work outside repository
  artifacts. The decision tree also uses Task as a fallback for code changes,
  conflicting with its definition.
- **Vulnerability** — Treat reports as sensitive. File privately where available
  and disclose only after release of a fix. Use recognized scoring, at least
  critical, high, medium or low. Include relevant dependency CVEs and tool
  evidence. Prioritize critical and high issues above other work.

## Issue lifecycle

States MUST follow actual practice and change with progress. A starting sequence
is Open, Development, Review, Testing and Closed. Branches need no one-to-one
mapping to states.

Use simple visual boards. Boards MUST be organized at team level. Each active
issue SHOULD have at least one owner. Assignments MAY change or be shared.
Usually keep one ticket per person, allowing exceptions for blocked work.
Synchronize issue and branch ownership.
