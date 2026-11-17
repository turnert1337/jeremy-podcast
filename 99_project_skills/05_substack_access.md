# Skill: /substack-access — getting into Substack and staging posts there

> Scope: how any agent (Turner's or Jeremy's) gets into Turner's Substack and stages a
> post for his final review. Written 2026-11-10 after staging p4 (Vanishing Points)
> end-to-end. The drafting pipeline itself is `/substack-drafting-flow` + `/grim`;
> this skill starts where GRIM ends (a final markdown file) and stops at the
> publish-review screen. **Publishing is always Turner's click, never the agent's.**

---

## 0. The publication

- **Publication:** Lossy — `readlossy.substack.com` (dashboard currently titled
  "Turner's Substack"). Byline: **Turner**.
- **Account email:** Turner's Gmail — the same account behind the session's Gmail
  connector. (Not written here; the repo is public. The agent context carries it.)
- Dashboard: `readlossy.substack.com/publish/home` · Drafts: sidebar → Drafts ·
  Composer: `/publish/post?type=newsletter` → saves as `/publish/post/<id>` (autosaves
  continuously — watch for the "Saved" chip).

## 1. Access path A (primary): Claude-in-Chrome on the connected Chrome profile

1. Navigate to `readlossy.substack.com/publish/home`. If it loads, you're in —
   Substack sessions are long-lived cookies in the Chrome profile.
2. **If it bounces to sign-in** (the connected profile loses sessions sometimes):
   use the passwordless email-code flow — no password, no stored secret:
   - Type the account email into the sign-in field → Continue. Substack emails a
     6-digit code.
   - Fetch it with the Gmail connector: search `from:substack.com newer_than:1d`;
     the code is in the subject line.
   - Click the first code box and type the 6 digits — it signs in on entry and the
     session then persists in the profile for future sessions.
3. If Turner ever enables 2FA (authenticator app), this flow gains a step only he
   can complete — ask him rather than working around it.

## 2. Access path B (headless, not yet set up)

Substack has no official write API. The internal drafts API needs the `substack.sid`
session cookie, which is httpOnly (not readable from page JS). If a headless path is
ever truly needed, **Turner** exports that cookie himself into the macOS keychain
(service name `substack_sid`, same pattern as `elevenlabs_api_key`) and it is never
written to disk or printed. Until he does, use path A.

## 3. Staging recipe (what worked, exactly)

Input: the GRIM final markdown (`10_app/drafts/final/<postId>_<slug>.md`) + its
images (editorial media dir, outside the repo).

1. **Build the paste payload**: one HTML file — `<p>/<h2>/<strong>/<em>/<a>/
   <blockquote>`, images inlined as **data: URIs** inside
   `<figure><img alt="…"><figcaption>caption + credit links</figcaption></figure>`.
   Substack's editor accepts the figure/figcaption shape as a captioned image block.
2. **Back up the operator's clipboard first** (`pbpaste > backup.txt`), then load the
   payload as real HTML flavor:
   `osascript -e 'set the clipboard to (read (POSIX file "…/body.html") as «class HTML»)'`
   Verify with `osascript -e 'clipboard info'` (expect `«class HTML»`). **Paste
   immediately** — anything the operator copies in the meantime wins the race (this
   bit us once; always screenshot-verify what actually landed).
3. In the composer: click the **Title** field, type the title. **Screenshot before
   moving on** — clicking the subtitle field too fast can leave focus in the title
   and concatenate the two (fix: click title, cmd+a, Backspace, retype). Then click
   the subtitle placeholder, type the subtitle. Then click the "Start writing…" body
   and `cmd+v`. Give it ~10s.
4. **Verify programmatically** (JS in the tab): every `img` src must be
   `substackcdn.com/...` — Substack re-hosts pasted data-URI images on its CDN
   automatically, and **no `data:` src may remain** (those would break the email
   render). Check h2 count, figcaption count, blockquote present, links live.
5. Restore the operator's clipboard (`pbcopy < backup.txt`).
6. Click **Continue** → the Publish modal (audience / comments / tags / social
   preview). This is the final-review screen. **Stage it and stop.**
7. **Reviewable link without publishing**: editor → **Preview** → **Share** →
   "Secret draft link" → Copy (read it with `pbpaste`). Anyone with the link sees
   the latest draft version, pre-publish; "Reset the link" revokes access. This is
   the standard way to let friends/reviewers read a post before Turner sends it.

## 4. Hard gates (never move)

- **Never click "Send to everyone now"** or any publish/schedule confirm. Staging
  ends at the publish-review modal; the send is Turner's.
- Audience, tags, section, and social-preview choices are Turner's review items —
  set them only on his explicit word.
- Walmart-discretion filter applies to everything staged (it is public the moment
  he clicks send).
- Never enter passwords; never store session cookies outside the keychain pattern
  above; always restore the operator's clipboard.
- Post content comes only from GRIM output (his words, verbatim). Any fix on the
  Substack side is mirrored back into the GRIM file + drafting records so the
  surfaces never fork.
