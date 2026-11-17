# 07 · p8 "Delegation, Relinquishment, and Levelling Up Agents": references, verified

Compiled 2026-11-17 for Turner's writing plan. These are planning notes, not post prose. A research agent fetched every
source. The main session re-checked that all 11 URLs below load (HTTP 200). IEEE Xplore didn't render for the agent, so the
Parasuraman citation was confirmed through bibbase and is linked by DOI.

## Seasoning

| Source | Claim that matters | Stance |
|---|---|---|
| [Bainbridge, *Ironies of Automation*](https://gwern.net/doc/sociology/technology/1983-bainbridge.pdf) (Automatica 19(6), 1983) | "people can write down numbers without noticing what they are"; "automatic systems should fail obviously" | challenges |
| [Anthropic, *Measuring AI agent autonomy in practice*](https://www.anthropic.com/research/measuring-agent-autonomy) (2026-02-18) | Full auto-approve rises from ~20% (<50 sessions) to >40% (750 sessions); interrupts also rise; approve-every-action rules "create friction without necessarily producing safety benefits" | supports |
| [Anthropic, *Auto mode is now the default in Claude Code*](https://claude.com/blog/auto-mode-default-in-claude-code) (2026-08-07, updated 10-22) and [engineering post](https://www.anthropic.com/engineering/claude-code-auto-mode) (2026-03-25) | Humans caught 13.6% of dangerous commands vs 89% for auto mode; users accept 93% of prompts (approval fatigue); 3 consecutive or 20 total blocks fall back to manual | challenges "a human checked it" |
| [Management 3.0, *Delegation Poker*](https://management30.com/practice/delegation-poker/) (Appelo) | 7 levels; level 6 "Inquire" vs level 7 "Delegate"; move up "when you see growth and maturity" | context |
| [SAE J3016_202104](https://saemobilus.sae.org/content/j3016_202104) (2021) | Levels 0–2: "you must constantly supervise"; level 3: "when the feature requests, you must drive" | context |
| Parasuraman, Sheridan & Wickens, IEEE SMC-A 30(3):286–297 (2000), [doi:10.1109/3468.844354](https://doi.org/10.1109/3468.844354) | Automation levels apply per function (acquire, analyze, decide, act) | supports |

**Also verified:**
- [METR, task time horizons](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/) (2025): a 50% horizon is not a relinquishment bar. Don't cite the later Opus horizon figures; they weren't verified.
- [Feng, McDonald & Zhang, *Levels of Autonomy for AI Agents*](https://arxiv.org/abs/2506.12469) (2025).
- [Simon Willison on auto mode](https://simonwillison.net/2026/Aug/8/auto-mode/) (2026-08-08), skeptical.

**Not checked:**
- Hersey & Blanchard.
- Anthropic Economic Index.

## Prior reading (desk gate, ~26 min)

1. Counterpoint: [Adrian Colyer's summary of Bainbridge](https://blog.acolyer.org/2020/01/08/ironies-of-automation/): ~1,800 words, ~8 min. The full paper is ~22 min.
2. Anthropic, *Auto mode is now the default*: ~2,100 words, ~9 min.
3. [Laura Summers (Pydantic), *The Human-in-the-Loop is Tired*](https://pydantic.dev/articles/the-human-in-the-loop-is-tired) (2026-02-18): ~2,100 words, ~9 min.

## Facts for beat 1 (from this project's records, 2026-11-16)

- **The routine's rule.** `99_project_skills/06_publish_audio_episode.md` §1 and §4 say only Turner clicks publish.
- **What the podcast agent held.** It staged the draft and held the download and the publish click, because its operating rules need the user's own word in its chat, and approvals relayed from the Command Center didn't count.
- **The permission block.** A permission check (Claude Code's auto-mode classifier) blocked the podcast agent's commit.
- **Who clicked.** The Command Center did the gated steps on Turner's direct "go" in its own chat.
- **The relay rule.** Turner then asked for §3.11 (relays count as him), and the Command Center wrote it. The podcast agent still treats it as pending Turner's word in its own chat.
- **Was run 1 clean?** Not by the plan's proposed definition:
  - the >10 MB upload needed Turner's drag;
  - attaching the audio wiped the episode metadata, which had to be refilled;
  - the publish click was routed through the relay question.
