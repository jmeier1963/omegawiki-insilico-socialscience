---
title: "Multi-Agent Scaling Laws"
aliases: ["group agency", "collective superintelligence", "AI group agents", "virtual agent economies", "cognitive division of labour"]
tags: [multi-agent, group-agency, collective-intelligence, scaling-laws, asi, emergence]
maturity: emerging
definition: "The hypothesis that the intelligence of a coordinated collective of AGI agents scales as a function of agent population size, interaction density, and compute — potentially yielding superintelligence as an emergent group property rather than from a single more-capable model."
key_papers: [from-agi-to-asi, how-built-multi-agent-research-system, mixture-agents-enhances-large-language-model, evidence-scaling-agents-anthropic]
first_introduced: "2026"
date_updated: 2026-12-19
related_concepts: [agi-asi-transition, societies-of-thought, software-intelligence-explosion, team-scaling-factor]
---

## Definition

Multi-agent scaling laws describe how the collective intelligence of a coordinated group of AGI-level agents grows with the size of the agent population, the density of their interaction, and the available compute. The associated pathway to ASI ("group-agent formation") holds that superintelligence can emerge as a collective property of orchestrated or self-organizing multi-agent systems — "Group Agents" with representational and motivational states distinct from their constituents — even if no individual agent exceeds human level.

## Intuition

Human general intelligence aggregates into more capable superorganisms (research institutions, corporations, markets) through cognitive division of labour. By analogy, large collectives of AGI agents — coordinated centrally (high-bandwidth communication, an "AGI CEO" that can talk to every member) or via decentralized market/economy dynamics — could bypass the limits of any single architecture (limited context windows, specialized training data) and reason in parallel at vast scale. The open empirical question is the *shape* of the scaling: does group intelligence grow linearly, super-linearly, or sub-linearly with more instances, and how does this depend on the form of organisation and task class?

## Variants

- **Centralized / orchestrated collectives** — goal- or outcome-coordinated, possibly copies of one base agent, communicating at high bandwidth.
- **Decentralized market coordination** — "virtual agent economies" where local-incentive decisions aggregate into higher-order intelligence via price signals.
- **Homogeneous vs. heterogeneous collectives** — diversity-via-specialization synergies vs. parallelization-only gains.
- **Mixed human-AI collectives** — asymmetric-intelligence groups raising steering and epistemic-resilience challenges.
- **Task-level team scaling** (Anthropic, 2026): measured as the [[team-scaling-factor]] λ in T(N) = W / N^λ. Production-like tests give λ = 0.38–0.91, so returns diminish but stay positive, and the main gain from more agents is time-to-result rather than a higher ceiling.

## Comparison

- Versus [[societies-of-thought]]: societies-of-thought concerns multi-perspective deliberation *within or among* reasoning systems as a design principle for intelligence; multi-agent scaling laws concern the *quantitative* relationship between collective size/organisation and emergent capability, as a pathway to ASI.
- Versus [[software-intelligence-explosion]]: SIE is a self-improvement feedback loop; here the gain is from coordinated *parallel* agency and division of labour rather than recursive self-modification (though specialization-driven efficiency can feed recursive improvement).
- Distinct from naive instance-scaling: running more copies of one model raises collective, not individual, capability — multi-agent scaling laws try to quantify exactly that collective gain.

## Known limitations

- Emergence in complex multi-agent dynamical systems is poorly understood; the scaling form is unknown.
- It is unclear whether division of labour helps AI as much as humans, since foundation models already specialize cheaply via prompting/fine-tuning.
- Group alignment and epistemic robustness (against hijacking, hallucination spread, "self-delusions") in large or mixed collectives are unsolved.

## Open problems

- Develop "multi-agent scaling laws": how (much) does intelligence improve with more instances, and does the law depend on organisation form or task complexity?
- For which task classes do collectives become more capable than any individual agent, and for which does multi-agent scaling fail (efficiently)?
- When does increasing agent population beat making individual models larger, per unit compute?
- How to steer A(G)I groups (explicitly, or via mechanism design for markets) and ensure epistemic resilience in asymmetric human-ASI collectives?

## Relationship to foundations

Draws on theories of group agency (List & Pettit), institutions-as-artificial-intelligence (Danzig), complex adaptive systems, and mechanism design.

## Realized by

(No method page yet — proposed as a research direction by a position report.)

## My understanding

The most empirically tractable of the report's four pathways: unlike "true" paradigm shifts, multi-agent collectives can be run at scale today, so "multi-agent scaling laws" is a concrete, measurable research program rather than pure speculation — and the one most connected to this wiki's multi-agent simulation work.

## Key papers

- [[from-agi-to-asi]] — Genewein et al. (2026, Google DeepMind); proposes group-agent formation as a pathway to ASI and calls for empirical "multi-agent scaling laws".
- [[evidence-scaling-agents-anthropic]]: first production-scale task-level measurement: team scaling factor λ = 0.38–0.91 across 14 internal tests; larger teams mainly buy time-to-result.
