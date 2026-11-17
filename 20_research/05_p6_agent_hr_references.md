# 05 · p6 "The Agent Human Resources Department": references, verified

Compiled 2026-11-17 for Turner's writing plan. These are planning notes, not post prose. Each source was
fetched by a research agent; the main session re-checked that the URLs load (Anthropic ×2, Cognition, One Useful Thing,
Workday, the Reuters reprint and Fortune returned 200; BCG and Marginal Revolution block automated
requests, so they were confirmed by the research agent's fetch only).

## Seasoning: cite or argue with

| Source | Date | Claim that matters | Stance |
|---|---|---|---|
| [Anthropic, Building effective AI agents](https://www.anthropic.com/engineering/building-effective-agents) (Erik S., Barry Zhang) | 2024-12-19 | "find the simplest solution possible, and only increasing complexity when needed"; agentic systems "trade latency and cost for better task performance" | supports |
| [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) | 2025-06-13 | "multi-agent systems use about 15× more tokens as chats"; they need tasks "where the value of the task is high enough to pay for the increased performance" | supports |
| [Cognition (Walden Yan), Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) | 2025-06-12 | "Share context, and share full agent traces"; "Actions carry implicit decisions, and conflicting decisions carry bad results" | challenges the org-chart picture |
| Gartner press release, [via Reuters reprint](https://www.thestar.com.my/tech/tech-news/2025/06/25/over-40-of-agentic-ai-projects-will-be-scrapped-by-2027-gartner-says) | 2025-06-25 | >40% of agentic AI projects canceled by end of 2027 "due to escalating costs and unclear business value" (gartner.com returned 403) | supports |
| [Workday, Agent System of Record](https://newsroom.workday.com/2025-02-11-The-Next-Generation-of-Workforce-Management-is-Here-Workday-Unveils-New-Agent-System-of-Record) | 2025-02-11 | "onboard new agents with defined roles, skills, and secure access"; "optimize the ROI of AI agents": onboard first, ROI after | argue with |
| HBR / BCG Henderson Institute, *Research: Why You Shouldn't Treat AI Agents Like Employees* ([BCG summary](https://www.bcg.com/news/6may2026-why-you-shouldnt-treat-ai-agents-employees)) | 2026-05-06 | 1,200+ managers: with the "employee" framing, they "identified 18% fewer errors", and accountability shifted to the AI | challenges the title |

**Also verified (backdrop):**
- Sam Altman's one-person billion-dollar company, via [Fortune, 2024-02-04](https://fortune.com/2024/02/04/sam-altman-one-person-unicorn-silicon-valley-founder-myth/).
- [Microsoft Work Trend Index 2025](https://blogs.microsoft.com/blog/2025/04/23/the-2025-annual-work-trend-index-the-frontier-firm-is-born/), which coined "agent boss" and "human-agent ratio".
- Moderna merging HR and IT, via [UNLEASH, 2025-06-27](https://www.unleash.ai/artificial-intelligence/why-moderna-merged-hr-and-it-to-better-architect-the-flow-of-work/).
- [Microsoft Agent 365](https://www.computerworld.com/article/4092436/microsoft-unveils-agent-365-to-help-it-manage-ai-agent-sprawl.html): agents get Entra IDs.
- MIT NANDA's "GenAI Divide", via [Fortune, 2025-08-18](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/).

**Not verified, so don't assert:**
- The 2026 "Altman's prediction came true" claims (the NYT Medvi story, and Altman's "won the bet" email).
- The WSJ Moderna article's date.
- The openai.com Frontier page (403).
- Salesforce "digital labor" (not checked).

## Prior reading (desk gate, ~37 min)

1. Anthropic, *Building effective AI agents*: ~3,300 words, ~14 min.
2. Walden Yan, *Don't Build Multi-Agents*: ~2,100 words, ~9 min.
3. Counterpoint: Ethan Mollick, [*Making AI Work: Leadership, Lab, and Crowd*](https://www.oneusefulthing.org/p/making-ai-work-leadership-lab-and) (2025-05-22): ~3,200 words, ~14 min. "be biased towards allowing people to use AI"; heavy gatekeeping pushes use into shadow AI.

## Audience panel (2026-11-17)

Four simulated readers reviewed outline v0 independently: an agent builder, a manager/operator, a skeptic, and a sci-fi reader. Their notes and the revisions they caused are in the p6 record (`planInline.audience`, `audience_changes`) and render in the drafting view.
