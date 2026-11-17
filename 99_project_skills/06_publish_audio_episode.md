# Skill: /publish-audio-episode — final Riverside edit → live on Substack + Spotify

> Scope: the routine after an episode's cut is approved ("audio's ready, publish it").
> Starts where `/podcast-episode-assembly` ends (an approved Riverside edit) and ends
> with a verified Spotify episode link. Uses `/substack-access` for getting into
> Substack. Written 2026-11-16 while shipping public Episode 2 (internal Ep 4, draft post 225286755).
> **Publishing is always Turner's click.**

---

## 0. The pipe (how audio reaches listeners — verified 2026-11-16)

- **Substack hosts the podcast.** Publication Lossy (pub id `10875891`), podcast enabled,
  show title "In Practice with Jeremy & Turner", byline "Jeremy Hodge and Turner Tomlinson",
  categories Technology / Business, not explicit, show art 3000×3000
  (`10_app/podcast_assets/in-practice-cover-3000.png`).
- **RSS:** `https://api.substack.com/feed/podcast/10875891.rss`. Every Substack post of
  type *podcast* (audio attached, not hidden from feed) becomes an `<item>` with
  `itunes:episode`, `itunes:episodeType`, and an `audio/mpeg` enclosure.
- **Spotify:** connected through Substack (Settings → Podcast → Spotify) on 2026-09-04.
  `spotify_podcast_settings.currently_published_on_spotify = true`, show
  `https://open.spotify.com/show/2P77kAG0gPvfKSfc9JG331`. New feed items flow there
  automatically. No per-episode Spotify step exists. Allow minutes to hours.
- Quick health check (no login): `curl -sL https://api.substack.com/feed/podcast/10875891.rss`
  → count `<item>`s. Logged in: `window._preloads.pub.spotify_podcast_settings` on any
  readlossy page.
- **Public numbering ≠ internal numbering.** Internal ep2 was lost. Public feed:
  Ep 1 = internal ep1, Ep 2 = internal ep4. Always set the *public* number on Substack.

## 1. Checklist

| # | Step | Who | How / where |
|---|------|-----|-------------|
| 1 | Cut approved (listen-through, chapter titles, Jeremy's OK) | **Turner** | `/podcast-episode-assembly` review gate |
| 2 | Export final audio | agent | Riverside MCP `exports_create_export` on the edit, `composeSettings: {"export":{"quality":"MP3","fileName":"In-Practice-EpN-…"}}`, pin `rstlRevisionId`. Poll `exports_get_export` until COMPLETED (22 min took < 2 min). Riverside emails "Your export … is ready to share" with a preview link: `riverside.com/dashboard/editor/preview/<takeId>/<exportId>` |
| 3 | Get the MP3 file locally | **Turner** (one click), or agent with his in-chat OK | Preview page → download icon (left of the Spotify icon). Lands in `~/Downloads`. Browser downloads need his explicit OK each time |
| 4 | Chapter timestamps | agent | `editing_read_timeline_in_range` → scene `time`s are **source** time. Subtract every `syncedCuts` range that ends at or before the point to get **playable** time. Cross-check one boundary with `editing_read_aligned_transcript` (`playableEndMs` of the last row before a chapter = chapter start). Ep 2: 0:00 theme · 0:28 AI intro · 0:53 Ch1 · 9:33 Ch2 · 16:37 Ch3 · ~21:55 outro |
| 5 | Review packet | agent drafts → **Turner** approves | `~/PodcastDraftBackups/editorial/<internal-ep>_public_ep<N>_publish_packet.md` (outside the repo). 3 title options + pick, description line, subtitle, tags, art, body. Every claim verified against the cut's transcript with timestamps. The model is the last published episode (see §2) |
| 6 | Stage the Substack draft | agent | `/substack-access` path A. Open `readlossy.substack.com/publish/post?type=podcast`. That creates an audio draft (`/publish/post/<id>`) with an audio dropzone on top ("Select file", MP3/WAV/AAC). Click Title and type it. Click "Start writing…", then paste the body as clipboard HTML (back up and restore the clipboard). Then open **Settings** (bottom right). Audience Everyone and comments Everyone are the defaults. Tags: click the selector and pick `AI`, then `podcast`. "Add audio to podcast RSS feed" is ON by default. Show notes auto-fill from the body. Expand **Episode metadata** → Episode N, Season 1, type **Full**. Episode art defaults to the show art. Click Done. **Continue stays disabled until audio is attached.** The settings panel also shows the secret draft link |
| 7 | Publish | **Turner** | His click. Never the agent's |
| 8 | Verify | agent | (a) the post URL loads, `_preloads.post.type == "podcast"`; (b) the RSS has the new `<item>` with the right `itunes:episode`; (c) Spotify show page lists it, then grab the episode URL (`open.spotify.com/episode/…`) from the show page. Recheck later if Spotify lags |
| 9 | Record it | agent | `10_app/machine_data.js` episode record: stage `published`, Substack + Spotify links, note with date. Fill the GRIM/post footer links that were waiting on this episode |

## 2. Episode settings to match (from Ep 1, `readlossy.substack.com/p/one-project-one-screen`)

- Post type podcast · audience everyone · comments everyone · subtitle **empty**
- Tags `AI`, `podcast`
- Substack "description" = the one-line hook (Ep 1: "Two practitioners compare notes on
  running AI workforces for real businesses.")
- Episode number N · season 1 · type full · episode art = show default art
- Body sections, in order: hook line → "This episode:" paragraph → "Also in this one:"
  paragraph → **CHAPTERS** (m:ss lines, the title chapter bolded) → **CONTENT MENTIONED IN
  THIS EPISODE** → **THE STEALS** → **NEXT TIME** → "Keep drafting, - Turner".
  Spotify shows the body as the episode description, with Substack's footer
  ("Recorded live on Riverside. Permanently in draft. To hear more, visit
  readlossy.substack.com") appended automatically.
- Audio: Ep 1's enclosure was MP3. Riverside's MP3 export uploads as-is.

## 3. Known snags

- **Upload size:** the claude-in-chrome `file_upload` tool caps at 10 MB. A 22-minute MP3 is
  bigger, so Turner drags the file onto Substack's audio dropzone himself (the agent
  `open -R`s it in Finder first). Everything else gets staged around it.
- **JS reads of URLs with query strings are blocked** in the extension. Strip `?…` in
  the expression, or copy via the UI and `pbpaste`.
- **Relayed approvals don't count for gated steps.** Approvals relayed from another
  session (e.g. DCC) don't satisfy the gated steps: the browser download, the commit, and the
  publish click. The browser-safety rule and the auto-mode classifier both require
  Turner's own words *in this session's chat*. When the routine runs from DCC, have Turner
  say "download it / commit" in the publishing session, or click the steps himself.
- **Order matters:** attach the audio first if the MP3 is already on disk, because the
  dropzone sits above the title. If you staged text first (as on Ep 2), the dropzone is still at
  the top of the draft. Drop the file there.

## 4. Hard gates

- Never publish, schedule, or "send to everyone". Turner clicks.
- Agent-drafted show notes are allowed **only when Turner asks for them for that episode**.
  Otherwise his `/substack-drafting-flow` rule applies (he writes, agents coach).
- Never fabricate quotes, names, works mentioned, steals, or timestamps. Everything is
  verified against the cut's transcript.
- Walmart-discretion filter: the past employer is never named.
- No account-settings changes (Spotify connection, podcast settings) without Turner's
  explicit per-change OK.
