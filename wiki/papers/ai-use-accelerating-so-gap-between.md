---
title: "AI use is accelerating. So is the gap between companies."
slug: ai-use-accelerating-so-gap-between
arxiv: ""
venue: "OpenAI (Economic Research blog), December 15, 2026"
year: 2026
tags: [enterprise-ai, ai-adoption, agentic-ai, frontier-firms, ai-diffusion, organizational-ai, ai-economics]
importance: 3
date_added: 2026-12-19
source_type: pdf
s2_id: ""
tldr: "OpenAI enterprise telemetry shows agentic products rose to 76% of enterprise output tokens by November 2026 (from 3% a year earlier), while the gap in output tokens per active user between frontier (top-10%) and typical (median) ChatGPT Enterprise firms widened from 4.9× to 8.1× in six months, with OpenAI itself far ahead on computer use, plugins, skills and persistent agents."
contribution_type: [analysis, position]
datasets: ["ChatGPT Enterprise output-token telemetry by product, firm, industry and occupation (Sep 2025–Nov 2026)"]
code_url: ""
cited_by: []
---

## Problem & Context

Enterprise AI measurement through 2025 mostly tracked adoption breadth: active users, seats and survey-reported use. Several reports found that use was wide but returns were thin ([[genai-divide-state-ai-business-2025]]) and argued that value comes from redesigning processes rather than adding copilots ([[applied-ai-most-impactful-agentic-enterprise]]). OpenAI's earlier Codex study ([[shift-agentic-ai-evidence-codex]]) introduced output-token share as an intensity measure for agentic use and showed OpenAI-internal use far ahead of external organizations. This post extends that lens to the whole ChatGPT Enterprise base. It asks how fast agentic use spread across industries and occupations in 2026, and whether typical firms are catching up with the frontier or falling further behind.

## Key idea

Use **output tokens per active user** to rank ChatGPT Enterprise firms each month. *Frontier* firms are the top 10%; *typical* firms are the middle 10% (45th–55th percentile). Use **product type as a proxy for mode of use**: Codex, ChatGPT Work and Dots count as "using agents", and ChatGPT counts as "asking or chatting". The headline is that usage is rising everywhere, but the **frontier gap is widening** ([[frontier-firm-ai-usage-gap]]). OpenAI's own employees serve as a further frontier that previews 2027. The post closes with a five-step playbook for "agentic enterprises".

## Method

- Monthly output-token telemetry from ChatGPT Enterprise organizations, September 2025 to November 2026, split by product, industry and occupation. Other products (≈3.5% of tokens in November 2026) are excluded.
- Frontier/typical firm ranking by output tokens per active user, normalized to typical firms in September 2025 (=1×). The frontier-gap calculation was revised for "more reliable data" since the previous release.
- Regular-use rates of specific capabilities (browser/computer use, plugins, skills, persistent Dots agents) compared across OpenAI employees, frontier firms and typical firms.
- Customer vignettes: Asana, BNY, Amplitude.

## Experiment & Results

- **Agentic share.** Agentic products produced 76% of enterprise output tokens by end of November 2026, up from 38% six months earlier and 3% a year earlier (all Codex then). In November 2026 agentic products produced more than half of output tokens in every industry studied, from 62% (finance and insurance) to 82% (manufacturing). The occupational range was 43 percentage points, about twice the industry range. Computing, math and engineering lean agentic; nearly half of tokens in business, administrative and legal roles still come from ChatGPT.
- **Frontier gap.** Frontier firms produced 8.1× the output tokens per active user of typical firms in November 2026, up from 4.9× in May, so the gap widened by almost two-thirds. The post says this holds across industries, geographies and firm sizes. Against typical firms in September 2025, frontier firms are now at ≈20× (19.9×) and typical firms at ≈2.5×. Regular use of agents that navigate websites and operate software was 7× as common at frontier firms.
- **Capability-use ladder (OpenAI / frontier / typical).** Browser or computer use: >75% / 15% / 2%. Plugins: ≈90% / 23% / ≈6% (frontier is 4× typical). Skills: almost all / 42% / ≈14% (frontier is 3× typical). Most OpenAI employees also regularly use persistent Dots agents.
- **Vignettes (company-reported).** Asana used up to four parallel Codex agents to replace a legacy testing system in about two weeks rather than an expected five years. BNY's legal team cut contract-review time by 75% across more than 3,000 vendor agreements a year. Amplitude cut product-improvement cycles from about a month to one or two days using a persistent analysis agent.
- **Prescriptions for 2027.** Redesign work around agents. Deploy persistent agents. Equip agents as you would onboard a new employee (documented processes, connected tools). Help employees delegate and evaluate. Build in governance from the start: approval thresholds, accountability, a distinct identity per agent, least-privilege access, monitoring and intervention.

## Limitations

- Vendor-authored marketing and economic-research hybrid. It promotes OpenAI products and a sign-in benchmarking feature, and has no methods appendix.
- Output tokens are an intensity proxy, not a productivity or value measure. Product type is a coarse proxy for agentic versus conversational use.
- Covers only ChatGPT Enterprise customers. Firms using other vendors, or several, are invisible, so the "frontier gap" may partly reflect vendor concentration rather than overall AI intensity.
- Frontier and typical are defined by the outcome variable itself (tokens per user), so a widening gap partly measures dispersion in that same variable. The methodology was revised between releases.
- Customer vignettes are self-reported and unaudited. OpenAI-internal use is acknowledged to operate "under different constraints than most companies".

## Open questions

- Does the widening token-intensity gap translate into a widening productivity or profit gap between firms, or does it stay a gap in intermediate output?
- What drives frontier status: complementary organizational investments ([[firm-level-ai-complementarities]]), workforce composition, or leadership? Is the gap persistent at the firm level, or do firms churn in and out of the top decile?
- Why do business, administrative and legal occupations lag in agentic use: task structure, tool fit, or verification and liability constraints?

## My take

The post is useful as a dated data point rather than as analysis. Agentic products went from 3% to 76% of enterprise tokens in a year, and between-firm dispersion is *increasing* rather than converging. That fits the complementarity story (gains accrue to firms that reorganize) and the earlier depth–breadth findings. The capability ladder (OpenAI > frontier > typical on computer use, plugins and skills) is the most informative table: the gap is less about access to models than about **systematization** (skills, plugins, persistent agents; see [[systematization-agentic-work]]), which is organizational work. Read alongside Anthropic's same-day report [[evidence-scaling-agents-anthropic]], the AI developers themselves form a further frontier (teams of thousands of agents) far beyond even top-decile customers. The obvious caveats are vendor authorship, ranking firms on the outcome variable, and a single-vendor sample.

## Related

- [[frontier-firm-ai-usage-gap]]
- [[agentic-ai-delegated-production]]
- [[agentic-enterprise-operations]]
- [[systematization-agentic-work]]
- [[firm-level-ai-complementarities]]
- [[ai-adoption-depth-breadth-gap]]
- same_problem_as: [[shift-agentic-ai-evidence-codex]]
- same_problem_as: [[genai-divide-state-ai-business-2025]]
- same_problem_as: [[evidence-scaling-agents-anthropic]]
- [[applied-ai-most-impactful-agentic-enterprise]]

Authors: [[openai]] (institutional byline).
