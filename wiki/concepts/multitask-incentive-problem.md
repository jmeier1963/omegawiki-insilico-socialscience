---
title: "Multitask Incentive Problem"
aliases: ["multitask principal-agent problem", "multitasking problem", "incentive distortion across tasks", "Holmstrom-Milgrom multitask model"]
tags: [agency-theory, incentive-design, measurement, goodhart, reward-hacking, job-design]
maturity: stable
definition: "When an agent divides effort among several tasks of unequal measurability, rewarding measurable performance shifts effort away from valuable but unmeasured tasks, so optimal incentives are weaker (possibly a fixed wage) and must be designed together with job design and asset ownership."
key_papers: [multitask-principal-agent-analyses-incentive-contracts]
first_introduced: "1991"
date_updated: 2026-12-12
related_concepts: [agency-costs, attention-scarcity]
---

## Definition

In a multitask principal-agent setting, incentive pay serves two purposes: it allocates risk and it directs the agent's attention among tasks. If some valuable tasks are hard to measure, strong incentives on the measurable ones crowd them out, so low-powered incentives can be optimal ([[multitask-principal-agent-analyses-incentive-contracts]]).

## Intuition

Pay teachers for test scores and they teach to the test. Reward the measurable proxy and you get the proxy, at the expense of everything you didn't measure.

## Variants

- **Incentive intensity and asset ownership** as complements (contractor vs. employee).
- **Job design:** grouping tasks by measurability.
- **Goodhart's law / reward hacking:** the same structure when an optimizer (human or AI) is trained on proxy metrics.

## Comparison

It extends single-task [[agency-costs]] by adding the allocation of attention. It is closely related to Goodhart's and Campbell's laws, but derived formally as an optimal-contracting result.

## Known limitations

- Assumes linear contracts and a known task structure.
- Real measurability is often uncertain and changes over time.

## Open problems

- What does a formal multitask analysis of AI training look like, where verifiable rewards cover only part of the desired behavior?

## Relationship to foundations

## Realized by

## My understanding

Probably the best classical framework for why AI optimized on verifiable proxies, and humans incentivized on AI-measurable output, neglect unverifiable qualities. It links incentive design to [[attention-scarcity]].
