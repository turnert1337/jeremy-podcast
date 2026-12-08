# Session Log — In Practice with Jeremy & Turner (podcast)

> This is the **session log**. Every working session ends with a new entry appended to the TOP of this file.
>
> **Template reference:** `00_relay_frame/02_session_log_template.md`
> **Skill that writes entries:** `02_session_skills/00_session_log_protocol.md`

---

<!-- Session entries below this line. Most recent at top. -->

## 2026-12-08 -- Session 2: 5EA assembled end-to-end; music + pipeline locked durable
**Phase:** Production — session-5/6 close-out (in-practice-machine-v2)
**Decisions:**
- **Brass Sprint is the show theme** ("this one for sure"); originals de-voiced and rejected (Fieldnotes: "absolutely not"); bed = groove-body loop of the winner; end sting = drum tag @80%, 2s.
- **Centered-ramp model locked for all episodes:** global gap 0.75s + global ramp 6s (every fade contains the gap, bleeds both ways) · leadIn 3s · duck 40% · bridge 55% · endPad 1 beat → tag → end. Stored in `machinery/assembly/locked_settings.json`.
- **Loudness normalization (−16 LUFS, every element + master) is ALWAYS the final polishing step** — root cause of the narration-vs-chapter mismatch.
- **Whisper fact-check gate is mandatory** on every VO take (catches wrong-episode scripts, flubbed reads, and mid-take trigger-word directives — found Turner's tic-tac take, logged D29).
- **Operator UX rules now standing:** one-button no-playback VO recorder · live annotation layer on every tool screen (select-text + playhead stamps) · one-click local submit (drop-box server, same-origin) · focus-shift delivery · per-episode metadata review screen before publish.
- **Durability install:** `machinery/audio_assembly_spec.md` written model-agnostic — next runner may be Opus or GPT; the spec, not session memory, is the authority.
**Completed:**
- Music lane start-to-finish: 10 candidates (5 synth + 3 de-voiced originals + 2 later batches), intro mockups under Turner's VO, winner locked, two seamless beds, 6 flourish options.
- VO capture ×2 rounds on local drop-box screens; first-round scripts caught describing the WRONG episode (fixed from the cut's aligned transcript); 9 takes whisper-verified; 2 bad takes swapped out.
- Full 5EA master assembled: 23:47, −16 LUFS, centered ramps, ID3v2 chapters embedded, all 5 seams transcript-verified. At `in-practice-machine-v2/exports_local/s5ea_final.mp3`.
- 5A metadata review screen live (11 items, where-badges, editable suggestions, one-click lock); artifact pushed.
- Repo infrastructure: assembly spec + templates + locked settings; MACHINE_RUN rows 23–37; directive log D24–D29; state merges of every annotation; ~15 commits pushed to main today.
**Subs:** 0 (this session; the v2 run's 5 Sonnet sub-agents are logged in `reports/07_s6_session_receipt.md`)
**Pending:**
- Turner: metadata lock on the screen → machine applies + stages Substack packet → **his publish click** (5EA, today).
- Cover art decision (only OPEN metadata item — no asset in repo).
- 5EB re-slot (Mon Dec 7 slot slipped), staging + its own VO/metadata pass from the spec.
- Jeremy: accept the collaborator invite (his agent 403s until then) · music blessing (t8v5) · shorts links.
- v2 session receipt finalization with real token totals at close-out; transcripts publication stays Turner's click.
**Next session starts with:** Ensure the drop-box server is up (`scratchpad vo_poc/server.py`, :8765), focus `localhost:8765/metadata.html` on Turner's machine, and pick up `uploads/s5a_metadata.json` the moment he one-click locks — then re-tag if needed, stage the Substack packet, and hand him the publish click.
**Status snapshot:**
- 5EA master | assembled + seam-QA'd | awaiting metadata lock + publish click
- music lane | LOCKED (Brass Sprint + settings json) | —
- metadata screen | live on operator machine | operator lock
- 5EB | not staged, slot slipped | needs re-slot call
- assembly pipeline | durable in machinery/ | —
- master tasklist | STALE (last refactored 2026-09-04) | needs refactor-tasklist pass
**Git:** committed (ef1ac7a) on branch main — "Session 2 log: 5EA assembled; music + pipeline locked durable"


## 2026-09-04 -- Session 1: Episode 1 shipped — edit, art, Substack, published
**Phase:** Launch
**Decisions:**
- Formal intake was bypassed — the project bootstrapped straight into production on 2026-08-29; this session retroactively seeds the master tasklist with real state (stub replaced).
- Publication: **Lossy** at readlossy.substack.com · show: **In Practice with Jeremy & Turner** · episode 1: **"One Project, One Screen"** · byline "Jeremy Hodge and Turner Tomlinson" (Jeremy first, per Round 1 call).
- **Published 2026-09-04 from the airport without waiting for Jeremy's explicit go** — operator's call; his billing preference stays an open thread (byline editable post-publish).
- Music architecture in Riverside: two-clip design (flat −21dB bed + separate −5dB closing sting) because the editing engine collapses volume keyframe curves to flat-level+fades.
- Tags `Podcast` + `AI` (research-backed; tags are archive shelving, categories drive discovery) · categories Technology / Business.
- Cover: LED-red "IN PRACTICE" design, 3000px PNG canonical (podcast settings), 1400px JPG on the episode.
- Round 9 publicity picks (operator-annotated): Twitter bio adopted verbatim ("Building with AI agents in practice, not in theory…") · accent color **#D9220C** (calmer LED red) · The Shooter Act = name in bio now, Amazon link waits for the personal website · launch tweet (meta angle) copied to X drafts.
- Spotify distribution via Substack's built-in sync only — never manual RSS (duplicate-show trap).
**Completed:**
- Full episode edit in Riverside (edit `6a930025d54b99094bd11944`, rev 26): cut plan over 380 synced cuts, intro VO scene, interlude, two-clip outro music, goodbye-seam rescue. Final export exactly 100:00, no watermark (`6a99d7b0c468a3bd723fa801`).
- Intro VO recorded/processed (`intro_V1.m4a`), music bed + closing sting placed, transcript scanned clean for the employer-mention guard.
- Cover art built in PIL (LED glow + autofit type), 15 variants explored, canonical chosen; assets in `10_app/podcast_assets/`.
- Substack end-to-end: publication + podcast created (categories, description, byline), show notes with chapters pasted, tags, episode cover — **episode published 2026-09-04**, live at readlossy.substack.com/p/one-project-one-screen (verified HTTP 200).
- Spotify sync fired (show `2P77kAG0gPvfKSfc9JG331` created, awaiting catalog indexing). Apple Podcasts Connect attempted — blocked by Apple's account-setup error before the RSS step.
- Control-console pane: nine review rounds shipped (`10_app/round1–9_review.html` + Ep 01 report, call sheet, launch guide); Round 9 = publicist round (bio, colors, links, book, Twitter, tweet drafts, Apple/Spotify path).
- Master tasklist seeded with real project state (7 tasks; stub retired).
**Subs:** 0
**Pending:** Spotify link still 404 (indexing) · Apple Podcasts Connect setup error (retry playbook in Task 2) · Jeremy's billing confirmation + reaction · tweet still in drafts (post + pin) · bio/accent application unconfirmed · phone audio pass never formally verdicted (episode is live regardless).
**Next session starts with:** Check `https://open.spotify.com/show/2P77kAG0gPvfKSfc9JG331` resolves; if yes close Task 1, then retry Apple Podcasts Connect (different browser, plain provider name) and submit the RSS URL from Substack podcast settings (Task 2).
**Status snapshot:**
Episode 1        | published — readlossy.substack.com/p/one-project-one-screen | none
Spotify listing  | synced, awaiting indexing | Spotify-side lag
Apple Podcasts   | blocked at account setup  | Apple-side bug
Publicity        | tweet drafted, bio adopted | operator applies from phone
Episode 2        | seeded (Round 8 ledger)   | date TBD — Jeremy out ~Sep 12
Frame pane       | 9 rounds live on :4010    | none
**People-list delta:** added 0 · touched 0 · skipped 1 (Jeremy Hodge — add proposed twice, operator confirmation still pending)
**Git:** committed (c5ee609) "session 1: launch day log + tasklist seeded" · pushed

After logging, verify the master tasklist AND people list match reality.
