# TS-54: Threat Modeling

<!--
Compact version of TS-54 for AI agents.

Apply when planning security and privacy assessments or maintaining risk
registers. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not invent trust boundaries, likelihoods, or accepted risks. Flag missing
evidence and mitigation decisions for clarification.

Source: https://kieranpotts.com/standards/054
-->

Threat modeling helps teams identify security and privacy risks and agree on
responses while the design can still change.

## Threat modeling defined

Systematically analyze representations of the system. Capture threats, ratings,
and mitigation strategies in a threat assessment table, then track their
evolution in the application risk register.

## General best practices

Workshops SHOULD start during design and assessments SHOULD evolve with the
system, business needs, and threats. Avoid waiting until release. A team
security champion SHOULD facilitate participation from architecture, security,
product, business, engineering, testing, and operations.

Workshops SHOULD use multiple models. Recommended views cover infrastructure,
data at rest and in transit, services, interfaces and boundaries, business
processes, and external dependencies.

## Threat modeling frameworks

STRIDE covers spoofing, tampering, repudiation, information disclosure, denial
of service, and elevation of privilege. PASTA connects business objectives to
technical scope, decomposition, vulnerabilities, and impact. VAST pairs
application process flows with operational attack trees.

LINDDUN examines privacy risks from linkability, identification,
non-repudiation, detectability, disclosure, unawareness, and non-compliance.
Attack trees decompose goals into possible paths. Kill chains follow stages
from reconnaissance to objectives.

## Threat modeling workshops

Teams SHOULD hold regular, structured sessions. Iteration boundaries are
RECOMMENDED and teams SHOULD integrate assessment into individual feature
development. Review objectives and scope, map architecture and flows, assess
each component, rank risks, then prioritize mitigations.

Teams SHOULD produce a formal report and summary table. Record entry points and
trust boundaries, component responsibilities and trust, flows with protocols
and authentication, and assets with sensitivity, integrity, availability, and
privacy needs. Link threats to affected flows or components, countermeasures,
and ratings.

## Identifying threats

STRIDE is the RECOMMENDED minimum. Complex systems SHOULD add frameworks and
public vulnerability data. Use OWASP categories and workshop questions to test
coverage.

For memory-unsafe or native code, including inherited libraries and runtime
extensions, analysis MUST cover language semantics, compiler, runtime, OS, and
hardware. Where expertise permits, participants SHOULD assess and record
implementation-specific impact. Otherwise they MUST rate the defect
exploitable. Teams SHOULD explicitly record a finding of no native code.

Record platform hardening as countermeasures with residual risk. Keep memory
defects open until repaired or replaced.

## Risk ratings

Each threat SHOULD receive likelihood and impact scores combined into an
overall severity. Choose a consistent scale. The illustrated matrix is an
example.

## Mitigation strategies

Decide how to address each threat. Teams SHOULD record why they chose controls
or declined action. Options include MFA, access controls, encryption,
signatures, alerts, rate limits, shorter retention, reviews, dependency
management, and testing.

## Risk register

New threats SHOULD enter a tabular register. Recommended fields include a
reference, unique name identifying the affected process, consistent category,
detailed exposure, probability, impact, severity, mitigation steps and status
or deadline, residual risk, additional countermeasures with dates or status,
and last review date.
