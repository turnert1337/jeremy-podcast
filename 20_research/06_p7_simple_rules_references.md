# 06 · p7 "Simple Rules for a Self-Improving Team": references, verified

Compiled 2026-11-17 for Turner's writing plan. These are planning notes, not post prose. A research agent fetched every
source. The main session re-checked that all 13 URLs below load (HTTP 200).

## Seasoning

| Source | Claim that matters | Stance |
|---|---|---|
| [Gall's Law: John Gall, *Systemantics*](https://en.wikipedia.org/wiki/Systemantics) (1975) | "A complex system that works is invariably found to have evolved from a simple system that worked." Page number disputed (71 vs 22), so cite the book | supports |
| [Perez et al., *When LLMs Play the Telephone Game*](https://arxiv.org/abs/2407.04503) (ICLR 2025; retitled Jan 2026) | Small biases amplify into "attractors"; "more open-ended instructions lead to stronger attraction effects" | supports |
| [Allport & Postman, *The Psychology of Rumor*](https://en.wikipedia.org/wiki/Rumor) (1947) | Humans lost ~70% of details within 5–6 retellings. The real version of the half-remembered "MIT or Google 20%" figure, which wasn't found | context |
| [Jaroslawicz et al., *How Many Instructions Can LLMs Follow at Once?*](https://arxiv.org/abs/2507.11538) (NeurIPS 2025) | Best models reach 68% accuracy at 500 instructions, with a bias toward earlier ones | supports pruning |
| [Zhang et al., *Agentic Context Engineering (ACE)*](https://arxiv.org/abs/2510.04618) (ICLR 2026) | Rewriting a playbook into a summary collapsed it from 18,282 tokens to 122, and accuracy fell from 66.7 to 57.1. Fix: grow and refine by de-duplicating | challenges naive compression |
| [Song, Pu, Zhao, *SkillOps*](https://arxiv.org/abs/2605.13716) (2026) | "Skill technical debt": libraries accumulate defects as skills are added and patched | supports |

**Also verified:**
- [Gribbin, *Deep Simplicity*](https://www.penguin.co.uk/books/54122/deep-simplicity-by-john-gribbin/9780141042213) (2004).
- [Reynolds, Boids](https://www.red3d.com/cwr/boids/) (SIGGRAPH '87): three local rules produce flocking.
- [Anthropic, *Effective context engineering*](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (2025-09-29).
- [Anthropic, *Equipping agents with Agent Skills*](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) (2025-10-16): "Because code is deterministic…".
- [Chroma, *Context Rot*](https://www.trychroma.com/research/context-rot) (2025-07-14).
- [Cognition, *Multi-Agents: What's Actually Working*](https://cognition.com/blog/multi-agents-working) (2026-04-22).
- SkillsBench ([arXiv 2602.12670](https://arxiv.org/abs/2602.12670)). Its "self-generated skills provide no benefit" line is in v1 only.

**Don't use:**
- Ohno's "no standard, no kaizen": the attribution has no written source.
- The "20% after 4–5 steps" figure: not found.

## Prior reading (desk gate, ~38 min)

1. Anthropic, *Effective context engineering*: ~3,200 words, ~14 min.
2. Counterpoint: ACE, abstract plus §1–2 ([HTML](https://arxiv.org/html/2510.04618v1)): ~2,850 words, ~12 min.
3. Cognition, *Multi-Agents: What's Actually Working*: ~2,800 words, ~12 min.

## Receipt from Turner's own repo (for beat 2, his call)

`CLAUDE.md` in this project:
- 462 lines at frame init (2026-08-29).
- Five edits since then: +23 lines, −1.
- The newest addition, §3.11 (2026-11-16), was requested by Turner in the Command Center chat (relayed). It was added on purpose, and like every rule it has no expiry or review date.

`_settings_and_customizations.md` history has 0 entries in this project.
