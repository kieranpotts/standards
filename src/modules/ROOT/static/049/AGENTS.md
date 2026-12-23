# TS-49: Cloud Platform Engineering

<!--
Compact version of TS-49 for AI agents.

Apply when designing self-service cloud platforms and deployment environments.
Consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

Do not assume supported stacks, isolation boundaries, or scaling limits. Flag
missing platform decisions for clarification.

Source: https://kieranpotts.com/standards/049
-->

A self-service platform lets teams build, test, deploy, and operate
applications with minimal operations support and little extra work.

## Guiding principles

Aim for aligned autonomy. Give teams context and freedom within global
constraints. Central approval of every choice slows delivery. Unbounded choice
fragments pipelines, monitoring, and migrations. Some decisions MUST be
centralized and the platform SHOULD NOT support unlimited stacks.

Ask leaders for architectural guidance, expectations, and business consequences
of divergence. Teams SHOULD capture the guidance in decision records and make
aligned choices easy through platform defaults or “paved roads.”

Automate management at scale. Management and CI/CD tools MUST scale with
managed objects, operate reliably without introducing errors, and work on
multiple objects concurrently. Staffing MUST remain sufficient to design,
operate, and evolve the platform.

## Multi-product deployments

Separate provider accounts per product are RECOMMENDED. A shared infrastructure
account can centralize networking, DNS, and data services. AWS Organizations,
shared subnets via RAM, and cross-account roles support this. Separate VPCs
within one account simplify connectivity but weaken isolation, scaling, and
cost attribution.

## Development and testing environments

Development and testing environments SHOULD be isolated, ephemeral, and
automatically created and destroyed. Infrastructure as code is RECOMMENDED for
repeatability and rollback. They MUST closely replicate production
infrastructure and configuration. Differences SHOULD be limited to dummy data
and typically fewer resources. Shut idle environments down to save costs.

## Cloud service models and platform evolution

Teams may migrate gradually from managed virtual machines through PaaS to
container orchestration. From PaaS onward, engineers SHOULD NOT have
interactive production shells. Ship logs, metrics, and traces off-instance
before removing access. Replace instances from versioned artifacts to prevent
drift.

An internal developer platform SHOULD focus on common tasks such as deployment,
diagnostics, and rollback. A stable interface shields teams from orchestrator
changes.

Autoscaling is OPTIONAL and RECOMMENDED for mature platforms with stateless
workloads and disposable instances. Policies MUST reflect actual capacity
constraints. They SHOULD measure the bottleneck, including proxies or pools,
and cap scaling at downstream capacity.
