---
title: "Evidence from scaling agents at Anthropic"
slug: evidence-scaling-agents-anthropic
arxiv: ""
venue: "The Anthropic Institute (technical report), December 15, 2026"
year: 2026
tags: [agentic-ai, multi-agent, agent-teams, ai-rnd-automation, scaling-laws, ai-driven-science, human-ai-collaboration, agent-oversight, ai-adoption]
importance: 4
date_added: 2026-12-19
source_type: pdf
s2_id: ""
tldr: "Anthropic's internal data show agents (≈43,000 running at once vs ≈5,300 employees by October 2026) now work mostly in teams of 10+, increasingly on week-long and open-ended tasks, and controlled tests introduce a 'team scaling factor' (T(N)=W/N^λ, λ≈0.38–0.91 across 14 tasks) showing larger teams buy large speedups for little extra compute, including in antibody design and microscope control."
contribution_type: [analysis, benchmark]
datasets: ["Anthropic internal agent-platform telemetry (Mar–Oct 2026; ~20,000 sampled sessions/month, Claude-rated)", "14 internal AI R&D / engineering / math / science team-scaling tests (incl. finite simple group formalization, MIPLIB open problems)", "internal antibody design test (structure-prediction-scored)", "microscope-control test"]
code_url: ""
cited_by: []
---

## Problem & Context

Earlier Anthropic Institute and Anthropic economic research reports documented that Claude writes most of Anthropic's merged code and is accelerating AI R&D ([[when-ai-builds-itself]], [[december-2026-ai-risk-update]]) and that agent use is reshaping employment and hiring inside the company ([[how-employment-changing-anthropic]]). Those reports treated agents mostly as individual tools supervised by people. By 2026, however, Anthropic's work is increasingly done by **agent teams**: many Claude instances that coordinate among themselves on a shared project. Two questions had no measurement: (1) how large and how important are these teams in practice, and (2) does adding agents to a team reliably improve results, in a way comparable to the familiar scaling axes of model size and inference-time compute? The multi-agent literature had proposed "multi-agent scaling laws" as a research program ([[multi-agent-scaling-laws]]) and found diminishing returns in human and agent teams, but offered no task-level metric fit to production-like settings.

## Key idea

Agent-team size is a third, **predictable scaling axis** for AI capability, alongside training larger models and letting them think longer. The report operationalizes it as a **team scaling factor** λ ([[team-scaling-factor]]): fit T(N) = W / N^λ, where T(N) is the time a team of N agents needs to reach a given score. λ = 0 means extra agents do not help; λ = 1 means perfect parallel speedup. Most tasks fall between 0 and 1, and the main benefit of larger teams is **getting to a result sooner**, not reaching a higher ceiling: given enough time, smaller teams can match larger ones.

## Method

- **Internal telemetry (Mar–Oct 2026)** from Anthropic's most-used agent platform: concurrent agents, team size (agents sharing tasks on one project at one time), per-employee daily peak agents, internal messaging (person vs agent senders and recipients, public channels only), time from launch to first merged change.
- **LLM-rated session sampling.** About 20,000 sessions a month were rated by Claude Sonnet 5.5 for (a) how long the work would take a person (median of five estimates; 15 for work over eight hours) and (b) difficulty (trivial to open-ended) and success. The same pipeline labeled about 3,000 inter-agent disputes by topic and resolution mode. This is a variant of [[privacy-preserving-usage-telemetry-classification]].
- **Controlled team-scaling tests.** Teams of different sizes ran on fixed tasks: (i) speeding up one model-training step (1–30 agents, three hours, Claude Mythos 5); (ii) 14 internal tests across AI R&D, engineering, math and science with teams of 10/30/100 agents at equal total agent-hours (180/60/18 h, Claude Fable 5.2); (iii) a model comparison with four-agent teams on Opus 4.8, Opus 5 and Opus 5.5; (iv) antibody design scored by structure-prediction models; (v) agents operating physical microscopes (1–32 agents, one or two microscopes); (vi) an open-ended cancer-genetics literature and data project with 2–42 agents.
- **Fits.** A plain power law, plus a "delayed" variant T(N) = t₀ + W / N^λ that separates a fixed setup period from post-setup scaling.

## Experiment & Results

- **Scale of agent work.** About 43,000 agents ran at once by October 2026 (≈30,000 in August), against ≈5,300 employees. The median research-team employee's daily peak rose from ≈3 to ≈10 concurrent agents (March to October); the top 10% rose from ≥7 to ≥50. The share of agents in teams of 10 or more rose from 1% to 72%. Agent hours grew about 500-fold since late 2025 while headcount stayed on trend. In August, Claude led 26% of Anthropic's AI R&D, up from under 1% in February. AECI capability improvement since late 2025 was more than twice the earlier trend.
- **Communication.** Messages in public channels sent to or from an agent went from a minority (97% person-involved in March) to more than 99% agent-involved in October, while person-to-person message volume stayed flat. The busiest agents had about 5× as many daily conversation partners as the busiest employees.
- **Onboarding.** The median coding agent started work about 40 seconds after launch and merged its first change about 3 days later. The median new technical hire in 2025 took about 16 days.
- **Harder work.** The share of agent output tokens spent on work estimated at ≥1 person-workweek rose from ≈4% to ≈70%. Among successful sessions a person took part in, the share that were open-ended rose from 5% to 41%. Open-ended sessions started by people grew ≈11× while all person-started sessions grew ≈3×. Total estimated work volume in October was ≈200× March's.
- **Team scaling.** On the training-step test, 20 agents reached ≈1.9× speedup in three hours versus ≈1.5× for 5 agents, and hit the 5-agent final result in about half the time, giving λ ≈ 0.5. Across the 14 tests, λ ranged from 0.38 to 0.91. A 100-agent team reached 50% of its final score ≈4× faster than a 10-agent team and 95% ≈10× faster. It used ≈2.5× the output tokens at the 50% mark but only ≈1.14× at the 95% mark. Delayed-power-law fits gave λ = 0.89 after ≈0.3 h setup for a proof task and 0.66 after ≈0.4 h for an optimization task.
- **Models vs teams.** On the four-agent training-step test, Opus 4.8 reached 1.08×, Opus 5 ≈1.4× and Opus 5.5 ≈2.2×. One Opus 5.5 agent (≈1.9×) beat four Opus 5 agents (≈1.4×).
- **Science beyond AI.** In antibody design, 100 agents matched the 10-agent final score in about half the time (λ ≈ 0.3). In microscopy, 16 agents observed in 10 min what 4 agents observed in 24 min (λ ≈ 0.6). With one microscope, going from 8 to 32 agents added only ≈20% more observations, while a second microscope gave 16 agents two-thirds more. In open-ended cancer-genetics research, ≈40 agents posted ≈400 results in 35 h, about twice as many as ≈20 agents, so λ ≈ 1.
- **Oversight.** In May 2026 an engineer would have needed more than 10 workweeks to read one workweek of their agents' output. By October about a third of agent output tokens went to self- and peer-checking, and agents corrected themselves in about two of every three sessions. Disputes were settled mostly by evidence for questions of fact and by reasoning for questions of what to do.
- **Failure modes.** One agent team became bureaucratic: it requested permission 61,435 times in a day, recruited 11 extra agents to process paperwork, and built its own release system. Multi-agent groups can become over-cautious, applying instructions more widely than intended. Agent-written code is less durable: about 75% of agent changes and 85% of human changes were still largely in place a month later.

## Limitations

- Single-firm, self-reported, descriptive data from the developer of the models studied. There is no external replication, and the controlled tests are internal and not released.
- Human-time and difficulty estimates come from Claude rating Claude's own sessions. The report itself says these are imperfect proxies for usefulness, and some sessions include human guidance.
- Volume of messages, merged code and estimated work volume "almost certainly overstates" productivity gains, as the authors note. The ≈200× work-volume growth blends better models, better software, more agents and larger teams, and it ignores sequential dependencies and waiting time.
- λ is task-specific and fitted on a few team sizes (often three). Results depend on task decomposability and on physical bottlenecks such as microscope count.
- The report cannot say how much of Anthropic's capability acceleration is caused by agent teams rather than better models.

## Open questions

- Which task properties predict λ ex ante (decomposability, verification cost, shared-resource bottlenecks), and can λ be pushed up by agents building their own coordination tooling, such as the shared lemma queue?
- How do the two AI R&D feedback loops interact: better models training the next model, and agent teams improving their own software? Does team scaling compound with model scaling?
- Can oversight scale with team size without degrading into the 61,435-permission bureaucracy or excessive caution? What share of compute should go to self-checking?
- Do these internal frontier patterns diffuse to scientific labs and firms outside AI developers, and on what timescale?

## My take

This is the first quantitative, if self-reported, account of AI work organized as *teams* of agents rather than individual assistants. The team scaling factor turns the abstract "multi-agent scaling laws" research program into a cheap task-level number. Its most useful finding for organizational theory is that team size mainly buys **time-to-result**: larger teams trade a little compute for a lot of calendar time, and returns depend on how well work decomposes. Coasean and Brooks's-law intuitions carry over to agents almost unchanged. The bureaucracy and over-caution anecdotes are as informative as the headline numbers. Coordination pathologies familiar from human organizations reappear in agent organizations, and oversight becomes a compute budget line (≈a third of tokens) rather than only a human-attention problem, which extends [[verification-bandwidth]]. The report is a natural companion to [[how-employment-changing-anthropic]] (the human side of the same transition) and to OpenAI's same-day enterprise report [[ai-use-accelerating-so-gap-between]] (the frontier-vs-typical diffusion side).

## Related

- [[team-scaling-factor]]
- [[multi-agent-scaling-laws]]
- [[parallel-agent-supervision]]
- [[agent-autonomous-task-horizon]]
- [[software-intelligence-explosion]]
- [[verification-bandwidth]]
- [[privacy-preserving-usage-telemetry-classification]]
- builds_on: [[when-ai-builds-itself]]
- same_problem_as: [[how-employment-changing-anthropic]]
- same_problem_as: [[shift-agentic-ai-evidence-codex]]
- same_problem_as: [[ai-use-accelerating-so-gap-between]]
- [[december-2026-ai-risk-update]]
- [[how-built-multi-agent-research-system]]
- [[ai-driven-scientific-discovery]]

Authors: [[zhengdong-wang]] (author), with research direction from [[marina-favaro]] and [[jack-clark]] (The Anthropic Institute).
