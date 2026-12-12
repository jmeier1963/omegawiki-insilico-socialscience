---
title: "Epistemic Opacity"
aliases: ["AI opacity", "black box problem", "essential epistemic opacity", "h-opacity", "w-opacity", "intransparency", "unsurveyability"]
tags: [epistemology-of-ai, opacity, interpretability, philosophy-of-science, deep-learning, computer-simulation]
maturity: active
definition: "The condition in which an epistemic agent lacks knowledge or understanding of epistemically relevant aspects of a computational process or system — its steps, its learned regularities, or its training — in a degree ranging from factual lack of access to impossibility in principle."
key_papers: [epistemology-artificial-intelligence, boge-two-dimensions-opacity-deep-learning, alvarado-explaining-epistemic-opacity, beisbart-opacity-computer-simulations, humphreys-philosophical-novelty-simulation, duede-deep-learning-opacity, duran-formanek-computational-reliabilism]
first_introduced: "2004"
date_updated: 2026-11-16
related_concepts: [computational-reliabilism, ai-mediated-scientific-understanding]
---

## Definition

Humphreys' explication: a process is epistemically opaque relative to a cognitive agent X at time t just in case X does not know at t all of the epistemically relevant elements of the process. The opacity is *essential* if that lack is unavoidable given human nature. Later work treats the notion as graded and relational — opaque for whom, at which level of description, to what degree — and extends it from the computational process to the training data and to what a model has learned.

## Intuition

One can print every weight of a neural network and still not be able to say what regularity of the world it exploits. The obstacle is not secrecy about single steps but the absence of a description at the level on which domain scientists reason: the model maps inputs into latent spaces whose features are unknown, represents features across many neurons, and reuses single neurons for unrelated features.

## Variants

- **Humphreys (2004, 2009)** — agent-relative lack of knowledge of relevant elements; essential when unavoidable for humans.
- **Durán & Formanek (2018)** — opacity as *unsurveyability*: the justification embodied in a computation cannot be checked step by step (continuous with Tymoczko on the four-colour proof).
- **Boge (2022)** — two dimensions: *h-opacity* (how the model computes) and *w-opacity* (what it has learned about the target). The second is the scientifically consequential one.
- **Alvarado** — agent-independent opacity arising from combinatorial complexity of high-dimensional learned representations.
- **Søgaard (2024)** — training opacity vs. inference opacity.
- **Beisbart (2021, 2026)** — graded, process-oriented explication; proposes classifying by (a) degree of difficulty of access, (b) type of access, (c) aspect of the system.
- **Burrell (2016)** — three sources: corporate secrecy, technical illiteracy, mismatch between ML mathematics and human reasoning. Only the third is intrinsic; the first two are contingent.

## Comparison

Distinct from [[asymmetric-understanding]], which describes a directional gap between an AI agent's model of a human and the human's model of the agent. Distinct from [[chain-of-thought-monitorability-erosion]], which concerns whether a model's stated reasoning tracks its actual computation: an unfaithful reasoning trace is a failed remedy for opacity, not opacity itself.

## Known limitations

- The concept is used for several different things at once (Lipton: interpretability "is not a monolithic concept"), so claims about "the" black-box problem often talk past each other.
- Human cognition and tacit knowledge are also opaque to their bearers; opacity alone therefore cannot disqualify a source of knowledge.
- Philosophical work concentrates on the mathematical-mismatch source and largely ignores commercial non-disclosure, which is growing for frontier models.

## Open problems

- A comprehensive classification of opacity's facets is still missing.
- Does opacity or link uncertainty limit understanding from ML models (Sullivan vs. Räz & Beisbart)?
- How does opacity interact with non-stationarity, when the opaque system is also silently updated?

## Relationship to foundations

Originates in [[humphreys-extending-ourselves]]. The demand it frustrates — intelligibility as a condition of understanding — is articulated in [[de-regt-understanding-scientific-understanding]]. The observation that knowledge can rest on processes the knower cannot articulate connects to [[collins-tacit-explicit-knowledge]].

## Realized by

## My understanding

The useful move is to stop asking whether a system "is a black box" and ask which aspect is inaccessible to whom and why. For the science-system question the relational reading has a consequence: formal verification and tool-assisted checking do not remove opacity, they relocate it to the checker — and commercial secrecy, the source philosophers set aside, is the one institutions could actually change.
