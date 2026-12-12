---
title: "\"Unverifiable\" tasks won't stop AI progress"
slug: unverifiable-tasks-won-stop-ai-progress
arxiv: ""
venue: "Essay, benjamintodd.org, 7 December 2026"
year: 2026
tags: [ai-progress, verifiability, reinforcement-learning, generalization, ai-timelines, research-taste, time-horizon]
importance: 3
date_added: 2026-12-12
source_type: pdf
s2_id: ""
tldr: "Benjamin Todd argues that verifiability is a spectrum, not a binary. Most task types improve with 2–5-month doubling times, the easiest to verify with 1–2 months and the hardest with perhaps 3–10 months. Models generalize from verifiable to fuzzy skills, and discovering more efficient learning algorithms is itself verifiable, so hard-to-verify tasks are unlikely to bottleneck progress for long."
contribution_type: [analysis, position]
datasets: [LMCA, Harvey LAB, Text Arena, DesignArena, METR TH2, Remote Labor Index, Vending-Bench]
code_url: ""
cited_by: []
---

## Problem & Context

The most common argument against imminent superintelligence is that AI improves only at *verifiable* tasks such as math and code, where answers can be checked cheaply. Real-world deployment and R&D would then stay bottlenecked by fuzzy skills: judgment, taste, strategy and creativity. Todd argues that this mixes up being worse at something with not improving at it.

## Key idea

1. **Rapid progress everywhere that is measured:**
   - Redwood's LMCA conceptual-reasoning benchmark is on track to reach expert parity in early 2028.
   - A research-taste benchmark has shown about a 3-month doubling since October 2025.
   - Harvey LAB legal agentic tasks went from 0% in March 2026 to about 16% in November.
   - AI-generated books now earn about 10% of book revenue.
   - Models crush older ones on a Blood on the Clocktower social-deception benchmark.
   - AI has made discoveries in history.
2. **Verifiability and speed of improvement are only weakly correlated.** METR found messier tasks are harder but improving equally fast. In METR's TH2 benchmark, more-verifiable tasks double every 1.6 months against 2.8 for TH1.1. An Upwork-based benchmark of 10–30-hour remote-work tasks doubles about every 3 months.
3. **No task is truly "unverifiable".** Verifiability sets the cost of the RL signal. A novel takes about 100× longer to grade than an essay, but effective training compute grows about 10× a year, so the same techniques reach fuzzier tasks with a lag: "a similar speed, but along a longer road". Labs are also not even trying on most of these tasks, because automating AI research is the bigger prize.
4. **Generalization.** Reasoning habits learned from math and code RL transfer to other domains: o1 improved on law, and recent models can drive cars without real-world training. Benchmark scores are highly correlated across unrelated tasks.
5. **RSI unlocks the rest.** Continual and efficient learning is the most plausible bottleneck. But reducing pretraining loss is verifiable, so AI-accelerated algorithm research could compress 5 years of progress into under 6 months, and data constraints look surmountable.

## Method

An essay synthesizing benchmark trends and anecdotes. Todd summarizes the picture in three tiers:
- Most tasks: 2–5-month doublings.
- Easiest to verify: 1–2 months. Math time horizons double about every 1–2 months.
- Hardest to verify: 3–10 months.

## Experiment & Results

Secondary data only. The rare cases without measured improvement are Anthropic's TASTE benchmark and a social-science benchmark for picking research questions. Todd reads these as floor effects: performance is still near zero, so no trend shows yet. Real-world impact is a lagging, threshold-shaped indicator. Going from 50% to 90% to 99% task coverage of a job multiplies a worker's productivity about 2×, then 10×, then approaches full autonomy, because the human share is the bottleneck.

## Limitations

- Many benchmarks cited are lab-internal or proprietary, so the trends cannot be independently checked.
- "Verifiability" is never operationalized consistently across the evidence.
- The argument from personal experience with models is weak.
- "Unverifiable" tasks that resist benchmarking are by definition missing from the evidence base. Todd partly concedes this selection effect.

## Open questions

- Is picking research questions (problem selection) a genuine exception or just a floor effect?
- How much of the generalization from verifiable to fuzzy skills survives once training targets fuzzy domains directly? Does reward hacking increase as verifiability falls?

## My take

This is the clearest counter-argument in this wiki to the "measurability gap" / verification-bottleneck view of AI progress. It does not refute [[verification-bandwidth]]: the human cost of checking AI output in fuzzy domains remains. But it reframes verifiability as a lag on progress rather than a ceiling. It pairs with Patel's verifiable-AI-R&D thesis in [[avalanche-hit-math-coming-ai-development]].

## Related

- [[task-verifiability]]
- [[verification-bandwidth]]
- [[agent-autonomous-task-horizon]]
- [[software-intelligence-explosion]]
- [[avalanche-hit-math-coming-ai-development]]
- [[measuring-ai-ability-complete-long-software]]
- [[remote-labor-index-measuring-ai-automation]]
- [[quickly-there-no-time]]
