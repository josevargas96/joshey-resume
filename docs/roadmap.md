# joshey.io roadmap

Approved by Jose on 2026-12-27. This file is public (public repo, served by GitHub Pages).
Keep passwords, private case study details and employer information out of it.

Goal: show what Jose builds, not only a resume, while keeping the current design.
Run stages one at a time, each in its own thread, with Jose's go-ahead between them.

## Now

Nothing running. Stage 2 can start when Jose gives the go-ahead.

## Next

### Stage 1 follow-up: Crew Trading screenshots

In [PR 51](https://github.com/josevargas96/joshey-resume/pull/51), waiting for Jose's review: the check page, a full
SPY check and the daily watchlist table on `/projects/trading/` (`.shot` figures). No phone shot for now, because the
app's "Why" column gets cut off on a phone. The homepage row stays text only (`build-plain`), and so does the page intro
(`project-plain`).

- The watchlist table is scored by rules alone; the check is the AI's. Keep their captions apart.
- The "Explain the misses" card is left out until Jose has tested the nightly review with real calls. When it
  returns, remove `want-two` on that page so the cards go back to three columns.
- Describe the app as signals in testing, with no profit or accuracy claims.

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

- Final names for Crew Trading and Jobbot (2026-12-27). Once chosen: update rows, pages, chat and the Jobbot
  video, which shows the old name. Page addresses don't use the names, so they stay the same.
- Change the contact email shown on the site (2026-12-27). Jose might; no new address yet. It is in the page, the
  project pages, the chat's error message and `worker/src/index.ts`.
- Rework the project wording later (2026-12-27). Jose is happy with it as a starting point.

## Done

- 2026-12-27: Planned the side projects, X link and password-protected case study.
- 2026-12-27: Side projects section, project pages, X links and chat notes went live
  ([PR 50](https://github.com/josevargas96/joshey-resume/pull/50)). Published with the temporary names.
  Project facts live in both the pages and `worker/src/index.ts`; merging doesn't update the chat, so redeploy it too.
