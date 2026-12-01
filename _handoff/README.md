# Website handoff (as of 2026-11-30)

Everything Claude Code needs to keep working on tidyedits.com. Rules and the page map are in
`../CLAUDE.md`; this file is the status. Update it when things change.

## What's live

| When | PR | What |
|---|---|---|
| 2026-10-21 | first commits | Site launched on GitHub Pages, GoDaddy DNS pointed at it, quote form via FormSubmit (activated) |
| 2026-10-22 | #1 | "Give $25, get $25" referral band, `?ref=Name` link, "Referred by" quote field |
| 2026-10-22 | #2, #3 | Scroll animation, then full-screen 3D scroll film homepage (three.js) |
| 2026-10-23 | #4 | Polish, "all types of cleaning" copy, spray-bottle favicon |
| 2026-10-23 | #6 | Digital business card at `/card/` (+ vCard, QR) |
| 2026-10-25 | #8 | `/thank-you/` booking confirmation; quote form redirects there |
| 2026-10-25 | #9 | Crew clock-in at `/crew/` |
| 2026-10-26 | #10 | Logo/favicon + schema so Google can show the logo in search |
| 2026-10-26 | #11 | 8 service pages, 8 town pages, 4 checklists, hubs, `/plan/` "Plan your clean" lead magnet, answer-first Q&As (replaced #5) |
| 2026-10-27 | #12 | Titles/descriptions trimmed to fit Google |
| 2026-10-28 | #14, #15 | Homepage briefly swapped to a basic page, then the 3D homepage put back. Basic version is in history at commit `731d082` if ever wanted again |
| 2026-10-28 | #16 | 24 s premium brand film on the homepage (`assets/film/`) |
| 2026-11-14 | #21, #22 | Hero video + scroll film remade as real video (`assets/hero/`, `assets/scroll/`), three.js removed |
| 2026-11-15 | #24 | Yessi: "make my website go back to its original". Undid #21/#22: homepage back to the 3D scroll film + brand film exactly as at #18 (`b1edba5`), `assets/hero/` and `assets/scroll/` removed. The video version is in history at `71f7171` if ever wanted again |
| 2026-11-23 | #26 | Site review: merged old PR #13 (three.js loads after page load, lighter idle 3D, async fonts, small logo, contrast fix, holiday checklist, "Text" button). Call bar no longer wraps "Free quote" on phones. New 1200x630 link-preview image `share.jpg` on every page (large card). Branded `404.html` (built by `_build/build.py`). Audit: 26 pages, no broken links, no console errors, no sideways scroll at 390px, quote form reaches /thank-you/ |
| 2026-11-23 | (this PR) | "Past jobs" section on the homepage (`#work`, nav link): 9 real jobs from Yessi's Gmail and records (invoices, proposals, Helen's Google review), described by job type and town only, no client names or prices; Helen's review quoted word for word. Add new jobs there as they finish (photos welcome) |
| 2026-11-30 | (this PR) | Speed-to-lead (from UpFlip "$62k/month cleaning business" lessons): quote form and `/plan/` send an instant FormSubmit `_autoresponse` email to the customer (only when they give an email), signed Yesenia Ventura, pushing call/text 857-753-5593 and photos. New "How often?" field on the quote form (weekly / every other week / monthly / once) to steer toward recurring work. Plan text lives in `_build/plan.py` |

## Open pull requests (waiting for Yessi to tap Merge)

- **#7 `/review` customer review page** (branch `claude/project-thread-kclur1`). Stars + review form to FormSubmit, opt-in to show on site. `GOOGLE_REVIEW_URL = ""` in `review/index.html`: paste Yessi's Google review link there when she sends it. After merge: link it from the homepage footer. Old branch, may need updating from main first.
- **#17 `/office` login door page** (branch `claude/project-thread-mlx39s`). Branded page with "Sign in to the Office" (the private Office app on claude.ai) + crew clock-in link, "Office login" in the footer, noindex.

- **#19 10k-websites upgrade** (branch `claude/project-thread-f2qz0n`). Superseded: everything in it is included in the scroll film PR below. Close #19 after that one merges.
- **10k-websites finish: scroll film** (branch `claude/project-thread-m6z2wc`, includes all of #19). From #19: "Hold to wipe" moment on the standard section, self-drawing step lines in "How it works", faint paper grain, `overflow-x: clip`, tab-hidden animation pause. New: on wide screens the brand film is a scroll film (the skill's signature): the section pins full-screen and scrolling down plays the film forward, scrolling up plays it back (`assets/film/tidy-edits-film-scrub.mp4`, 5.9 MB, keyframe every 8 frames, fetched as a Blob only when near). Phones, touch tablets in portrait and reduced motion keep the film that plays on its own (the skill's five gates, re-checked live). If the scrub file fails to load it falls back to the normal film. Skipped the skill's paid Higgsfield video and Hostinger hosting (site stays free on GitHub Pages).

## Open to-dos (most need Yessi)

1. **Enforce HTTPS** in repo Settings > Pages (one checkbox, Yessi). Right now `http://` doesn't redirect to `https://`.
2. **Google Search Console**: Yessi adds a URL-prefix property for `https://tidyedits.com/` with the "HTML tag" method and sends the tag; Claude adds the meta tag to every page (no DNS change). Then submit the sitemap and request indexing. Bing Webmaster can import from it after.
3. **Google Analytics (GA4)**: needs Yessi's `G-` measurement ID. Not set up.
4. **Google review link** for the `/review` page (from the Google Business Profile app, "Ask for reviews").
5. **Website AI chat**: a Cloudflare Worker using free Workers AI (Groq backup) is drafted but not deployed. Needs Yessi's free Cloudflare account. Key never goes in site code.
6. **Real photos**: no job photos on the site yet. When Yessi sends before/after photos, add a proof/gallery section (and a before/after slider idea from the original plan).
7. **Directory links**: add each listing URL (Yelp, Nextdoor, Google Business, etc.) to the schema `sameAs` list in `index.html` as they go live.
8. Testimonials strip on the homepage once opted-in reviews come in from `/review`.

## Decisions Yessi has made

- 2026-11-15: back to the original 3D scroll-film homepage + brand film (she undid the 2026-11-14 hero video / video scroll film). Video version kept at `71f7171`. Earlier she kept the 3D homepage (she flipped to a basic page and back on 2026-10-28; if she asks again, show a phone screenshot of each and ask once which).
- Stay free: no paid AI, no paid site builders. FormSubmit for forms.
- No street address, no PO box. "Milton, MA" only.
- She likes big, full-screen, motion-heavy design (not small widgets), but always in the neutral palette.

## Lessons from past work

- Uploaded website skills (like 10k-websites) assume paid AI video + new hosting. Take their free craft (interaction, motion, copy checks) and keep GitHub Pages.
- Higgsfield "unlimited trial" generations do not work from Claude Code sessions (only Claude chat, Cowork, ChatGPT); from here every generation costs credits, so none were made. If Yessi makes a hero video in Claude chat, re-encode it for scrubbing with `ffmpeg -g 8 -keyint_min 8 -crf ~30 -an` and swap `data-scrub` on `#bf-video`.
- A rAF hold loop must not stop on its first frame (dt is 0, so progress is still 0): only stop at 0 when not holding.

- Test with `python3 -m http.server` (not `file://`) and Playwright; `html` has smooth scrolling, so wait ~800 ms after scrolling before screenshots.
- Stub `formsubmit.co` in Playwright to test forms offline.
- Lighthouse works via `npm i lighthouse` with Chromium; headless WebGL inflates blocking time, judge LCP/FCP instead.
- For web video: light denoise + CRF ~27, 30 fps keeps files 2-4 MB.
- Higgsfield free-trial (unlimited) generations only work in Claude chat / Cowork / ChatGPT, not Claude Code. Have Yessi generate there and send the files.
- This PC has no Python; a tiny Node static server with Range support works for testing video seeking.
- The app preview pane freezes animations when it is hidden, so the scroll film looks stuck there. Test with headless Chrome over the DevTools protocol (Node 22+ has WebSocket built in): real phone emulation, live reduced-motion flips, and blocking the film URL.
- Scroll film engine (2026-11-14 review against the 10k-websites skill + design skills): film fetched whole as a Blob, frame-rate independent easing, one seek in flight (uses `video.seeking`), loop rests off screen, reduced motion honored live both ways, poster carries the section if the film fails. On desktop the film sits on the right 74% with a solid text side so words pass contrast in light and dark.
- Old Google favicon/snippet = not recrawled yet; the fix is Search Console "Request indexing", not code.
- Yessi's short messages can change direction fast; act quickly, keep both versions, confirm live in one line.
