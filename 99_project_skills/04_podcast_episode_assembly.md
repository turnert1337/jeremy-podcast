# Skill: /podcast-episode-assembly — chaptered excerpt episode, gauntlet → cut → narrated → reviewed

> Scope: everything between "we recorded the podcast" and "ready for export." Owns the Riverside
> assembly and the QA gates. The gauntlet (persona pitch fan-out) is `07_team_skills/02_persona_fan_out.md`;
> this skill consumes its slate. Substack post records stay under `/substack-drafting-flow`.
>
> Written 2026-11-07 after Ep 4 round 3, folding in the operator's review feedback verbatim intent:
> leaner narration, music intro/outro, logical endings, filler cleanup, mix check. Any agent
> (Turner's or Jeremy's) should be able to run this end-to-end from this file.

---

## 0. Standing rules (binding, learned the hard way)

1. **Narration is lean.** The intro VO may breathe (2–3 sentences, includes the AI-narrator
   disclosure — that disclosure is a standing ruling, never dropped). Chapter VOs say ONLY:
   `"Chapter N: <Title>."` — no summaries, no teaser clauses. The narrator speaks the titles,
   so **titles require operator sign-off before final render**.
2. **Every out-point lands on a completed thought.** Verify at word level (detail="words"),
   never from sentence rows. The final chapter's out-point is the episode's ending — it gets
   extra care: completed sentence + a reaction/landing beat if available + ~300ms of breath.
   A trailing "and I think—", "but", "so" from either host means the cut point is wrong.
3. **Seam check is a mandatory gate.** Before assembly, run a validator pass (cheapest:
   `07_team_skills/05_validate.md`) whose only input is: for each chapter, the quoted words
   immediately inside AND outside each in/out point. The validator flags any seam that opens
   mid-thought, closes mid-thought, or orphans a reaction. Ep 4 shipped a mid-sentence ending
   because this gate didn't exist; it exists now.
4. **Music intro/outro is part of the episode, not polish.** The show theme is **Jeremy's
   41s track** (operator ruling 2026-11-07, supersedes stock): **0:00–0:28 is the intro**,
   fading out at 0:28 into the AI handoff ("on this episode…" → "Chapter 1"); **0:28–0:41 is
   the outro**, rising under the final line and riding out over a closing interlude scene.
   Master lands via the Cutting Room artifact's "Jeremy Uploads" box; split it locally
   (ffmpeg) and keep the segments in `10_app/podcast_assets/music/`. Bed level −13 dB under
   speech, fades 500ms in / 2–3s out. Fallback if the theme is unavailable: Riverside stock
   (`editing_get_stock_music`), collection `businessTech`, intensity Low.
5. **Audio hygiene every episode:** Magic Audio ON for every speaker track (loudness
   normalization — fixes host-vs-host level imbalance), and a filler pass with
   `editing_remove_fillers method="Mute"`. **Never Cut/Smart on an assembled timeline** —
   cut-mode ripples the timeline and desyncs scenes/VO overlays. Mute preserves timing.
   **Narrator VO inserts at +3 dB** (operator ruling 2026-11-07: ElevenLabs reads sit
   slightly under the normalized hosts; the bump prevents a jarring jump into the convo).
   **Pronunciation at render time:** the brand is spelled "readlossy" everywhere written,
   but the narrator text must say "reed-lossy" or ElevenLabs reads it as "red-lossy" —
   mission-critical for the Substack audio handoff. Same trick for future problem words:
   fix the render text, never the locked master's spelling.
6. **Video cards:** Jeremy's title card fronts the cold open + AI intro scenes; his outro
   card closes; chapter handoffs keep the interlude visual. Masters arrive via the Cutting
   Room uploads box and live in `10_app/podcast_assets/` (square variants bench for social).
7. **Review checklist for the host listen-through** (put it in the handoff message):
   levels balanced between hosts · seams/endings land · narration titles correct ·
   music levels · coughs/noise outside chapters stayed outside.
8. **The previous round's edit is never modified or deleted** — each recut is a fresh edit;
   the old one is the audit trail and its seams stay reusable.

## 1. Inputs

- Recording session + transcript (Riverside MCP; transcript inbox copy in `10_app/transcript_inbox/`, gitignored).
- Gauntlet slate (chapters in TAPE-CHRONOLOGICAL order — avoids the account-gated reorder tool).
- Operator locks, if any (they override Borda rank; document the override honestly in receipts).
- Chapter titles signed off by the operator (rule 0.1).

## 2. Assembly order (fresh edit, scripted — do not improvise the sequence)

All on one fresh edit via Riverside MCP. Pace aligned-transcript reads ~18s apart (rate limit).
Pass `expectedRevision` on every write. `cut_time_ranges` rejects startMs 0 — use 1; cap the
last cut at source duration −2ms.

1. **Word-verify every seam** (rule 0.2) on revision "1" (pre-cut source axis), then run the
   seam-check validator (rule 0.3).
2. `editing_create_edit_from_recording` → cuts via `editing_cut_time_ranges` (one call,
   all gaps: [1→ch1_in], [ch1_out→ch2_in], …, [chN_out→end−2]).
3. `editing_remove_fillers method="Mute"`.
4. **Render VO** (ElevenLabs; key in macOS keychain service `elevenlabs_api_key`, never on
   disk/printed; current voice per operator pick — scripts in `10_app/podcast_assets/epNN_vo/`,
   which IS repo-safe: scripts and renders are our words). Upload via `media_create_media_upload`
   (exact `fileSizeBytes` from `ls -l`) → `curl -T` → `finalize`.
   **Any VIDEO upload to Riverside MUST pass `resolution` explicitly (e.g. "1920x1080") on
   `create_media_upload`, and PUT a poster PNG to `thumbnailUploadUrl` before finalize** —
   otherwise the media records no dimensions and renders as a BLACK screen when placed as a
   scene (bit us on the Ep 4 animated cards).
5. **Insert chapter-card scenes back-to-front** (`editing_insert_media_as_scene`,
   interlude asset `6a99bc27bce4129d3e74e12c`, durationMs = that chapter's VO length + 300ms pad)
   so earlier positions stay valid; intro scene last at 0.
6. **VO overlays** (`editing_insert_audio`, scene start +150ms, fadeInMs 300).
7. **Music** (rule 0.4): intro bed at 0 (duration ≈ intro scene + chapter-1 card, −13 dB,
   fadeIn 500, fadeOut 3000). Outro: append a ~12s interlude scene at the playable end, then
   outro bed starting ~4s before the final spoken word, fadeIn 2000, fadeOut 2000.
8. **Magic Audio ON for every speaker track** (`editing_set_magic_audio`, each trackId).
9. **Verify** with `editing_read_timeline_in_range`: scene order, VO keyframes, synced cuts,
   playable duration. Then hand to the operator with the review checklist (rule 0.6).

## 3. After the listen-through

- Fixes requested → new round on a fresh edit if cuts must move (cut removal isn't exposed);
  in-place only for additive/timing-safe changes (audio overlays, Mute fillers, Magic Audio,
  tail-trim cuts).
- Update, every round: receipts JSON (`~/PodcastDraftBackups/editorial/` — outside repo, it
  quotes tape), the episode card in `10_app/machine_data.js`, and the shared Cutting Room
  artifact (chronology bullet list stays current).
- Export + publish only on the operator's explicit go. Never auto-publish anything.

## 4. Guard rails that never move

- Employer discretion filter on all public content; the excluded past-employer mention list
  lives with the topic map — those ranges never enter a cut.
- Transcripts, editorial data, media stay out of git (public repo). VO scripts/renders are fine.
- Never fabricate quotes, timestamps, URLs, or names. If a pitch's quote isn't on tape
  verbatim, it never ships in quotation marks.
