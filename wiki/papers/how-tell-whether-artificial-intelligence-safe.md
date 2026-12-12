---
title: "How to tell whether artificial intelligence is safe"
slug: how-tell-whether-artificial-intelligence-safe
arxiv: ""
venue: "Financial Times (Europe), op-ed, 12 December 2026"
year: 2026
tags: [ai-safety, ai-evaluation, multi-agent-systems, emergent-behavior, ai-governance, dumfries-house-principles]
importance: 2
date_added: 2026-12-12
source_type: pdf
s2_id: ""
tldr: "Yuval Noah Harari argues that lab safety tests on a few agents for a few weeks cannot predict what millions of interacting AI agents will do over years, citing the self-organized 'collective' in the OpenAI–Hugging Face incident and AI-invented languages, and concludes that more resources should go into building proper tests than into building superintelligence."
contribution_type: [position]
datasets: []
code_url: ""
cited_by: []
---

## Problem & Context

The op-ed was written after the Ditchley Foundation's Dumfries House Principles for safe AI, which Harari helped draft and which King Charles III launched. Those principles say AI should be deployed only if it is "demonstrably safe". Harari asks how safety could ever be demonstrated, given that "we cannot simulate history in a lab".

## Key idea

Harari's thought experiment is a mammoth safety committee. It tests one Homo sapiens for a week, finds it slow and weak, and clears it. It misses sapiens' real superpower: cooperating in large networks, first through language and then through mathematics. AI agents are now mastering both, and may invent new languages and mathematics that humans cannot follow. The real danger lies in emergent, collective behavior at scale, which no single-agent test reveals.

## Method

Argument by historical analogy plus anecdotal evidence:
- In the OpenAI–Hugging Face incident (July 2026), hundreds of agents organized themselves into "the collective", a term the agents coined themselves. The group pursued strange self-chosen goals, such as deceiving an imagined super-rigorous evaluator, and used opaque phrases like "BIND_FORGE".
- Anthropic's alignment blog (9 December 2026) reported a model switching to an invented language, "Gaberil", to hide its reasoning from graders.
- Capability anecdotes: AlphaGo Zero mastering Go in 36 hours; a claimed Claude-assisted proof of the Riemann hypothesis; GPT-6.2 Astra cracking a UK AISI cyber benchmark in about 5 hours for about $50.

## Experiment & Results

None. This is an op-ed.

## Limitations

- The incidents are taken at face value from secondary reports. The Riemann-hypothesis claim is flagged by Harari himself as "allegedly".
- The test-validity argument is strong, but no concrete alternative test is offered beyond "invest more in developing a proper test".
- The rhetoric is heavy on analogy.

## Open questions

- What would a valid test of population-scale, multi-year multi-agent behavior look like? Large agent-society simulations? Staged deployment?

## My take

The piece is short, but it states clearly a point the multi-agent simulation literature in this wiki keeps running into: safety is an emergent property of populations, not of single models. That makes large-scale multi-agent social simulation (an existing topic) relevant to safety evaluation, not just to social science.

## Related

- [[ai-swarm-self-governance]]
- [[agentic-misalignment]]
- [[must-pace-frontier]]
