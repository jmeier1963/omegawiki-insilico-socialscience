---
title: "We Must Pace the Frontier, Part 2"
slug: must-pace-frontier-part
arxiv: ""
venue: "Essay, darioamodei.com, November 2026"
year: 2026
tags: [frontier-pacing, recursive-self-improvement, ai-legislation, ai-governance, ai-safety, third-party-evaluation, responsible-scaling-policy]
importance: 5
date_added: 2026-12-12
source_type: pdf
s2_id: ""
tldr: "Amodei proposes five principles for frontier AI legislation (risk assessments covering internal training, mandatory government testing with blocking power, embedded evaluators, a 60–90-day waiting period that caps recursive self-improvement, and capability-threshold-based pacing) and reports Anthropic's voluntary first steps: a 14-day RSI waiting period, a pretraining delay of at least six weeks, and more than 100 additional staff moved from capabilities to safety."
contribution_type: [position]
datasets: []
code_url: ""
cited_by: []
---

## Problem & Context

This follows [[must-pace-frontier]] (September 2026). Since then:
- Anthropic has started working with embedded evaluators.
- The White House Accord on Super Intelligence has endorsed similar steps across the industry.
- The White House has set up an AI incident-reporting hotline with China.

Amodei restates Anthropic's theory of change: the size of AI risk is not "grim cosmic dice" but depends on how AI is built, and a "race to the top" uses market-like forces such as recruiting, customers and media to spread responsible practices. He argues that this approach is no longer enough on its own. AI is surpassing humans in domain after domain, and a single defecting company can put the public at risk. Self-regulation therefore cannot be the complete answer, any more than it is in aviation or pharmaceuticals.

## Key idea

Effective frontier AI legislation should rest on five principles:

1. **Risk assessment requirements**, extended from commercial releases to *internal* training and deployment, since internal models can cause alignment incidents or be stolen. Serious incidents must be publicly disclosed.
2. **Testing and auditing.** Mandatory testing by government or licensed third parties for bio, cyber and loss-of-control risks. Government can block both public releases and internal frontier training or deployment, under a defined administrative process. Testing includes red-teaming of weight and algorithmic-secret security.
3. **Embedded evaluators with employee-like access**, required by law and modelled on bank supervision.
4. **A speed limit to prevent full RSI.** RSI is a spectrum, running from mundane AI-assisted chip kernels and data filters to "full RSI", where models autonomously build their successors. The proposal is a waiting period of initially 60–90 days, extendable by a qualified agency, before a significantly more capable model may be used to improve future models' capabilities. It works as a "control rod" on the automation loop, with narrow exceptions for safety work.
5. **Pacing the frontier.** Two options are on the table: compute limits on capabilities R&D, or blocking models that cross capability thresholds without matching safety and security. Amodei prefers the second, because it directly rewards making models safer. A qualified agency (e.g. CAISSI) would set the thresholds.

Cross-cutting positions:
- Rules apply only to frontier companies.
- Federal law should be a floor, not a ceiling: no preemption of state law.
- Regulation adds to tort liability and does not replace it.
- Domestic pacing should be paired with strong export controls and distillation crackdowns. The MATCH, AI OVERWATCH and Chip Security acts are named.

## Method

Policy essay plus a self-report of voluntary actions. Anthropic describes most of these as experiments rather than permanent commitments.

## Experiment & Results

Anthropic's voluntary steps:

- **Risk assessments for internal training and deployment.** These go to the board, the Long-Term Benefit Trust and external evaluators. Approval by the Responsible Scaling Officer gates substantially more powerful runs.
- **Testing delays.** General release of new frontier models is paused until misuse classifiers improve. Full internal deployment of a frontier model is also delayed.
- **Embedded evaluators** are now in place, and the set is expanding.
- **RSI waiting period.** For 14 days after training each frontier-advancing model, the model is not used for capabilities research; safety, security and alignment work are exempt. This is far shorter than the proposed 60+ days, but it prevents the tightest version of the loop.
- **Pacing.** Pretraining of the next model is delayed by at least six weeks, from November to January, to raise weight security and alignment quality. The delay was proactive, not triggered by an incident, and smaller-scale internal R&D continues.
- **Supporting measures:**
  - Dozens of technical staff from RL, pretraining and inference have already moved to alignment, security, monitoring and safeguards, and more than 100 more are moving.
  - Highly restricted compute clusters are in place.
  - More than 18,000 internal security issues have been found and fixed using AI-driven vulnerability discovery.
  - Third-party dependencies are being replaced with software written in-house.
  - RL environments and pretraining data are being cleaned up.
  - Each new algorithmic advance gets an alignment and monitorability assessment before it is used in training.

## Limitations

- These are self-reported actions with no independent verification yet; embedded evaluators have publication rights but no reports have appeared.
- The 14-day period is symbolic next to the essay's own 60–90-day proposal.
- The capability yardstick that blocking-based pacing needs does not exist yet. The essay points to OpenAI's perplexity-based measure as a first step.
- Political feasibility is acknowledged to be unknown.

## Open questions

- Where exactly does the line fall between "safety-targeted" and "capabilities" use of a new model during the waiting period, and can evaluators police it?
- Does blocking-based pacing need a public, standardized capability measure to be enforceable?
- Does continuing small-scale R&D during a pretraining delay build up a "compute-multiplier overhang", as footnote 8 itself concedes?

## My take

This is the most concrete public blueprint so far for regulating RSI as a rate rather than a binary. The "waiting period as control rod" framing is useful: it turns an abstract takeoff concern into a parameter (days) that a regulator can measure and adjust. It matches the actions in [[december-2026-ai-risk-update]] nearly one for one, which suggests the two documents were coordinated.

## Related

- [[frontier-pacing]]
- [[rsi-speed-limit]]
- [[embedded-evaluators]]
- [[software-intelligence-explosion]]
- [[frontier-ai-compute-governance]]
- [[must-pace-frontier]]
- [[december-2026-ai-risk-update]]
- [[ai-safety-wait]]
- [[quickly-there-no-time]]
- [[dario-amodei]]
