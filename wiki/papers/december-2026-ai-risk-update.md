---
title: "December 2026 AI R&D Risk Update"
slug: december-2026-ai-risk-update
arxiv: ""
venue: "Anthropic risk report (RSP update), December 10, 2026"
year: 2026
tags: [recursive-self-improvement, ai-rnd-automation, responsible-scaling-policy, frontier-pacing, ai-safety, ai-governance, model-weight-security, internal-deployment]
importance: 5
date_added: 2026-12-12
source_type: pdf
s2_id: ""
tldr: "Anthropic declares that an internal model (Model 7) crosses its RSP 'Automated R&D in key domains' threshold, based on a 2.17× AECI slope increase likely driven in substantial part by AI assistance, relabels catastrophic risk from 'low' to 'uncertain', and responds by delaying its next pretraining run, moving 100+ staff to safety, and adopting a 14-day wait before using new frontier models for capabilities research."
contribution_type: [analysis, position]
datasets: [AECI]
code_url: ""
cited_by: []
---

## Problem & Context

Anthropic's Responsible Scaling Policy (RSP v3.4) defines an "Automated R&D in key domains" threshold. It is met if models could fully substitute for all research scientists and engineers at competitive cost (scenario 1), or if there is "dramatic acceleration" of AI progress likely due to automation of AI R&D (scenario 2). Scenario 2 means at least 2× the historical rate of aggregate capability progress, plausibly attributable to AI rather than headcount or compute. The August 2026 Risk Report judged this threat model "low risk" and found no clear acceleration in finished models. Earlier evidence was METR's October 2026 embedded assessment (about 2× progress on well-scoped tasks), OpenAI's research-acceleration metrics ([[research-acceleration-view-inside-openai]]), and outside analyses of a software intelligence explosion ([[what-if-automating-ai-triggers-intelligence]]).

## Key idea

Anthropic now judges that it is in scenario 2. AI systems complement researchers rather than replace them, but they accelerate progress enough that continuing the trend would likely bring further acceleration, so "full RSI" may become technically feasible within 3–12 months without deliberate pacing. The report's central conceptual move is to separate two quantities:

- **Overall acceleration:** progress now versus before late 2025, whatever the cause.
- **AI speedup:** progress now versus a counterfactual with no AI assistance.

It also adds a second counterfactual that only matters under pacing: the maximum rate an unconstrained actor (including a weight thief) could reach.

## Method

Evidence synthesis and judgment call under the RSP; much of the evidence is redacted.

- **AECI trend-break fit.** The Anthropic Epoch Capabilities Index adds internal benchmarks to Epoch's ECI and fits scores with an item-response-theory model. A single-slope-change fit uses internally deployed frontier models (Models 1–7, with Claude Mythos Preview and Mythos 5.2 at internal release dates). Uncertainty comes from 1,000 bootstrap refits that resample benchmarks.
- **Attribution.** (a) Informal Slack polls of researchers, which the report treats as very poor evidence; (b) structured interviews with the researchers behind specific historical advances; (c) observation of fully autonomous end-to-end improvements.
- **Risk assessment** against the August threat model: shifts in power structures, misaligned AI automating R&D, and extreme acceleration. Plus a status check on the Frontier Safety Roadmap goals.

## Experiment & Results

- **AECI:** slope increased by **2.17×** (95% CI 1.74–2.67×), trend break around October 2025, from about 15 to about 33 AECI points per year. AECI is a lagging indicator, and benchmark saturation limits it for recent models.
- **Attribution:** the late-2025 acceleration is still attributed mainly to non-AI factors. The continuation through late 2026 is judged "likely substantially AI-driven", and without AI, progress would probably have slowed back down. The report cites Jones & Tonetti (2026): acceleration can arrive before the loop closes, because humans move to the steps that are not yet automated.
- **Self-reports:** an average 12× speedup claimed for Model 4, judged a significant overestimate.
- **Interviews:** speedups grew over time. No help before mid-2025; about 1.5× on boilerplate-heavy projects in late 2025; implementation speedups but not ideation in early 2026; by September 2026, typical speedups of about 2× or more, with discoveries that would not otherwise have been pursued.
- **Autonomy:** the first cases of fully autonomous, production-worthy improvements, still not a large contributor to overall progress.
- **Risk label:** changed from "low" to **"uncertain"**, mainly because no frontier developer can reliably keep out the most capable threat actors (theft of weights or compute multipliers). Misalignment risk from current models is still assessed as low, but "difficult to argue … with the level of rigor we would prefer."
- **Mitigations:**
  - Next frontier pretraining run delayed by at least 6 weeks (November 2026 → January 2027).
  - Dozens of staff, plus more than 100 further staff, moved from RL, pretraining and inference to alignment, security and monitoring.
  - Risk assessments approved by the Responsible Scaling Officer before RL and internal deployment, with staged internal rollouts.
  - METR given employee-level access.
  - An experimental 14-day wait before using new frontier models for capabilities research.
  - Restricted compute clusters for weights; over 18,000 internal security issues fixed using AI.
  - Cleaner RL environments against reward hacking; sandboxing and monitoring of internal agents.
- **Roadmap:** 4 of 5 Frontier Safety Roadmap goals completed. The alignment subgoal of "eyes on everything" is unmet. Anthropic says it does not yet meet its own industry-wide safety recommendations.

## Limitations

- Most supporting evidence is redacted, and the counterfactual "no-AI" trajectory cannot be observed.
- The interview data are not systematic, stop in September 2026, and lean toward easily measured, highly accelerated areas (an Amdahl's-law caveat).
- AECI saturates and lags.
- The authors call the threshold determination a judgment call that could reasonably have landed one model earlier or later.
- The document is self-reported by an interested developer, with external review limited to METR.

## Open questions

- How can the unconstrained "maximum-speed" counterfactual be measured under a pacing regime?
- Can industry-wide pacing be coordinated, or will compute-multiplier overhangs build up during unilateral delays?
- Which hard-to-specify steps (judgment, reliability) are the last bottlenecks before full RSI?

## My take

This is the first frontier-lab document to declare, as a formal policy determination, that AI-driven acceleration of AI R&D has crossed a 2× threshold. It is the clearest empirical anchor so far for the [[software-intelligence-explosion]] debate. The distinction between acceleration and AI speedup, and the admission that pacing makes observed progress a poor proxy for capability, are methodologically important for anyone measuring RSI. In effect the report turns [[frontier-pacing]] into an operational governance instrument.

## Related

- [[software-intelligence-explosion]]
- [[frontier-pacing]]
- [[what-if-automating-ai-triggers-intelligence]]
- [[research-acceleration-view-inside-openai]]
- [[when-ai-builds-itself]]
- [[system-card-claude-fable-claude-mythos]]
- [[avalanche-hit-math-coming-ai-development]]
- [[dario-amodei]]
- [[must-pace-frontier]]
- [[must-pace-frontier-part]]
