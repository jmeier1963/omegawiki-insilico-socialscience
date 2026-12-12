---
title: "Frontier Pacing"
aliases: ["pacing the frontier", "deliberate slowdown of AI progress", "capability pacing", "pacing regime"]
tags: [ai-governance, ai-safety, recursive-self-improvement, responsible-scaling-policy, ai-rnd-automation]
maturity: emerging
definition: "Deliberately limiting the rate at which frontier AI capabilities advance (for example by delaying training runs, imposing waiting periods, or reallocating staff to safety) so that mitigations, security and understanding can keep up with AI-accelerated R&D."
key_papers: [december-2026-ai-risk-update, must-pace-frontier, must-pace-frontier-part, ai-safety-wait, quickly-there-no-time]
first_introduced: "2026"
date_updated: 2026-12-12
related_concepts: [software-intelligence-explosion, frontier-ai-compute-governance, embedded-evaluators, rsi-speed-limit]
---

## Definition

Frontier pacing is a developer's or regulator's deliberate choice to run frontier capability progress below its technically achievable maximum. The aim is to buy time for alignment, security and oversight once AI is materially accelerating AI R&D.

## Intuition

When AI speeds up its own development, the observed rate of progress stops being a good proxy for what is possible. Pacing turns the speed of progress into a policy variable. The catch is that a paced lab's capability frontier can sit well above its observed frontier, so an actor who steals the weights could go faster.

## Variants

- **Unilateral pacing:** for example, Anthropic's six-week delay of its next frontier pretraining run, a 14-day wait before using a new model for capabilities research, and moving staff to safety ([[december-2026-ai-risk-update]]).
- **Industry-wide or government pacing:** coordinated agreements, compute oversight, and pause options on data-center workloads ([[what-if-automating-ai-triggers-intelligence]]).
- **Partial vs. full pause:** pausing only frontier training, or pausing all internal R&D to avoid an overhang of compute multipliers.

## Comparison

A pause stops progress outright. Pacing modulates the rate and keeps sub-frontier R&D and post-training going. Compared with compute governance ([[frontier-ai-compute-governance]]), pacing also targets *software* acceleration and how new models are used internally.

## Known limitations

- Unilateral pacing raises competitive and overhang risks.
- Under pacing, risk assessment needs a second, hard-to-measure counterfactual: the maximum achievable speed.
- Verification across firms is unsolved.

## Open problems

- How can maximum achievable acceleration be measured under a pacing regime?
- Which commitments are verifiable between competitors and between states?

## Relationship to foundations

## Realized by

## My understanding

The governance counterpart to the [[software-intelligence-explosion]]. If returns to AI-automated research exceed 1, pacing is one of the few levers that acts directly on the feedback loop itself.
