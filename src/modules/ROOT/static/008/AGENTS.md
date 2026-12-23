# TS-8: Issue Tracking

<!-- 📝 DRAFT -->

<!--
Compact version of TS-8 for AI agents.

Apply when opening, classifying, triaging or progressing development and
operations issues. You SHOULD consult the full standard for details, examples,
and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent ticket identifiers, severity ratings or assignees. You
SHOULD flag missing goals or ambiguous local types for clarification.

Source: https://kieranpotts.com/standards/008
-->

Issues are tickets or work items.

Teams SHOULD track implementation work from proposal to release, so that they
can see what is changing and who is responsible.

## Objectives

Every significant change MUST start as an issue.

The issue record SHOULD be used to prioritize future work, coordinate parallel
changes, spot conflicts, and preserve decisions and their reasoning.

## Issue tracking systems

A project MUST have an authoritative issue tracker.

Every significant code or configuration change MUST begin with a new issue in
the affected component's tracker.

Small chores that affect neither configuration nor behavior MAY be exempt.

Each issue MUST have a unique identifier.

Trackers SHOULD be integrated with repositories, for cross-references,
automated transitions, closure, and branch management.

Broader coordination tools MAY complement technical trackers.

Development and operations teams MUST own the trackers.

Business roles MUST NOT control the trackers.

Development teams MUST add business implementation work in collaboration with
product managers.

Tickets SHOULD be short-lived.

Requirements and architectural decisions SHOULD be stored under version control
near the code.

Feature requests SHOULD be directed to discussions, particularly in open
source projects.

## Issue types

Each issue MUST identify a clear goal and exactly one small, discrete change.

A temporary branch MAY span multiple commits.

A primary type SHOULD be chosen by intent.

Rare overlaps MAY justify secondary types.

Custom types and templates SHOULD be used where the tracker supports them.

The primary list of types in the standard uses "Feature" and "Runtime", where
the detailed guidance and labels use "Behavior" and "Quality". Teams SHOULD
check their local conventions.

The types are as follows.

- **Bug.** Every identified bug MUST be logged. Teams SHOULD use one issue per
  bug, unless a shared cause appears likely. The issue SHOULD include
  reproduction steps, expected and actual results, and the relevant environment
  and evidence.

- **Dev.** An incremental code or configuration change toward a larger goal.
  It SHOULD be kept small.

- **Epic.** A group of issues that are jointly needed for stakeholder value.
  Epics SHOULD NOT be generic groupings. An epic SHOULD be scoped to the
  initiative, and MAY cross repositories.

- **Errata.** A mistake in documentation or content. The issue SHOULD locate
  the mistake and suggest a correction if possible.

- **Behavior.** An issue of this type MUST be opened before adding, changing,
  deprecating, removing, or replacing functionality. It SHOULD define user
  types and consistent acceptance criteria. Small, independent stories are
  RECOMMENDED, stating value, actor, and goal in that order. Stories MUST NOT
  dictate implementation. Unit testing SHOULD stay with the coding work, while
  other tests MAY have separate tasks. Feature flags can hide increments.

- **Incident.** An unexpected production disruption or degradation.
  Dedicated issues MUST track analysis and resolution, ideally automatically.

- **Maintenance.** Routine housekeeping and recurring operations.

- **Quality.** Non-functional constraints. They SHOULD be specified early in
  dedicated issues, with measurable targets where possible, such as recovery
  time.

- **Refactoring.** Necessary local restructuring SHOULD be included in feature
  or fix work. Larger redesigns SHOULD be tracked separately, linking dependent
  features. Current blockers SHOULD be addressed first. Predictable future
  blockers SHOULD be targeted with standalone tickets. Speculative debt SHOULD
  generally be left alone.

- **Spike.** A time-boxed investigation that delivers findings,
  recommendations, or a prototype.

- **Support.** A user request for technical help.

- **Task.** Reserved for otherwise unclassified work outside repository
  artifacts. The standard's decision tree also uses Task as a fallback for code
  changes, which conflicts with this definition.

- **Vulnerability.** Reports MUST be treated as sensitive. They SHOULD be filed
  privately where the tracker allows, and disclosed only after a fix is
  released. They SHOULD use a recognized scoring scheme, with at least the
  levels critical, high, medium, and low. They SHOULD include relevant
  dependency CVEs and tool evidence. Critical and high issues SHOULD be
  prioritized above other work.

## Issue lifecycle

Issue states MUST follow actual practice and change with progress.

A starting sequence of states is Open, Development, Review, Testing, and
Closed.

Branches need no one-to-one mapping to states.

Teams SHOULD use simple visual boards.

Boards MUST be organized at team level.

Each active issue SHOULD have at least one owner.

Assignments MAY change or be shared.

Each person SHOULD usually hold one ticket at a time.

Exceptions MAY be made for blocked work.

Issue ownership and branch ownership SHOULD be synchronized.
