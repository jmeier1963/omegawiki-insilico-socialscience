---
title: "Working with AI"
slug: working-ai
arxiv: ""
venue: "Anthropic Economic Research report, 23 November 2026"
year: 2026
tags: [ai-adoption, organizational-change, enterprise-ai, labor-market, coding-agents, qualitative-research, offshoring]
importance: 4
date_added: 2026-12-12
source_type: pdf
s2_id: ""
tldr: "Based on 66 interviews at 58 Anthropic enterprise customers, Wilmers, Massenkoff and McCrory find that AI mostly creates value by raising output rather than cutting costs, that AI-driven domestic layoffs are rare but most firms hire less and cut (especially offshore) contractors, and that the highest-value deployments require substantial reorganization of roles and processes, which neither top-down automation nor bottom-up experimentation delivers alone."
contribution_type: [analysis]
datasets: []
code_url: ""
cited_by: []
---

## Problem & Context

LLM use has exploded across the economy, but little is known about *how* organizations reshape around it. The report asks:
- Where does AI create value?
- What happens to employment?
- What are the bottlenecks?
- How should firms reorganize human expertise around models whose capabilities keep improving?

It complements Anthropic's quantitative Economic Index work and its internal study [[how-employment-changing-anthropic]].

## Key idea

Three law firms show three paths:
1. **Automating a workflow.** Mailroom PDF filing was reduced to two API calls. This is efficient but risks displacing clerks.
2. **Bottom-up adoption with bottlenecks.** Hallucinated UI elements, em-dash-filled letters, and power users flooding colleagues with AI prose blunted the gains.
3. **Reorganization.** IT shifted to building secure infrastructure; junior lawyers co-edit AI first drafts with seniors to keep their skills.

The highest-value AI applications are those that involve meaningful organizational change.

## Method

- **Data:** 66 face-to-face, anonymized interviews at 58 US companies, all Anthropic customers, ranging from AI-native startups to century-old firms (law, dentistry, structural engineering, hedge funds, trucking, publishing). The sample is purposive, not representative.
- **Coding:** about 300 AI applications (one use case at one company) were coded with an automated reviewer for self-reported value (none or negative, convenience, measurable savings, large economic effect) and for depth of organizational change (0–100).
- **Software:** 100 pieces of AI-written software were categorized.

## Experiment & Results

- **Software built:** 80% of the 100 programs automated previously manual work; 20% replaced existing, often vendor-bought, software.
- **Value vs. change:** light-touch uses such as ad hoc analysis and slide decks are rated low-value. Higher-value deployments need process changes (AI review of every commit) or role changes (a marketing manager editing skill.md brand guidelines instead of designing documents).
- **Type of value:** most applications raise *output* rather than cut costs. About half of these accelerate existing work; the other half improve quality or create new products, such as up-front cost estimates for patients or an after-hours AI answering service. About one-tenth of the value is captured by employees as more enjoyable work or less work ("some of them are working basically half days").
- **Employment:** very few AI-driven domestic layoffs. Some firms hire more, but most hire less. Many cut contractors, especially offshore ones, which may be an early warning for the international business-services industry.
- **Bottlenecks:** experts resisting AI, and tasks AI does not speed up. As coding accelerates, code review, sales and strategy become the binding constraints.
- **Top-down automation** breeds job insecurity, fear of surveillance and resistance from the experts needed to build durable workflows. Firing non-adopters was reported. **Bottom-up adoption** gives uneven uptake and single-task implementations.
- **Reorganizing firms** broaden roles so individuals own whole workflows, redeploy staff to bottleneck tasks, build infrastructure for non-developer coding, open broad access to business data, and design for *future* model capability rather than today's.

## Limitations

- The sample is Anthropic customers, selected for range rather than representativeness. A vendor studying its own customers has an obvious positive-selection risk.
- Value ratings are qualitative self-reports, not A/B tests.
- An LLM did the coding, which has unclear reliability.
- The data are cross-sectional and cannot separate the effects of reorganization from those of selection.

## Open questions

- Does the offshore-contractor reduction show up in trade or employment data for business-services exporters?
- Can the value-vs-reorganization relationship be confirmed quantitatively with firm-level panel data?
- How should the human expertise pipeline be preserved when AI writes first drafts? The co-editing model at the third law firm is one answer.

## My take

This is a qualitative bridge between task-level productivity studies and firm-level complementarity theory. It is solid field evidence for [[firm-level-ai-complementarities]]: value comes from reorganization, not tool adoption. The bottleneck shifting from coding to review and strategy echoes [[verification-bandwidth]]. The finding that layoffs are rare but hiring and contractor use fall is consistent with the minimal-AGI regime in [[economics-intelligence-how-when-does-agi]], where wage and hiring effects come before restructuring.

## Related

- [[firm-level-ai-complementarities]]
- [[automation-augmentation-employment-divide]]
- [[how-employment-changing-anthropic]]
- [[genai-divide-state-ai-business-2025]]
- [[maxim-massenkoff]]
