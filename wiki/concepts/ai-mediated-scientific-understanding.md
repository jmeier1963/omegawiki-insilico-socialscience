---
title: "AI-Mediated Scientific Understanding"
aliases: ["understanding with AI", "understanding from machine learning models", "link uncertainty", "objectual understanding", "explanatory understanding", "prediction without explanation", "two-step adaptive process"]
tags: [scientific-understanding, epistemology-of-ai, philosophy-of-science, opacity, explanation, prediction-vs-explanation]
maturity: active
definition: "The question of whether, and by what route, AI systems that predict without explaining can contribute to human scientific understanding — objectual (grasp of connections in a domain) or explanatory (grasp of why something is the case) — given that the models themselves are not intelligible to working scientists."
key_papers: [epistemology-artificial-intelligence, krenn-scientific-understanding-ai, sullivan-understanding-machine-learning-models, understanding-protein-folding-machine-learning-models, messeri-crockett-ai-illusions-understanding]
first_introduced: "2022"
date_updated: 2026-11-16
related_concepts: [epistemic-opacity, computational-reliabilism]
parent_topic: ai-driven-scientific-discovery
---

## Definition

Epistemologists distinguish *objectual* understanding (grasping logical, probabilistic, evidential and explanatory connections within a domain) from *explanatory* understanding (accepting a true explanation of why p and grasping it), both in degrees and both explicated through abilities such as inferring what would happen under modified assumptions. AI-mediated scientific understanding concerns which of these an opaque predictive system can help humans attain, and through which intermediate steps.

## Intuition

A model that predicts protein structures accurately has not thereby told anyone why proteins fold. But scientists who work with its predictions — varying inputs, integrating outputs into existing theory, forming and testing mechanistic hypotheses — can come to understand more than before. The understanding is produced in the interaction, not delivered by the model.

## Variants

- **Three roles** (Krenn et al. 2022) — AI as computational microscope, as resource of inspiration, and as agent of understanding.
- **Link uncertainty** (Sullivan 2022) — what limits understanding is not opacity but uncertainty about how the model relates to its target; contested by Räz & Beisbart (2022), who hold the notion of understanding too weak and note that link uncertainty and opacity are usually reduced together.
- **Two-step adaptive process** (Schuster 2026) — AlphaFold2 cannot supply actual explanations, yet its use has enhanced objectual and explanatory understanding via scientists' integration of predictions into theory.
- **Tool-based route** (SEP entry) — single input–output links are too specific to grasp; repeated, varied runs teach generalizable connections that no longer require the tool; Mill-style difference-making runs can yield causal explanations under homogeneity and faithfulness assumptions.
- **Illusions of understanding** (Messeri & Crockett 2024) — the pessimistic counterpart: AI tools can make scientists believe they understand more than they do.

## Comparison

Distinct from [[computational-reliabilism]], which concerns justified belief in results; one can be justified in believing an output without understanding the phenomenon. Presupposes but is not exhausted by [[epistemic-opacity]]: a transparent model with no established link to its target also fails to yield understanding.

## Known limitations

- The sense of understanding is not a reliable indicator of understanding (Trout), so self-reports from tool users are weak evidence.
- Case studies come from fields with mature theory and cheap experimental validation; generalization to other fields is untested.
- LLM answers to "why" questions look like explanations but need independent justification.

## Open problems

- Is the human integration step automatable, and would understanding survive its automation?
- What happens to a field's stock of understanding when predictions are good enough to be used directly?
- Can interpretability methods turn latent features into concepts scientists can work with?

## Relationship to foundations

Builds on the contextual theory of understanding in [[de-regt-understanding-scientific-understanding]], whose intelligibility criterion most ML models fail. The deductive-nomological background for explanation is [[hempel-aspects-scientific-explanation]].

## Realized by

## My understanding

The consistent finding across the optimistic and pessimistic literature is that understanding depends on human work done around the model. That makes the amount of understanding a field produces a function of how much of that work its incentives preserve — an institutional variable, not a property of the technology.
