# joshey.io roadmap

Approved by Jose on 2026-12-27. This file is public (public repo, served by GitHub Pages).
Keep passwords, private case study details and employer information out of it.

Goal: show what Jose builds, not only a resume, while keeping the current design.
Run stages one at a time, each in its own thread, with Jose's go-ahead between them.

## Now

### Stage 1: Side projects and X

**Goal:** visitors can see the three side projects and find Jose on X.

**Scope**
- "Things I'm building" section right after Selected work, in the existing card style.
- Three cards: Crew Trading, Jobbot, Colorful Babe. Colorful Babe links to https://colorfulbabe.com.
- One page each for Crew Trading and Jobbot (what it does, why, how it looks), since both apps need a login.
- X link (https://x.com/josheyxyz) in the new section and the footer.
- Project facts added to the chat's copy of the resume in `worker/src/index.ts`.

**Done when**
- Jose has approved a sketch before the build, and the new wording before publishing.
- Cards, pages and links work on phone and desktop, in light and dark mode.
- Jobbot's page plays the demo video; Crew Trading's page has real screenshots.
- Merged to main and live, the chat Worker redeployed, and the chat answers a question about each project.

**Notes**
- Crew Trading and Jobbot are temporary names. Use name-neutral page addresses (such as
  `/projects/trading/` and `/projects/jobs/`) so a rename doesn't break links.
- Build with the temporary names. Ask Jose before merging whether to publish with them or wait.
- The Jobbot video is `jobbot-apply-from-phone.mp4` in the project library: 43 seconds, vertical
  1080x1920, 8 MB, with sound. Sampled frames show only a made-up applicant and companies. It shows the
  name "Jobbot", so it needs a new version after the rename. Don't autoplay it with sound.
- Crew Trading screenshots don't exist yet. They need someone logged in to the app; keep account
  details out of them. Describe it as signals in testing, with no profit or accuracy claims.
- Jose picked the rows layout (over cards), approved the wording and asked for a menu link on 2026-12-27.
- Built on `claude/project-thread-2tg6bp`. **Left:** Jose's Crew Trading screenshots (finished check, reasons
  behind a call, check on a phone), the go-live decision on names, merge, then the Worker redeploy.
- Crew Trading's row and page run without an image until the screenshots arrive: remove `build-plain` and
  `project-plain` when adding them.
- Jose revised the row wording, the Crew Trading decision and the chat notes on 2026-12-27. The "Explain the
  misses" card is left out until he has tested the nightly review with real calls; when it returns, remove
  `want-two` on `projects/trading/index.html` so the cards go back to three columns.
- The video on the site is a 2 MB copy without its silent audio track. The Jobbot row image doesn't show the name.
- Existing page copy is final. Add new copy; don't rewrite what's there. `DESIGN.md` is the visual authority.

## Next

### Stage 2: Password page

**Goal:** a private place for case studies that only people with a password can open.

**Scope**
- A separate Cloudflare Worker on Jose's own account (wrangler profile `joshey`), not the chat Worker.
- One password per company, each of which Jose can turn off alone. Limits on repeated guesses.
- Page text and images stored on Cloudflare, never in this repo. Passwords stored as Worker secrets or hashes.
- Built and tested with placeholder content, in the site's design.

**Done when**
- Without a password, neither the page nor a direct image address returns any content.
- Turning off one password locks out its holder, including anyone already signed in, and nobody else.
- The page is hidden from search engines, and the chat knows nothing about its contents.
- Jose has short steps for adding and turning off a password.

**Notes**
- Start on a workers.dev address. A joshey.io subdomain needs the domain's DNS moved from GoDaddy to
  Cloudflare, so treat that as a separate decision.

### Stage 3: First case study

**Goal:** one in-depth case study: problem, decision, screenshots, outcome.

**Waiting on Jose:** the topic and the source material.

**Done when**
- Jose has confirmed that sharing the material is allowed.
- Sensitive numbers, names and customer details are removed or altered, and labeled as altered.
- Jose has approved every word and image.
- It is live behind the password, with a card in Selected work that gives away nothing private.

## Ideas

- Final names for Crew Trading and Jobbot (2026-12-27). Once chosen: update cards, pages, chat and the Jobbot video.

- Change the contact email shown on the site (2026-12-27). Jose might; no new address yet. It is in the page, the
  project pages, the chat's error message and `worker/src/index.ts`.
- Rework the project wording later (2026-12-27). Jose is happy with it as a starting point.

## Done

- 2026-12-27: Planned the side projects, X link and password-protected case study.
