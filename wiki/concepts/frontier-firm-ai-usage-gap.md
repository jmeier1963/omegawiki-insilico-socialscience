---
title: "Frontier-Firm AI Usage Gap"
aliases: ["frontier gap", "frontier vs typical firms", "enterprise AI intensity divergence", "between-firm AI usage dispersion"]
tags: [enterprise-ai, ai-adoption, ai-diffusion, frontier-firms, organizational-ai, ai-economics]
maturity: emerging
definition: "The ratio of AI usage intensity (e.g. output tokens per active user) between top-decile 'frontier' firms and median 'typical' firms, and the observation that this ratio widened during 2026 even as usage grew everywhere."
key_papers: [ai-use-accelerating-so-gap-between]
first_introduced: "AI use is accelerating. So is the gap between companies. (OpenAI, 2026)"
date_updated: 2026-12-19
related_concepts: [ai-adoption-depth-breadth-gap, firm-level-ai-complementarities, genai-divide-enterprise-learning-gap, systematization-agentic-work, agentic-enterprise-operations]
parent_topic: ""
---

## Definition

Rank firms each period by an intensity measure of AI use, such as output tokens per active user. The frontier-firm gap is the ratio between the top-decile (frontier) and median (typical) firms. The concept carries an empirical claim with it: in 2026 the gap **widened** rather than closed. In OpenAI's ChatGPT Enterprise data it went from 4.9× (May) to 8.1× (November 2026), while typical firms themselves more than doubled their usage.

## Intuition

A general-purpose technology diffuses unevenly. Firms that make complementary investments, such as redesigned workflows, codified skills, connected tools and persistent agents, see compounding returns and push their intensity much faster than firms that bolt AI onto unchanged processes. Rising averages can therefore hide growing dispersion. The capability-use ladder makes this concrete: computer use at >75% of OpenAI staff, 15% at frontier firms and 2% at typical firms. The gap is in how organizations use the same models, not in which models they can access.

## Variants

- **Intensity gap**: tokens per active user, frontier versus typical firm.
- **Capability-use gap**: regular-use rates of agentic features (computer use, plugins, skills, persistent agents).
- **Developer-internal frontier**: AI developers' own workforces (OpenAI employees; Anthropic's fleet of tens of thousands of agents) as a further frontier beyond even top-decile customers.

## Comparison

- vs. [[ai-adoption-depth-breadth-gap]]: that gap is *within* adopters, between breadth across occupations and depth of task coverage. The frontier-firm gap is *between* firms in intensity.
- vs. [[genai-divide-enterprise-learning-gap]]: the GenAI divide concerns P&L returns and systems that do not learn. The frontier gap measures usage intensity, which may or may not convert into returns.
- Mechanistically tied to [[firm-level-ai-complementarities]] and [[systematization-agentic-work]].

## Known limitations

- Defined by the outcome variable itself, so it partly measures dispersion in token use rather than in value.
- Observed through a single vendor's customer base and sensitive to methodology changes.
- Token intensity is not productivity.

## Open problems

- Does the usage gap map onto productivity, profit or market-share gaps?
- Is frontier status persistent at the firm level, and what predicts entry into the frontier?
- Does the gap eventually close as tooling becomes standardized, as in classic S-curve diffusion, or keep widening?

## Relationship to foundations

General-purpose-technology diffusion and productivity-dispersion literature (frontier versus laggard firms; complementary intangible investment).

## Realized by

(No method page yet.)

## My understanding

A good organizing label for a pattern several enterprise reports hint at. Its real test is whether it shows up in outcomes and not only in token counts.

## Key papers

- [[ai-use-accelerating-so-gap-between]]: OpenAI ChatGPT Enterprise data; the gap widens from 4.9× to 8.1× between May and November 2026.
