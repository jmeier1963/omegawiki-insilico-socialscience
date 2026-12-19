---
title: "Team Scaling Factor"
aliases: ["agent team scaling factor", "team scaling exponent", "lambda (agent teams)", "delayed team scaling factor", "agent-team size as a scaling axis"]
tags: [multi-agent, agent-teams, scaling-laws, agentic-ai, ai-rnd-automation, coordination]
maturity: emerging
definition: "A task-specific exponent λ in T(N) = W / N^λ that measures how much faster a team of N AI agents reaches a given score as the team grows, with λ = 0 meaning added agents do not help and λ = 1 meaning perfect parallel speedup."
key_papers: [evidence-scaling-agents-anthropic]
first_introduced: "Evidence from scaling agents at Anthropic (2026)"
date_updated: 2026-12-19
related_concepts: [multi-agent-scaling-laws, parallel-agent-supervision, agent-autonomous-task-horizon, coasean-ceiling-ai-coordination, software-intelligence-explosion]
parent_topic: ""
---

## Definition

The team scaling factor λ summarizes how well a task parallelizes across a team of AI agents. For each task, fit **T(N) = W / N^λ**, where T(N) is the time a team of N agents takes to reach a given score and W is a task constant. A team k times as large is then k^λ times as fast: four times the agents at twice the speed gives λ = 0.5. A **delayed** variant, T(N) = t₀ + W / N^λ, separates a fixed setup period t₀ (reading the task, dividing the work, laying groundwork) that extra agents barely shorten, so λ then measures scaling after setup.

## Intuition

Adding agents is a third way to spend compute on capability, next to training larger models and letting a model think longer. Most tasks show diminishing but positive returns (0 < λ < 1). Each added agent helps, but less than the previous one, because agents duplicate work, pursue conflicting ideas, or spend time coordinating. Returns depend on decomposability. Searching unrelated parts of a codebase for the same bug splits almost perfectly. A proof with tightly coupled lemmas, or a task bottlenecked on one shared physical instrument, does not. The main payoff of a larger team is **time-to-result** rather than a higher ceiling: smaller teams can often match larger ones given enough time, and large teams trade a little extra compute for a lot of calendar time.

## Variants

- **Plain λ** fitted from time to reach a fixed fraction (e.g. 95%) of a reference team's score. Anthropic reports a range of 0.38–0.91 across 14 internal AI R&D, engineering, math and science tests.
- **Delayed λ** (with setup period t₀). Examples: a proof task at 0.89 after ≈0.3 h of setup, an optimization task at 0.66 after ≈0.4 h. Recommended for predicting gains on longer tasks, where fixed setup matters less.
- **Resource-bounded λ.** When agents share a physical bottleneck (one microscope), λ collapses at larger N. Going from 8 to 32 agents added only ≈20% more observations, and adding hardware restores scaling.
- **Open-ended portfolio λ ≈ 1.** When each agent pursues its own line of inquiry with little overlap, as in open-ended scientific research, returns barely diminish.

## Comparison

- vs. [[multi-agent-scaling-laws]]: that concept is the broad hypothesis and research program that collective capability scales with agent population, possibly to superintelligence. The team scaling factor is one concrete, task-level measurement of that relationship. It measures speed to a fixed score, not emergent capability beyond any single agent.
- vs. [[parallel-agent-supervision]]: supervision concerns one *human* overseeing several agents. The team scaling factor concerns agents coordinating among themselves, with the human typically talking to one coordinating agent.
- vs. model scaling: in one test a single stronger-model agent beat four weaker-model agents (Opus 5.5 ≈1.9× vs four Opus 5 agents ≈1.4×), so team size and model quality are partly substitutable but not equivalent.
- Echoes Brooks's law and classic diminishing returns to team size in human organizations, and the coordination-cost limits in [[coasean-ceiling-ai-coordination]].

## Known limitations

- Task-specific, and usually fitted on very few team sizes (often 10/30/100), so extrapolation outside the tested range is weak.
- Sensitive to the chosen score threshold. Extra agents help less early in a task and more near the end: 4× faster to 50% but 10× faster to 95% of the final score.
- So far measured only on internal, unreleased tasks by a single AI developer.

## Open problems

- Predicting λ ex ante from task structure (decomposability, verification cost, shared resources).
- Whether agent teams can raise their own λ by building coordination infrastructure (e.g. shared work queues).
- How team scaling composes with model scaling and with oversight overhead (self- and peer-checking consumed ≈a third of output tokens in Anthropic's fleet).

## Relationship to foundations

Draws on the economics of team production and diminishing returns to labor, and on parallel-computing speedup laws (Amdahl-style serial fractions correspond to the setup period t₀).

## Realized by

(No method page yet.)

## My understanding

A useful, cheap number that turns "do more agents help?" into a fit-able quantity. Its organizational message matters most for this wiki: the economics of agent teams look like the economics of human teams (diminishing returns, coordination overhead, bottlenecks), but with near-zero hiring and onboarding friction. Calendar time becomes something firms can buy with compute.

## Key papers

- [[evidence-scaling-agents-anthropic]]: introduces the metric. λ = 0.38–0.91 across 14 tests, ≈0.5 on training-step optimization, ≈0.3 on antibody design, ≈0.6 on microscopy, ≈1 on open-ended research.
