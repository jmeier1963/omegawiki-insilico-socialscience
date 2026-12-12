---
title: "AI Know Your Customer"
aliases: ["KYC for AI", "compute KYC", "know your customer for frontier AI", "risk-based KYC along the AI value chain"]
tags: [ai-governance, misuse-prevention, compute-governance, ai-safety]
maturity: emerging
definition: "Risk-based identity and beneficial-ownership verification, monitoring and record-keeping applied at multiple points of the AI value chain — compute providers, model developers, platforms, deployers — to identify who obtains frontier-scale compute or elevated access to high-risk capabilities and to detect compromise, evasion or misuse."
key_papers: [ai-safety-wait]
first_introduced: "2026"
date_updated: 2026-12-12
related_concepts: [frontier-ai-compute-governance]
---

## Definition

Know-Your-Customer measures, adapted from anti-money-laundering practice, for AI. Access to frontier compute or to high-risk capabilities depends on verifying the customer and the ultimate controller, with ongoing monitoring.

## Intuition

No single actor sees every risk. Compute providers see training-scale use, platforms see agent activity, and deployers see end use. Activating each point of control gives layered coverage against misuse.

## Variants

- KYC at the compute layer.
- KYC for elevated model or capability access.
- An international common KYC baseline with shared triggers for enhanced due diligence ([[ai-safety-wait]]).

## Comparison

Complements compute thresholds ([[frontier-ai-compute-governance]]): thresholds decide what is regulated, KYC decides who gets access.

## Known limitations

- Privacy costs.
- Evasion through shell entities and inconsistent jurisdictions.
- Favors large incumbent providers.

## Open problems

- Cross-border interoperability without a global registry.

## Relationship to foundations

## Realized by

## My understanding

The misuse-prevention counterpart to pacing. It governs access, not capability.
