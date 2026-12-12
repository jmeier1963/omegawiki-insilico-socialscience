---
title: "RSI Speed Limit"
aliases: ["RSI waiting period", "recursive self-improvement speed limit", "control rod on AI automation loop", "graduated boundaries for autonomous AI R&D", "weak vs strong recursion"]
tags: [recursive-self-improvement, ai-governance, frontier-pacing, ai-rnd-automation, ai-safety]
maturity: emerging
definition: "A rule that limits how fast AI may improve AI, typically a mandatory waiting period (proposed 60–90 days, piloted at 14 days by Anthropic) before a newly trained frontier-advancing model may be used for capabilities research on future models, with narrow exceptions for safety work."
key_papers: [must-pace-frontier-part, ai-safety-wait, quickly-there-no-time]
first_introduced: "2026"
date_updated: 2026-12-12
related_concepts: [software-intelligence-explosion, frontier-pacing, embedded-evaluators]
---

## Definition

A speed limit treats recursive self-improvement (RSI) as a spectrum and caps its tightest form. The tightest form is "full RSI", where each model immediately and autonomously builds its successor. The cap works by inserting time, human study and safety testing between generations.

## Intuition

The waiting period acts as a "control rod": it lengthens the cycle time of the automation feedback loop. Even a short delay breaks the tightest loop and lets humans study each model before it contributes to the next.

## Variants

- **Fixed waiting period:** 60–90 days, extendable by an agency; Anthropic piloted 14 days ([[must-pace-frontier-part]], [[december-2026-ai-risk-update]]).
- **Graduated autonomy boundaries:** limits tighten as AI R&D becomes more autonomous ([[ai-safety-wait]]).
- **International treaty cap:** an RSI rate limit modelled on the SALT treaties ([[must-pace-frontier]]).
- **Conceptual split:** Dean Ball's weak recursion (normal technology) versus strong recursion (autonomous successor-building), debated in [[quickly-there-no-time]].

## Comparison

Compute limits constrain inputs. A speed limit constrains *how* new models are used internally. It is a specific instrument within [[frontier-pacing]].

## Known limitations

- The boundary between safety use and capabilities use is blurry and can be gamed.
- Smaller-scale R&D continues during the wait and can build up overhangs.
- Hard to verify without [[embedded-evaluators]].

## Open problems

- The right length of the wait as AI R&D automation grows.
- Whether a speed limit is verifiable between rival states.

## Relationship to foundations

## Realized by

## My understanding

The first proposal to regulate the [[software-intelligence-explosion]] as a *rate* parameter rather than a yes/no event.
