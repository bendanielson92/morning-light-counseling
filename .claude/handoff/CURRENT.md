---
type: phase
date: 2026-08-28
project: MorningLight
---

## Summary
Planning phase for Billy's self-serve editing workflow. Produced two artifacts (a workflow guide and a Gemini-notes verification questionnaire); no repo code changed. Ben met Billy on 2026-08-28 3pm; the next step is Ben answering the questionnaire by artifact comment, then building.

## What got done
- Explored the current edit setup: Astro 6 SSR on Vercel, Keystatic 0.5.50 at `/keystatic` in GitHub mode (`keystatic.config.ts`). Billy (`corndog111`, wfisherlpc@gmail.com) already made 108 Keystatic commits Jul 6–25 — his "can't figure it out" is a lost URL/login, not a capability gap. `docs/BILLY-GUIDE.md` still says `your-site.com/keystatic`.
- Confirmed Keystatic ships branch UI ("New branch…", "Create pull request") and Vercel builds preview URLs per branch → variants off `main` need no new code. Ben must turn off Vercel Deployment Protection so previews open without login.
- Explored `/Planstin/website-btr` review overlay (Laura setup): reusable ideas = `?review=1`/localStorage gate, keep/change two-box form. Its paste-back transport is unneeded here (SSR backend exists). Decided NOT to port it.
- Published workflow guide artifact: https://claude.ai/code/artifact/d75f85e5-beca-42e8-bf2d-548fdca38d23 (three lanes: Keystatic → live; branch → preview → PR; "Suggest a change" → GitHub issue → PR; options A/B/C; build checklist; meeting agenda).
- Read Gemini meeting notes (`Ben _ William - 2026_08_28 15_00 EDT - Notes by Gemini.md`, untracked in repo root). Published a 10-question verification artifact for Ben to answer by comment: https://claude.ai/code/artifact/d34ef03b-cbd0-427a-8a5e-3ddbcae0fc57
- Located the "AI phrase" Billy complained about: hardcoded CtaBand on every counseling page, `src/pages/counseling/[slug].astro:47-50` — "This doesn't fix itself. But it does fix." (Not Billy's wording; not editable by him.) CtaBand default is "Ready when you are" (`src/components/CtaBand.astro:7-8`).

## Decisions made
- Change requests land in GitHub Issues (label `billy-request`), not email — so Claude Code/a scheduled agent can work them into PRs.
- Analytics for Billy: Umami Cloud free tier + public share link (cookie-free, no consent banner). Vercel Analytics stays for Ben.
- Tone for Billy/Ben-facing artifacts: pragmatic, direct, no cutesy slogans (Ben rejected a tagline headline).
- Keep Billy's financial details/client counts from the notes out of any artifact.

## Current state
Nothing built. Repo untouched except `.claude/handoff/` and `.gitignore`. Untracked/uncommitted: `docs/HOW-IT-ALL-FITS.md`, `docs/BILLY-SEARCH-CONSOLE.md`, `docs/Billy-Website-Guide.pdf`, modified `docs/LAUNCH-CHECKLIST.md`, and the Gemini notes .md in repo root (should move to `docs/` or be deleted after answers are captured).

## Open questions / risks
- Q8 in the questionnaire drives scope: Gemini says Billy wants an itemized invoice to "conclude the engagement." If that means closing the build phase, the lean finish is: remove/replace the CTA phrase, add Blair, ship Umami dashboard, refresh BILLY-GUIDE — and skip the Suggest-a-change widget/automation.
- Blair: brother, just passed NCE — is he joining the practice (bio/Team page) or just a photo + blurb on About? No schema field exists yet (`about` singleton, `keystatic.config.ts:87-109`).
- Gemini's "blog post on gay men counseling" is almost certainly mis-transcribed; confirm the topic.
- "Enable website features that improve site performance" is unclear.
- Billy's Jetpack baseline: May 91 visitors/259 views, June 95/183, July 107; inquiries 6/7/6/1 (May–Aug). He's worried the drop is the site move; Ben offered an SEO/transfer check.

## What's next
- Read comments on the questionnaire artifact (`Artifact action: comments`, url above) — Ben will answer ("grade") next session; may need the artifact reopened for him.
- Then execute per answers, starting with the same-day list in the workflow guide: fix BILLY-GUIDE URL/login, CTA phrase fix in `src/pages/counseling/[slug].astro`, Blair block in Keystatic + `src/pages/about.astro`, Umami script in `src/layouts/Layout.astro` + share link, Vercel preview protection off, commit untracked docs.
- Decide on Lane 3 build only after Q8 is answered.

## Focus for next session (you specified)
Ben will do the "grading" (answer the 10 questions) next session. Open/reopen the questionnaire artifact for him at the start: https://claude.ai/code/artifact/d34ef03b-cbd0-427a-8a5e-3ddbcae0fc57 — then read the comments and act on them.
