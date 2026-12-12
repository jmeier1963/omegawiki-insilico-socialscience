---
title: "Epistemology of Artificial Intelligence"
slug: epistemology-artificial-intelligence
arxiv: ""
venue: "Stanford Encyclopedia of Philosophy"
year: 2026
tags: [epistemology-of-ai, opacity, interpretability, justification, computational-reliabilism, epistemic-trust, scientific-understanding, philosophy-of-science, extended-mind]
importance: 4
date_added: 2026-11-16
source_type: pdf
s2_id: ""
tldr: "First SEP entry on the epistemology of AI: surveys how AI figures both as an opaque object of knowledge and as a tool or part of the epistemic subject, and what justifies belief, trust and understanding based on AI outputs."
contribution_type: [survey]
datasets: []
keywords: [epistemic opacity, interpretability, explainability, justification, testimony, instruments, computational reliabilism, induction, epistemic trust, epistemic authority, objectual understanding, explanatory understanding, epistemic subject, deskilling]
domain: "Philosophy"
code_url: ""
cited_by: []
---

## Problem & Context

AI is increasingly used to obtain knowledge and understanding — AlphaFold 2's 200 million structure predictions, medical classifiers, AlphaGeometry, Deep Think's IMO gold, and OpenAI's disputed 2026 claim that 10,000 agents proved Navier–Stokes blow-up. [[claus-beisbart]] (Bern) asks the question these successes leave open: are humans justified in basing beliefs on AI outputs, and can AI yield understanding? The entry (first published 16 October 2026) notes that the epistemology of AI "has yet to become an established philosophical field"; prior work was scattered across epistemology, philosophy of science and philosophy of mind, and the "philosophy of AI" had focused on whether machines have mental states. The entry is the first systematic codification.

## Key idea

AI has a **two-fold role**. It is an *object* of knowledge and understanding (which its opacity frustrates), and it stands on the side of the *epistemic subject* — as a support, a part, or possibly a subject of its own. The entry covers symbolic and connectionist AI and treats computer simulation as pre-programmed AI, which gives it a contrast class: for simulations, justification is well understood; for learned models it is not.

## Method

Survey and systematization of the philosophical literature, organized by five questions on opacity (Q1 aspects, Q2 sources, Q3 value of interpretability, Q4 routes, Q5 expectations), then justification of AI results, trust, understanding, and the epistemic subject.

## Experiment & Results

No empirical component. The main systematic results:

- **Opacity is graded and multi-dimensional.** A classification should separate (a) degrees of difficulty of epistemic access (in principle / in practice / mere difficulty / factual lack), (b) types of access (knowledge vs. understanding-constituting abilities), and (c) aspects of the system (training vs. inference; what vs. how, after Boge). Burrell's three forms — corporate secrecy, technical illiteracy, mismatch between ML mathematics and human reasoning — are noted; philosophy has focused on the third. Humphreys-style definitions miss training data and the lack of informative higher-level descriptions of latent features.
- **Value of interpretability is contested.** Krishnan denies a significant black-box problem; Sullivan locates the limit on understanding in *link uncertainty* rather than opacity; Räz & Beisbart object. Medicine is the test case (London: accuracy over explainability; counter-arguments from patient-centred care and outcomes).
- **Testimony does not fit; instruments fit only partly.** Many authors hold that AI does not know, believe or assert, so models of testimonial knowledge do not apply. The instrument model is more plausible but the epistemology of instruments is itself underdeveloped.
- **Justification shifts from verification to track record.** Simulation results are justified despite opacity (computational reliabilism: verification, validation, robustness, expert knowledge). For ANNs, users do not know which assumptions the model makes, so verification in the simulation sense drops out; justification rests on optimization against known truths plus held-out testing — an inductive inference that is "blind" (Schubbach) because it does not rely on an explanation of how results arise. Statistical learning theory covers the i.i.d. case; out-of-distribution use, missing natural-kind and explanation conditions, and adversarial examples mark the limits.
- **Epistemic trust in the full sense is not applicable.** On Hardwig's account epistemic trust involves reliance on character and willingness to tell the truth; AI lacks both, so one can *rely* on AI without trusting it. The intentions of those who built, trained or prompted a model bear on its trustworthiness. AI approaches but does not reach the status of epistemic authority (Zagzebski's preemption).
- **Understanding requires human work.** AI tools can establish connections and so aid objectual understanding, but single input–output links are too specific; generalizable understanding comes from repeated, varied use and no longer needs the tool afterwards. Explanatory understanding via ML needs interpretability or Mill-style difference-making runs. LLM answers to "why" questions need independent justification.
- **The epistemic subject is ambiguous.** Unaided human or coupled human–AI system (extended mind)? The choice has normative weight: deskilling worries presuppose that humans should be able to do certain things unaided.
- **Epistemology and ethics of AI interlock** through inductive risk and error-weighting (Rudner), without one having methodological priority.

## Limitations

- A survey: it maps positions and rarely adjudicates.
- Largely individualist — single user, single output; interactive and agentic use is flagged as "still developing" and deferred.
- Institutional questions (ownership of models, non-stationarity of commercial systems, effects on peer review and authorship) are outside its scope; commercial secrecy appears only as one of Burrell's three forms.
- Read here from a browser PDF print of the entry, not from a structured source.

## Open questions

- What justifies reliance on track record when the instrument is silently updated, so that yesterday's record belongs to a different system?
- Does induction over past performance carry any weight at the research frontier, which is out-of-distribution by definition?
- If understanding depends on a human integration step, what happens when that step is optimized away?
- How should trust be analysed for systems of interacting agents doing complex epistemic work?

## My take

The entry is the best available conceptual scaffold for the "Verstehen oder Funktionieren" question and should be the default reference for opacity, justification and trust vocabulary in this wiki. Its most useful move is the contrast between simulation and learned models: computational reliabilism works for the former because humans put the assumptions in. Its blind spot is institutional. Three of its findings become system-level problems once one leaves the single-user setting: track-record justification presupposes a stable instrument; trust is redirected to model owners over whom science has no sanctioning power; and the coupled subject includes a part owned and changeable by a third party. Used as the basis of chapter 2 of `outputs/epistemische-daemmerung-ausarbeitung`.

## Related

- [[boge-two-dimensions-opacity-deep-learning]]
- [[duran-formanek-computational-reliabilism]]
- [[beisbart-opacity-computer-simulations]]
- [[humphreys-philosophical-novelty-simulation]]
- [[duede-deep-learning-opacity]]
- [[sullivan-understanding-machine-learning-models]]
- [[krenn-scientific-understanding-ai]]
- [[messeri-crockett-ai-illusions-understanding]]
- [[jumper-alphafold-protein-structure]]
- [[extended-mind]]
- [[understanding-protein-folding-machine-learning-models]]
- [[humphreys-extending-ourselves]]
- [[de-regt-understanding-scientific-understanding]]
- [[collins-tacit-explicit-knowledge]]
- [[epistemic-opacity]]
- [[computational-reliabilism]]
- [[ai-mediated-scientific-understanding]]
- [[extended-mind-active-externalism]]
- [[automation-induced-deskilling]]
- [[ai-driven-scientific-discovery]]
