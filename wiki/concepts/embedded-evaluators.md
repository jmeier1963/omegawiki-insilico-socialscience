---
title: "Embedded Evaluators"
aliases: ["embedded third-party evaluators", "employee-like evaluator access", "embedded external reviewers", "AI lab supervisors"]
tags: [ai-governance, ai-safety, third-party-evaluation, auditing, transparency]
maturity: emerging
definition: "Independent third-party evaluators given ongoing, roughly employee-like access to a frontier AI developer (desks, tools, permissions, staff) so they can verify safety practices, report incidents and assess training pipelines, with the right to publish findings without editorial control."
key_papers: [must-pace-frontier, must-pace-frontier-part]
first_introduced: "2026"
date_updated: 2026-12-12
related_concepts: [frontier-pacing, rsi-speed-limit, frontier-ai-compute-governance]
---

## Definition

An evaluation team from outside the AI company (e.g. METR, or a licensed government body) that works inside it on a continuing basis. Unlike pre-release model testing, it assesses processes as well as models: training pipelines, RL environment hygiene, monitoring, security and adherence to commitments. Its contract protects its right to publish.

## Intuition

Pacing commitments are full of judgement calls about the letter versus the spirit of a rule. They can only be verified by someone who sees the nuts and bolts. The model is bank supervision, where regulators are embedded alongside employees.

## Variants

- **Voluntary and unilateral:** Anthropic's 2026 commitment ([[must-pace-frontier]]).
- **Legally mandated:** evaluators from government or from licensed private organizations ([[must-pace-frontier-part]]).

## Comparison

External pre-deployment testing (UK AISI, CAISSI) evaluates artifacts at a point in time. Embedded evaluators evaluate an organization continuously. System cards are self-reports, whereas embedded evaluators remove the lab's control over what gets disclosed.

## Known limitations

- Risk of capture: the evaluators are housed by the lab and become socialized to it.
- Redaction rights for security, privilege, commercial and third-party data can hollow out disclosure.
- Few organizations have the capacity to do this.

## Open problems

- How to fund and accredit evaluators independently.
- How to scale to every frontier lab and to labs in other jurisdictions.

## Relationship to foundations

## Realized by

## My understanding

The verification layer that every other pacing mechanism depends on. Without it, commitments such as [[rsi-speed-limit]] cannot be checked.
