# TS-49: Cloud Platform Engineering

<!-- 📝 DRAFT -->

<!--
Compact version of TS-49 for AI agents.

Apply when designing self-service cloud platforms and deployment environments.
You SHOULD consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

You MUST NOT assume supported stacks, isolation boundaries, or scaling limits.
You SHOULD flag missing platform decisions for clarification.

Source: https://kieranpotts.com/standards/049
-->

A self-service platform lets teams build, test, deploy, and operate
applications with minimal operations support and little extra work.

## Guiding principles

Platforms SHOULD aim for aligned autonomy: teams are given context and freedom
within global constraints.

Central approval of every choice slows delivery.

Unbounded choice fragments pipelines, monitoring, and migrations.

Some decisions MUST be centralized.

The platform SHOULD NOT support unlimited stacks.

Teams SHOULD ask leaders for architectural guidance, expectations, and the
business consequences of divergence.

Teams SHOULD capture the guidance in decision records, and make aligned choices
easy through platform defaults, also called "paved roads".

Management of resources SHOULD be automated at scale.

Management and CI/CD tools MUST scale with the number of managed objects,
operate reliably without introducing errors, and work on multiple objects
concurrently.

Staffing MUST remain sufficient to design, operate, and evolve the platform.

## Multi-product deployments

Separate provider accounts per product are RECOMMENDED.

A shared infrastructure account can centralize networking, DNS, and data
services.

AWS Organizations, shared subnets via Resource Access Manager (RAM), and
cross-account roles support this arrangement.

Separate VPCs (virtual private clouds) within one account simplify
connectivity, but weaken isolation, scaling, and cost attribution.

## Development and testing environments

Development and testing environments SHOULD be isolated, ephemeral, and
automatically created and destroyed.

Infrastructure as code is RECOMMENDED for repeatability and rollback.

These environments MUST closely replicate production infrastructure and
configuration.

Differences SHOULD be limited to dummy data and typically fewer resources.

Idle environments SHOULD be shut down to save costs.

## Cloud service models and platform evolution

Teams may migrate gradually from managed virtual machines, through PaaS
(platform as a service), to container orchestration.

From PaaS onward, engineers SHOULD NOT have interactive production shells.

Logs, metrics.

Traces SHOULD be shipped off-instance before access is removed.

Instances SHOULD be replaced from versioned artifacts, to prevent drift.

An internal developer platform SHOULD focus on common tasks such as deployment,
diagnostics, and rollback.

A stable interface shields teams from orchestrator changes.

Autoscaling is OPTIONAL.

Autoscaling is RECOMMENDED for mature platforms with stateless workloads and
disposable instances.

Autoscaling policies MUST reflect actual capacity constraints.

Policies SHOULD measure the bottleneck, including proxies or pools, and cap
scaling at downstream capacity.
