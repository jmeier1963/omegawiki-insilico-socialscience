---
title: "Computational Reliabilism"
aliases: ["CR", "grounds for trust", "reliability indicators", "track-record justification"]
tags: [epistemology-of-ai, justification, reliabilism, computer-simulation, opacity, epistemic-trust]
maturity: active
definition: "The position that belief in the results of an epistemically opaque computational method is justified when the method is a reliable belief-forming process and the user has evidence of that reliability — from verification, validation, robustness analysis and expert knowledge — without needing transparency of the process itself."
key_papers: [duran-formanek-computational-reliabilism, epistemology-artificial-intelligence]
first_introduced: "2018"
date_updated: 2026-11-16
related_concepts: [epistemic-opacity, verification-bandwidth]
---

## Definition

Durán and Formanek's adaptation of process reliabilism to computer simulation. A user is justified in believing a simulation result if taking such results to be true is a reliable process, and — departing from standard reliabilism — if the user has evidence of that reliability. Four sources supply the evidence: verification (the code does what it is intended to do), validation (results match the target system), robustness (results are stable across runs and models), and expert knowledge.

## Intuition

Nobody surveys every step of a climate simulation, yet its results can be warranted. Justification attaches to the method's demonstrated reliability rather than to an inspection of its workings. Opacity and warrant are therefore compatible.

## Variants

- **Simulation CR** (Durán & Formanek 2018) — all four sources available; assumptions are human-supplied and can be checked.
- **Unmodified extension to ML** (Durán & Jongsma 2021) — applies the same scheme to medical ML.
- **Track-record justification for ANNs** (as reconstructed in the SEP entry) — verification in the simulation sense drops out because users do not know which assumptions the network makes; what remains is optimization against known truths plus held-out testing, i.e. an inductive inference that is "blind" to how results arise (Schubbach).

## Comparison

Related to [[verification-bandwidth]]: CR says what would justify reliance on opaque output; verification bandwidth says how much of that justificatory work humans can afford to perform. Opposed to demands for interpretability as a precondition of warranted use (see [[epistemic-opacity]]).

## Known limitations

- For learned models, the verification source is unavailable and validation carries almost the whole load.
- Track-record induction is guaranteed only for i.i.d. data; out-of-distribution application, the absence of natural-kind and explanation conditions, and adversarial examples weaken it.
- Presupposes a stable instrument: a record accumulated for one model version does not transfer to a silently updated successor.
- Presupposes experts whose judgment survives routine reliance on the tool.
- Delivers warranted belief, not understanding.

## Open problems

- What reliability evidence is adequate for general-purpose language models with no specified capability envelope?
- Can robustness analysis be performed on proprietary systems that users cannot vary?
- How should reliability be assessed for multi-agent systems where one model checks another from the same training distribution?

## Relationship to foundations

A response to the opacity diagnosed in [[humphreys-extending-ourselves]]. The severity requirement in [[mayo-statistical-inference-severe-testing]] sharpens the validation condition: a check counts only if it would probably have detected an error.

## Realized by

## My understanding

CR is the strongest reply to the claim that opaque AI cannot yield scientific knowledge, and it should be read as a catalogue of institutional requirements rather than as reassurance. Each of its four sources names something that has to be organized and paid for — and for commercial frontier models, three of the four are partly or wholly out of the user's hands.
