# OrganizeDecore

Home organization blog — small spaces, study desks, student living, decluttering systems, and printable organization tools. US audience, English, US spelling ("organization").

## Stack

- **Plain static site:** HTML + one CSS file + a tiny bit of JS (mobile nav toggle, footer year). No build step, no framework, no dependencies, no backend.
- **Files:** `index.html` (homepage), `styles.css`, `articles/` (one HTML file per article), `images/`, `robots.txt`, `sitemap.xml`.

## Deploy target (separate later step — not done here)

- **GitHub repo + Cloudflare Pages.** Push this folder to a new GitHub repo, connect it to Cloudflare Pages, and the site goes live on a free `*.pages.dev` address.
- Canonical URLs in the site currently point to `https://organizedecore.com/` as the planned address. Update them if the Pages project name differs.

## Domain

- **Site name is now OrganizeDecore** (Luffy's order, 30 Nov 2026, 22:41 — replaces "The Organized Nest"). Spelling is "Decore" with an e — do not "correct" it.
- **organizedecore.com is AVAILABLE** (RDAP-verified 30 Nov 2026: HTTP 404, not registered). NOT bought yet — any purchase needs guardian approval (paid).
- The old name's domain theorganizednest.com is TAKEN (registered 2016-02-05) — that name is dropped entirely.
- The site goes live on `*.pages.dev` first; the custom domain is added later once bought.

## What is live in this build

- Homepage with hero, 5 pillar cards, latest-articles list.
- **Day 1 article (live):** "How to Organize Your Study Desk for Better Focus" — `articles/day-01-organize-study-desk.html` (primary keyword: desk organization ideas for students). Featured image: `images/featured-study-desk.jpg` (1280×1920, vertical, generated).
- SEO on every page: title, meta description, canonical, Open Graph, WebSite + Blog JSON-LD (homepage), BlogPosting JSON-LD (article). Site name in JSON-LD is "OrganizeDecore" — never a host name.
- `robots.txt` + `sitemap.xml` (homepage + Day 1 article only).

## What is still missing

- **Articles 2–30** from the 30-day plan (`~/workspace/pinterest-blogging/Content-Calendar/30-day-plan.md`). Homepage lists Days 2–7 as "Coming soon" placeholders with no dates; Days 8–30 are only mentioned in the series note. Add each article file + its sitemap entry as it is published.
- **Pinterest Business account** — Luffy does not have one yet; creating it is his tap. Then create the 5 boards (Small Space Organization Ideas, Study Desk Organization, Declutter & Organize Your Home, Kitchen & Pantry Organization, Free Organization Printables) and the pins.
- **Newsletter signup** — the homepage has a "coming soon" note only, no form, no backend.
- **Printables (PDFs)** — the Day 7 / Day 21 / Day 22 / Day 24 / Day 26 printable posts need real PDF files; none exist yet.
- **Domain** — see above.
- **Analytics / Search Console** — not connected yet.

## Local preview

Open `index.html` in a browser, or serve the folder with any static server (e.g. `python3 -m http.server` from this folder). Links are root-relative (`/styles.css`, `/articles/...`), so they work when served from the site root.
