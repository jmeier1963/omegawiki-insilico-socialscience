---
title: "Multitask Principal-Agent Analyses: Incentive Contracts, Asset Ownership, and Job Design"
slug: multitask-principal-agent-analyses-incentive-contracts
arxiv: ""
venue: "Journal of Law, Economics, & Organization 7 (Special Issue): 24–52"
year: 1991
tags: [agency-theory, principal-agent, multitask, incentive-design, job-design, measurement, goodhart]
importance: 5
date_added: 2026-12-12
source_type: pdf
s2_id: ""
tldr: "Holmstrom and Milgrom show that when an agent splits effort across several tasks of unequal measurability, strong incentives on the measurable tasks pull attention away from the unmeasured ones, so optimal contracts are often low-powered or fixed-wage, and incentive intensity, asset ownership and job design must be chosen as complements."
contribution_type: [theory]
datasets: []
code_url: ""
cited_by: []
---

## Problem & Context

Single-task principal-agent theory, building on agency costs ([[theory-firm-managerial-behavior-agency-costs]]), frames incentive design as a trade-off between incentives and risk sharing. It cannot explain why real employment contracts so often pay fixed wages and why incentives inside firms are so much weaker than market incentives. Critics of teacher pay tied to standardized tests illustrate the point: rewarding only measurable skills crowds out unmeasured teaching goals.

## Key idea

When an agent allocates effort across **multiple tasks** that compete for attention, incentive pay serves two purposes: it allocates risk and it **directs attention among tasks**. Raising compensation for one task shifts effort away from the others. If some valuable tasks are hard to measure, the optimal contract can be a **fixed wage independent of measured performance**, and the value of incentivizing any one activity falls with how hard *other* activities are to measure. Incentive intensity, asset ownership and job restrictions are **complementary instruments**.

## Method

A formal linear-exponential-normal (LEN) multitask model: effort vector t, a cost function C(t) with substitution across tasks, noisy performance measures, and an optimal linear contract. Specializations cover:

- Unmeasurable change in asset value, which explains when employees vs. contractors own assets, and why accounting uses fixed depreciation.
- Job design: grouping tasks by measurability, and restricting outside activities as a substitute for incentive pay.

## Experiment & Results

Theoretical results:

1. A fixed wage can be optimal.
2. Incentives on one task are weaker the harder it is to measure the competing tasks.
3. Asset ownership by the agent and high-powered incentives go together (contractor model), as do employee status and low-powered pay.
4. Hard-to-measure tasks should be grouped into jobs with low-powered incentives, and easy-to-measure tasks into jobs with strong incentives.
5. Limiting an agent's personal business activities is an incentive instrument.

## Limitations

- Relies on linear contracts and specific functional forms; static.
- Assumes the principal knows which tasks exist and how measurable they are.

## Open questions

- How does the multitask logic carry over to training AI on proxy rewards, where optimization pressure on measurable objectives degrades unmeasured behavior (reward hacking, Goodhart)?

## My take

This is the economist's formal version of Goodhart's law. It is probably the most useful classical lens on reward hacking, benchmark gaming and AI-assisted work where only part of the output is verifiable: strong optimization of measured proxies systematically starves the unmeasured dimensions. See [[multitask-incentive-problem]].

## Related

- [[multitask-incentive-problem]]
- [[agency-costs]]
- [[theory-firm-managerial-behavior-agency-costs]]
- [[designing-organizations-information-rich-world]]
