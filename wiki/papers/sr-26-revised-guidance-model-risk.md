---
title: "SR 26-2: Revised Guidance on Model Risk Management"
slug: sr-26-revised-guidance-model-risk
arxiv: ""
venue: "Federal Reserve Board, OCC & FDIC, SR Letter 26-2 (April 17, 2026)"
year: 2026
tags: [model-risk-management, effective-challenge, banking-regulation, risk-based-tailoring, generative-ai, ai-governance]
importance: 3
date_added: 2026-12-12
source_type: pdf
s2_id: ""
tldr: "The 2026 interagency guidance supersedes SR 11-7 and SR 21-8 with a risk-based, tailored model risk management framework (inherent risk × materiality from exposure and purpose), targets banks above $30B in assets, states that non-compliance draws no supervisory criticism, and explicitly excludes generative and agentic AI from scope."
contribution_type: [position]
datasets: []
code_url: ""
cited_by: []
---

## Problem & Context

Fifteen years of experience with SR 11-7 ([[sr-11-supervisory-guidance-model-risk]]) produced industry complaints of one-size-fits-all rigor, while modeling practice changed fundamentally, including machine learning and AI. SR 21-8 had added a separate statement for BSA/AML systems. The agencies wanted to clarify principles and cut the compliance burden.

## Key idea

Model risk management should be **risk-based and tailored**. Overall model risk is a model's **inherent risk** (assumptions, complexity, input quality, data constraints) in the context of its **materiality**, which combines **exposure** (a quantitative measure such as portfolio size) and **purpose** (regulatory or risk-management uses carry higher risk). Immaterial models may only need inventory and monitoring. Aggregate risk from shared assumptions, data or methods has to be assessed. "Effective challenge" is kept, defined by expertise, independence and organizational standing.

## Method

Interagency guidance:

- Narrows the definition of "model" to complex quantitative methods grounded in statistical, economic or financial theory. Spreadsheets and deterministic rule-based software are excluded.
- Covers development and use, validation, and governance, with rigor commensurate with materiality.
- Main applicability: banking organizations with more than $30B in total assets.
- **Generative and agentic AI are explicitly out of scope** (footnote 3) because they are "novel and rapidly evolving". The principles do apply to traditional models and to non-generative, non-agentic AI.
- Non-compliance "will not result in supervisory criticism". Action is still possible for unsafe or unsound practices.

## Experiment & Results

Not applicable (regulatory guidance). It supersedes SR 11-7 and SR 21-8.

## Limitations

- Leaves a governance gap exactly where AI risk is growing fastest (LLMs and agents), deferring to banks' general risk practices.
- The softer, non-enforceable framing may weaken effective challenge in practice.

## Open questions

- What will govern generative and agentic AI in banks: new guidance, or extensions of MRM principles?
- Does tailoring by materiality capture the systemic, correlated risk of many banks using the same foundation model?

## My take

The explicit exclusion of generative and agentic AI is the most telling detail. In 2026 the most mature model-governance regime available declared itself unequipped for the systems the rest of this wiki is about. It is a useful marker for the [[model-risk-management]] concept and for the gap between institutional verification capacity and AI capability.

## Related

- [[model-risk-management]]
- [[sr-11-supervisory-guidance-model-risk]]
- [[iia-three-lines-model-update-three]]
