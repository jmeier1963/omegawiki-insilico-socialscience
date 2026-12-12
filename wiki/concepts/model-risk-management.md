---
title: "Model Risk Management"
aliases: ["MRM", "model risk", "effective challenge", "model validation", "model governance"]
tags: [model-risk-management, governance, banking-regulation, model-validation, ai-governance, verification]
maturity: stable
definition: "The governance discipline for managing the risk of adverse consequences from decisions based on incorrect or misused model outputs, through sound development, independent validation with effective challenge, and board-level governance, tailored to a model's inherent risk and materiality."
key_papers: [sr-11-supervisory-guidance-model-risk, sr-26-revised-guidance-model-risk]
first_introduced: "2011"
date_updated: 2026-12-12
related_concepts: [three-lines-model, agency-costs, verification-bandwidth]
---

## Definition

Model risk is the potential for adverse consequences from decisions based on model outputs. It arises from fundamental model errors or from misapplying a model. Model risk management (MRM) controls it through the model lifecycle: development and testing, independent validation (conceptual soundness, ongoing monitoring, outcomes analysis), and governance (inventory, roles, policies, audit).

## Intuition

Models are simplified pictures of reality and will be wrong in some regimes. The safeguard is not a perfect model but an institutional structure in which competent, independent people with enough organizational standing can challenge it and force change: **effective challenge**.

## Variants

- **SR 11-7 (2011):** comprehensive, uniform expectations; separates developers, validators and auditors ([[sr-11-supervisory-guidance-model-risk]]).
- **SR 26-2 (2026):** risk-based tailoring by inherent risk × materiality (exposure, purpose); attention to aggregate risk; generative and agentic AI explicitly excluded ([[sr-26-revised-guidance-model-risk]]).
- **AI/ML model governance:** extensions to opaque or adaptive models (bias, drift, explainability) in industry practice and AI-risk frameworks.

## Comparison

MRM is model-level assurance. The [[three-lines-model]] is the organization-level role structure it sits within: developers and users in the first line, MRM and validation in the second, internal audit in the third.

## Known limitations

- Designed for static statistical models.
- Effective challenge assumes validators can understand the model, which frontier LLMs and agents strain.
- Can decay into box-ticking compliance.

## Open problems

- How should effective challenge and outcomes analysis work for generative and agentic AI?
- How should correlated risk from shared foundation models across institutions be assessed?

## Relationship to foundations

## Realized by

## My understanding

The most mature institutional template for "verifying the verifier" in quantitative decision-making, and a natural reference point for AI evaluation regimes and for the verification bottleneck in AI-produced work ([[verification-bandwidth]]).
