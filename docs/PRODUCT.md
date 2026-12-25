# Weavenly — product overview

**Weavenly** is a privacy-first, local-first **job-hunt CRM**. Live at [weavenly.app](https://weavenly.app).

## What we're building

A job search is a pipeline: **find** roles → **tailor** your résumé → **fill** the application → **track** it.
Weavenly runs that pipeline **on your own machine**: your résumé, answers, mail and history never leave
your computer. AI runs on what you already have: your ChatGPT or Claude plan (sign in with ChatGPT, or the
Claude Code you installed), your own Anthropic or OpenAI key, or a local Ollama model. We never proxy the
calls, never pay a margin on tokens and never see your data. It's **free**, licensed AGPL-3.0.

- **Roles** — up to nine roles ("Frontend Engineer", "Product Designer", …), each with its target titles,
  its résumé, its color and its job search. Switch with a two-finger swipe on the sidebar or Ctrl+1…9; the
  extension's open panel follows.
- **Find** — every 3 hours (a setting) the app downloads a public index of open jobs (Greenhouse, Lever, Ashby,
  Workable, SmartRecruiters, Recruitee, Personio, Teamtailor, Breezy, Pinpoint, BambooHR, Rippling, Workday,
  iCIMS, Taleo, SuccessFactors, Jobvite, Oracle Cloud and Eightfold boards, built by `backend/`) and reads five remote job boards, then matches them to each role
  **on your computer**. The best show up under **Found** on the Jobs page; AI rates up to 10 new ones per
  role per day (a setting; 0 turns it off). Under each US job a line says what the employer filed for
  **H-1B** and green cards: filings for this kind of role in the job's state, the usual wage level and the
  median wage offered, from the U.S. Department of Labor's quarterly files (hidden if you don't need
  sponsorship). It shows in Found, under saved jobs (list, board, the job's page) and Home's jobs; a
  company's panel shows its filings for every role. The extension's panel shows the same line on a US job's page.
  Found has two filters: jobs posted in the last 2 days, and US jobs only from employers that filed for H-1B or
  a green card. The site's job pages (`weavenly.app/jobs`, `/companies`) list the index's open US jobs by area,
  state and company, each list beside a panel with the job's details, its pay when the
  employer states it, and its description, read through our jobs API (`?job=<key>`, never indexed). The lists load more
  jobs as you scroll and filter by words, place, area, level, work mode, pay, date and H-1B sponsors. Under them is the
  box that connects your AI agent, with the app as the other way; "Open in the app"
  (`weavenly://job`) saves the job in the app and opens it, and with the extension each job shows the person's fit.
  `weavenly.app/internships` searches the open US internships and entry-level jobs with the same filters, in the
  visitor's browser; a search keeps its address, so a career center can send students to it.
- **People you know** — give the app the file of your connections that LinkedIn lets you download, and jobs
  show who you know at their company, in Jobs and in the extension's panel. "Draft a message" writes a short
  note about the team and a referral for you to copy. The list stays on your computer; the app never signs in
  to LinkedIn and never sends a message.
- **Tailor** — an LLM rewrites your summary, bullets and skills to match the job **truthfully** (a job's
  keyword is woven in only when your résumé already grounds it, as written or through what it names: Scrum
  shows Agile, Git version control; the missing ones are listed, and the ones you tick as yours go into your
  résumé and it is tailored again) and
  shows a before/after **diff**. A **résumé library** keeps several versions and picks the best fit per job
  (you can override). No AI? A deterministic reorder/emphasis fallback still runs. Renders to PDF and DOCX.
- **Fill** — the browser extension fills application forms on any site (24 site adapters plus a generic
  engine), field by field where you can see it: the page glides to each field, which glows with a check. On a
  job's page without a form it offers only to create a résumé for that job, shows the match and marks in the
  job's text the terms your résumé has and lacks; on a job none of your roles fits it shows no panel unless you
  click its icon; on a sign-in step before an application it only asks you to
  sign in; on Workday's "Start Your Application" it suggests Apply Manually, and once you fill the first
  step, each step you reach with Save and Continue fills itself; on a form for a different job it asks which résumé to attach (the original or the best ready one). The AI answers the
  form's questions from your résumé, except a short legal list (consents, date of birth and ID numbers,
  criminal record, right to work and visas, race and gender), which it asks you. Every fill is kept in the
  job's history. **You always click Submit.**
- **Apply queue** — pick several jobs and press "Apply one by one": the app saves them, makes a résumé for
  each ahead of time and names the next one; the extension fills each queued job's form by itself and offers
  the next job once one is sent. You check every form and press Submit.
- **Track** — jobs move through Saved → Applied → Interview → Offer → Closed. An application sent while the app
  is closed is kept by the extension and recorded, with the time it was sent, once the app is open again. Mail is read over IMAP with an
  app password (Gmail, Yandex, Mail.ru, iCloud, Yahoo, each set up step by step with pictures, or any server) and sorted **mostly by heuristics**
  (sender domain, ATS patterns, keywords), with the LLM only on the uncertain cases. The inbox has tabs for
  interviews, replies, results, recruiters, mail not linked to a job yet, and **suspicious** mail (fake
  recruiters are kept apart and never change a job). A rejection for a job you applied to, even from a hiring
  system's shared address (Greenhouse, Lever, Ashby, Workday), closes the job and shows a notification. An
  interview invite for a job you applied to elsewhere (LinkedIn, by email, through an agency) becomes that job
  at Interview, with its description looked up and a short **interview prep**: what the company is, what the
  round covers and what to have ready, what to ask, and the steps to an offer. **Follow-ups** come drafted: your AI
  fills in why this job and what you talked about, an email with a bracket left in it can't be sent, and the
  address is whoever at the company wrote about the job, or one the posting lists (never a guessed one). Also
  interview transcripts and a **daily goal** (10 applications by default, a streak that survives weekends, one
  evening reminder).
- **Your AI assistant** — off until you turn it on in Settings: then Claude Desktop or Claude Code on your
  computer can read your job search (jobs, résumés, found jobs, follow-ups, the daily goal) through a local,
  read-only server. It never gets your passwords, keys, About you, form answers or the text of your emails.

The app speaks English and Russian.

## The pieces

Five repos: the root `weavenly` and four submodules.

| Dir | What it is | Stack |
|-----|------------|-------|
| **`app/`** | The product — desktop app for macOS, Windows and Linux; also runs the local server the extension talks to. | Electron + React + Vite + TS |
| **`extension/`** | Browser extension that fills application forms from your résumé, published in the Chrome Web Store. | MV3 + esbuild + TS |
| **`frontend/`** | The site, weavenly.app, in English and Russian: a home page about what a person's AI agent can do with our data, the app on its own download page, English H-1B sponsor pages built from the published data, English job pages by area, state and company built from the job index, a dated, sourced H-1B rules page and the weekly hiring report. | Astro, plain CSS |
| **`backend/`** | The public job index builder (runs every 4 hours in GitHub Actions, publishes static files), the H-1B data builder (monthly), the weekly hiring report, a free jobs API and MCP server over the index for people's AI agents, and a magic-link sign-in API the app doesn't use. | TS, Cloudflare R2, Workers + D1; Fastify + Postgres |

The desktop app and the extension talk over a **local** server (`127.0.0.1:9217`) — nothing routes through
a cloud. The job index is the same files for everyone; what a person searches for never leaves their
computer.

## Money

The app and the extension are **free**. There is **no paid feature**: everything runs on your own machine
and your own AI plan or key, so there's nothing to host and nothing to charge for. No ads, no data sale. If
an optional hosted convenience (a managed AI key for people who don't want to connect their own) is ever
added, it stays optional and the local app remains free. That restraint *is* the product.

## Brand & feel

The app's look: white cards on a soft cool gray, ink text, a deep indigo accent, and each role's color
(lavender, coral, peach, sand, sage, sky, periwinkle, slate, sunset) carrying the window frame and the
bands, under a faint film grain; Nunito for display text, the system font for the rest. The site borrows
it on warm paper, with the role colors on loud "stage" colors. The mark is the app's icon, never a letter: the hand-drawn "w" on the Lavender role's colors with the app's grain. Voice: direct, honest, plain — "your ChatGPT or Claude plan", "your email".
The site and the extension don't say "open source", "BYOK", "Companion" or "GitHub" (their tests enforce
it). The site's tokens are in [`../frontend/README.md`](../frontend/README.md), the extension panel's in
`extension/DESIGN.md`.

## Status

- **Desktop app** — v0.3.28, downloadable from weavenly.app (macOS 13+ on Apple silicon and Intel, signed
  and notarized; Windows and Linux unsigned), with in-app updates. See `launch-docs/release-checklist.md`.
- **Extension** — 1.0.17 (`extension/manifest.json`), public in the Chrome Web Store since 2026-10-19 (the store's own page says which version is live).
- **Job index** — built and published every 4 hours to `index.weavenly.app`.
- **H-1B data** — checked monthly, published to `index.weavenly.app/v1/visa/` when the Department of Labor
  has newer files that cover at least as much as the published data.
- **Hiring report** — every Monday, the jobs the index first saw in the week before, published to
  `index.weavenly.app/v1/report/` with ready LinkedIn and Threads posts, and shown at `weavenly.app/hiring-report`.
- **Jobs API and MCP** — live at `api.weavenly.app` since 2026-12-21 (`backend/api/`): free, no key, limited per
  address. Its data comes from the job index workflow after each build. People's agents reach it through the
  remote MCP, the npm package `@weavenly/mcp` (0.2.0 since 2026-12-22) or the Claude Code plugin with five skills
  (profile, find jobs, the market and companies, apply, résumé), all in the public repo `wkkkis/weavenly-agent`; `weavenly.app/agent.md`
  sets an agent up in one prompt and `weavenly.app/developers` describes the API.
- **Sign-in API** — exists in `backend/`; nothing in the app needs an account.

Work happens on feature branches merged into `main`; designs and plans are dated documents in
[`superpowers/`](superpowers/). See [`../CONTRIBUTING.md`](../CONTRIBUTING.md).
