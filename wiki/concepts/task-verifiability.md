---
title: "Task Verifiability"
aliases: ["verifiable vs unverifiable tasks", "verifiability spectrum", "RL reward verifiability", "hard-to-verify tasks"]
tags: [reinforcement-learning, ai-progress, generalization, ai-timelines]
maturity: emerging
definition: "How cheaply, quickly and accurately success on a task can be checked — which governs the cost of reinforcement-learning signal — treated as a continuous spectrum that delays, rather than caps, AI progress on fuzzy tasks."
key_papers: [unverifiable-tasks-won-stop-ai-progress]
first_introduced: "2026"
date_updated: 2026-12-12
related_concepts: [verification-bandwidth, agent-autonomous-task-horizon, software-intelligence-explosion]
---

## Definition

A task is more verifiable the cheaper, faster and more accurate the feedback on success: proofs and unit tests at one end, novels and research taste at the other. Because RL needs reward signals, verifiability sets the compute cost of improving on a task.

## Intuition

Todd's phrase: fuzzy tasks progress at "a similar speed, but along a longer road". A novel costs about 100× the grading compute of an essay, but effective training compute grows about 10× a year. On top of that, models generalize reasoning habits from verifiable tasks to fuzzy ones.

## Variants

- The binary "verifiable-only progress" view, the skeptic position.
- The spectrum view with lag ([[unverifiable-tasks-won-stop-ai-progress]]).
- The view that AI R&D itself is verifiable, which feeds RSI ([[avalanche-hit-math-coming-ai-development]]).

## Comparison

[[verification-bandwidth]] is about the human cost of checking AI output. Task verifiability is about the cost of training signal. The two are related but answer different questions.

## Known limitations

- Hard to operationalize consistently.
- Tasks that resist benchmarking are missing from the evidence, a selection effect.

## Open problems

- Is problem selection (choosing research questions) a true exception?
- Does reward hacking grow as verifiability falls?

## Relationship to foundations

## Realized by

## My understanding

A key crux in timeline debates. If verifiability is only a lag, the "measurability gap" slows AI progress but does not stop it.
