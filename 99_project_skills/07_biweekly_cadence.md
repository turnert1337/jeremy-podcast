# Skill: /podcast-biweekly-cadence — one episode every two weeks

> Scope: the clock that runs *In Practice* on a two-week cycle, from the recording
> session to the Spotify link. It strings the other skills together:
> `/hardware-check` → `/podcast-episode-assembly` → `/publish-audio-episode` (06).
> Written 2026-11-17 on Turner's call: "I want this to be a bi-weekly flow, so, that
> podcast agent needs to be ready to handle and support that."
> **Draft plan. Turner hasn't approved the dates or the content rule (§3) yet.**

---

## 0. The rhythm

- **Record:** every other Saturday, 7:00–8:30 CT. This is already a recurring event that
  Jeremy organizes ("🎙️In Practice - Recording Session with Turner and Jeremy"), and both
  hosts have accepted it. Record in the Riverside **Mac app**, not the browser (an episode
  was lost once).
- **Publish:** the Monday 9 days after the recording. Public Ep 2 followed that shape:
  recorded Sat 11/07, published Mon 11/16, on Spotify ~22 min later.
- **The mold** (Turner, 2026-11-17: "only working with podcasts that fit the mold"):
  three chaptered excerpts from one conversation, introduced by the AI narrator, with
  Jeremy's theme and cards, ~20–25 min. Each chapter pairs with a Substack post of the
  same name. Anything that doesn't fit the mold is shelved, not forced (internal Ep 3,
  shelved 2026-11-17).

## 1. Per-episode clock (P = publish Monday)

| Day | When | What | Who | Turner / Jeremy time |
|-----|------|------|-----|----------------------|
| P−10 | Fri | Hardware check (Brio, RØDE, hub). Remind both hosts of the session | agent | 0 |
| **P−9** | **Sat 7:00 CT** | **Record** (~90 min, one conversation) | **Turner + Jeremy** | 90 min each |
| P−8 | Sun | Transcript + topic map; employer-discretion scan; persona gauntlet → 3 chapter candidates + bench | agent | 0 |
| P−7 | Mon | **Touchpoint 1:** Turner picks/locks the 3 chapters and their spoken names (one short message) | **Turner** | ~10 min |
| P−7…P−5 | Mon–Wed | Assembly per `/podcast-episode-assembly`: cut, narrator VO, theme + cards, Magic Audio, seam QA | agent | 0 |
| **P−5** | **Wed** | **Touchpoint 2:** review cut ready. One listen-through each, sign-off or notes | **Turner + Jeremy** | ~25 min each |
| P−4 | Thu | Fix notes (if any), re-QA seams | agent | 0 |
| P−3 | Fri | Export MP3 (pin the revision); chapter timestamps (playable time); publish packet in `~/PodcastDraftBackups/editorial/` | agent | 0 |
| P−2…P−1 | Sat–Sun | **Touchpoint 3:** Turner approves the packet (title, notes) | **Turner** | ~10 min |
| P−1 | Sun | Stage the Substack audio draft (text, settings, cover, metadata) | agent | 0 |
| **P** | **Mon** | **Touchpoint 4:** Turner drags the MP3 into the dropzone and clicks publish. Agent re-checks metadata, then verifies the post, RSS and Spotify, and sends the links | **Turner** (agent verifies) | ~5 min |
| P+1… | | Paired posts, at Turner's own pace (he writes; `/substack-drafting-flow`) | Turner | his call |

**Totals per episode:** Turner ~2h20m (90 of it recording), Jeremy ~2h (90 recording +
one listen). Everything else is agent work.

**Slack built in:** if Touchpoint 2 slips to Thursday or Friday, the clock still makes Monday. If the
packet slips past Sunday, publish Tuesday rather than rush the review. **The publish click
stays Turner's.**

## 2. Next dates

| Public ep | Record (Sat 7:00 CT) | Review cut (Wed) | Publish (Mon) | Note |
|-----------|----------------------|------------------|---------------|------|
| Ep 3 | **11/21** (on calendar) | 11/25 | **11/30** | Thanksgiving is Thu 11/26. Aim to have review notes in by Wed 11/25 |
| Ep 4 | 12/05 (on calendar) | 12/09 | 12/14 | |
| Ep 5 | 12/19 (on calendar) | 12/23 | 12/28 | Holiday week. Consider banking it (see §3) |
| Ep 6 | 01/02 (on calendar) | 01/06 | 01/11 | |

## 3. Banking (open decision for Turner)

Ep 2's NEXT TIME says: "More from the same conversation." The 11/07 tape (113 min) has
benched, cut-ready material: the email-draft context leak (gauntlet P22, 55 pts), the
command-center visualizer / zoom-the-floor stretch, and the compute-inversion clip.

- **Option A (recommended):** public Ep 3 = a second set of three chapters from the
  11/07 tape, published 11/30. That keeps the NEXT TIME promise. The 11/21 recording
  becomes Ep 4 (12/14). The show then always has **one episode in the bank**, so a sick
  day or a holiday never breaks the cadence.
- **Option B:** public Ep 3 = the 11/21 recording. This has no buffer, and the NEXT TIME line
  becomes loose ("same conversation").

Option A only works if the 11/07 leftovers fit the mold. If they don't, it's B.

## 4. What we need from Jeremy, and when

| When | Ask |
|------|-----|
| By Wed before recording (11/18 for Ep 3) | Confirm the Saturday session still stands (it's his recurring invite) |
| Recording day | Record in his own setup; the theme is unchanged (masters already on disk) |
| By Wed P−5 (11/25) | One listen-through of the review cut: "OK" or timestamped notes |
| Only if a new card style is wanted | A title card (he made `ep04_title_card.png` for Ep 2) |

Jeremy never has to touch Substack, the packet or the publish. Turner relays his OK,
as he did on Ep 2 ("I and Jeremy already approve").

## 5. Agent rules for this clock

- Track the clock in `10_app/machine_data.js`: an episode record exists from recording
  day, its stage moves with the table, and the note carries the next due date.
- If a touchpoint is late, nudge **Turner only, in chat**. Never email Jeremy; any
  message to him is a draft Turner sends.
- Each run, update `06_publish_audio_episode.md` with anything new (timings, snags),
  so the routine gets shorter, not longer.
- The hard gates are unchanged: no publish, export-download or send without Turner's go;
  Walmart-discretion filter; no fabricated quotes or timestamps.
