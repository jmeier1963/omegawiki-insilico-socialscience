---
title: "SR 11-7: Supervisory Guidance on Model Risk Management"
slug: sr-11-supervisory-guidance-model-risk
arxiv: ""
venue: "Board of Governors of the Federal Reserve System & OCC, SR Letter 11-7 (April 4, 2011)"
year: 2011
tags: [model-risk-management, model-validation, effective-challenge, banking-regulation, governance, ai-governance]
importance: 4
date_added: 2026-12-12
source_type: pdf
s2_id: ""
tldr: "The Fed/OCC's foundational supervisory guidance defines model risk as the adverse consequences of decisions based on incorrect or misused model outputs, and prescribes sound development, independent validation and 'effective challenge', and board-level governance as the pillars of model risk management."
contribution_type: [position]
datasets: []
code_url: ""
cited_by: [sr-26-revised-guidance-model-risk]
---

## Problem & Context

After the financial crisis, banks relied heavily on quantitative models for underwriting, valuation, risk measurement, capital adequacy and more, often with growing scope (enterprise-wide risk) and under the Basel capital rules. Model failures and misuse caused losses, but supervisors lacked a unified expectation for how banks should control models as a source of risk.

## Key idea

A **model** is a quantitative method that applies statistical, economic, financial or mathematical theories to turn inputs into quantitative estimates. **Model risk** comes from (1) fundamental errors in a model and (2) using a model incorrectly or inappropriately. It cannot be eliminated, only managed, and the core principle is **effective challenge**: critical analysis by objective, informed parties with the competence, influence and incentives to force change.

## Method

Supervisory guidance in seven sections:

1. **Model development, implementation and use:** clear purpose, sound theory, data quality, testing, documentation.
2. **Model validation:** independent of development. Its core elements are evaluating conceptual soundness, ongoing monitoring (process verification, benchmarking) and outcomes analysis (back-testing). It is risk-based and applies to vendor models too.
3. **Governance, policies and controls:**
   - Board and senior-management oversight.
   - A firm-wide model inventory.
   - Clearly defined roles for model owners, developers, users, validators and internal audit.
   - Documentation, plus internal audit of the whole framework.

## Experiment & Results

Not applicable (regulatory guidance). Its practical impact was that it became the global de facto standard for model risk management (MRM) in banking for 15 years, and it is widely used as a template for governing ML and AI systems.

## Limitations

- Written for traditional statistical models; it says little about adaptive, opaque or ML models.
- Risks becoming compliance-heavy in practice, with uniform rigor rather than a tailored approach.
- Superseded in 2026 by [[sr-26-revised-guidance-model-risk]].

## Open questions

- Can effective challenge work when the model is a frontier LLM or agent whose behavior even its developers cannot fully characterize?

## My take

SR 11-7's separation of developer, validator and auditor, together with "effective challenge", is the main institutional precedent for independent AI evaluation and verification regimes. It fits the [[three-lines-model]] and offers a concrete answer to the principal-agent problem of overseeing quantitative experts ([[agency-costs]]).

## Related

- [[model-risk-management]]
- [[sr-26-revised-guidance-model-risk]]
- [[iia-three-lines-model-update-three]]
- [[three-lines-model]]
