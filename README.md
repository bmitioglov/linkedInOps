# linkedin-ops

A minimal, chat-driven **LinkedIn** job-search workflow for [Claude Code](https://claude.com/claude-code).

You paste a LinkedIn job URL. Claude reads your CV, fetches the JD, scores the fit, and asks which roles you want a tailored, ATS-friendly PDF resume for. When you say "applied," it tracks it. That's the whole product.

No subagents, no batch runners, no scan portals — just a chat loop, three markdown files, one PDF generator, and an HTML template. Built around LinkedIn (URL normalization, dedup, the example flow) but other public job boards (Greenhouse, Lever, Ashby, company pages) work too.

---

## The full flow

The project has **six stages**. Stage 1 is one-time setup. Stages 2–6 are a loop you run as often as you want — once a week, once a day, whatever fits your search.

### Stage 1 — Setup (one-time, ~5 min)

**You:** clone the repo, install dependencies, open Claude Code, type `/start`.

**Claude:** walks you through creating `cv.md` (your real CV) and `config/profile.yml` (target roles, comp floor, contact info). Auto-creates the empty tracking files. Asks for confirmation between steps and won't proceed until both files have your real content (not Jane Smith placeholders).

**State after:** workspace is ready. Skip this stage on every future session.

### Stage 2 — Hunt (collect URLs)

**You:** open [linkedin.com](https://www.linkedin.com), click **Jobs** in the top nav, search and filter for roles you're interested in, click into each one, and copy the URL from your browser's address bar. Collect 5–20 in any notes file.

**Claude:** nothing yet — this stage happens in your browser.

You don't need to clean URLs. A pasted address like `linkedin.com/jobs/search-results/?currentJobId=4404776675&eBP=...&refId=...&keywords=...` is fine; Claude strips the tracking junk before fetching.

### Stage 3 — Score (you paste, Claude evaluates)

**You:** paste your URL list (one per line) into Claude Code and say "evaluate these."

**Claude:**
- Normalizes each URL → canonical `linkedin.com/jobs/view/{ID}/`
- Dedups against `applied.md`, `rejected.md`, `in-flight.md` — if you've seen this URL before, it reports the prior outcome and skips re-scoring
- Fetches the JD via `WebFetch` (LinkedIn server-renders postings for SEO, so a plain HTTP fetch returns the full description)
- Scores 1.0–5.0 against your `cv.md` and `profile.yml` across five dimensions: CV match, archetype fit, comp, cultural/company, red flags
- Appends each row to `data/in-flight.md` with status `Evaluated`
- Renders a table sorted by score, with a "why this score" column and a recommendation
- Asks: "Which ones do you want PDFs for?"

**State after:** `in-flight.md` has new rows; nothing else has moved yet.

### Stage 4 — Tailored PDF Gen (you pick, Claude generates PDFs)

**You:** tell Claude which scored roles deserve a tailored resume. Anything works: `"make PDFs for #1, #3, and #5"`, `"all above 4.0"`, `"top 3"`, `"just Acme"`.

**Claude:**
- For each pick: rewrites your CV's professional summary using JD vocabulary, picks 6–10 core competencies that match the JD, reorders work-experience bullets to lead with relevant ones, picks the top 3 most relevant projects
- Renders `output/cv-{your-name}-{company}-{role}-{date}.pdf` via headless Chromium using `templates/cv-template.html`
- Updates the row's status to `PDF Ready` with the PDF path filled in
- Moves the rest of the batch (the roles you didn't pick) from `in-flight.md` → `rejected.md` with a one-line reason

**Tailoring rule — never invent experience.** Claude only reframes what's already in your `cv.md`. It will not add jobs you didn't hold, companies you didn't work at, projects you didn't build, skills you don't have, or numbers you can't back up. Tailoring is reordering, emphasis, and JD-aligned vocabulary on top of your real history — nothing more. The PDFs that go out under your name are your real CV, every time.

**State after:** `in-flight.md` has only the picks (now `PDF Ready`); the rejects are in `rejected.md`.

### Stage 5 — Apply (you submit, then tell Claude)

**You:** open the LinkedIn posting (or the company's career page if there's an external apply link), attach the generated PDF, fill out the form, click Submit. Then come back to Claude Code and say `"I applied to Acme"`.

**Claude:**
- Finds the matching row in `in-flight.md` by company / role / URL
- Moves it to `data/applied.md` with status `Applied` and today's date
- Confirms the move

**Important:** Claude never clicks Submit. You always submit yourself. Telling Claude "I applied" is the only way the row moves to terminal state. This is intentional — the cost of an unwanted submission is far higher than the cost of one extra confirmation.

**State after:** row is in `applied.md`. Used for dedup forever — paste the same URL six months from now, Claude will say "already applied 2026-05-03."

### Stage 6 — Track (status check, anytime)

**You:** type `"status"` whenever you want to see what's still in flight.

**Claude:** shows two tables — your `Evaluated` queue (scored but no PDF yet) and your `PDF Ready` queue (PDF generated, waiting for you to apply). Plus your contact block ready to paste into application forms (GitHub / Portfolio / LinkedIn). Doesn't show `Applied` or `Rejected` — those are terminal; grep `data/applied.md` or `data/rejected.md` if you want history.

---

### State machine

```
              user pastes LinkedIn URL(s)
                         │
                         ▼
                    [Evaluated]   ◄── data/in-flight.md
                         │
            ┌────────────┴────────────┐
            │                         │
       user picks                user drops
            │                         │
            ▼                         ▼
       [PDF Ready]              [Rejected]   ◄── data/rejected.md
            │
       user applies
            │
            ▼
        [Applied]                      ◄── data/applied.md
```

Three data files, all sharing this schema:
```
| # | Date | Company | Role | Score | Status | URL | PDF | Notes |
```

- `in-flight.md` — transient. `Evaluated` and `PDF Ready` rows live here.
- `applied.md` — terminal. Submitted applications. Used for dedup.
- `rejected.md` — terminal. Dropped or sub-threshold roles. Also used for dedup.

A row only ever lives in one file. The user controls every transition — Claude never auto-applies, never auto-rejects, never deletes a row.

### The loop

```
Stage 2 (Hunt) → Stage 3 (Score) → Stage 4 (Tailored PDF Gen) → Stage 5 (Apply) → Stage 6 (Track)
       ↑                                                                              │
       └──────────────────────────────────────────────────────────────────────────────┘
```

Repeat as often as you like. Dedup makes it safe to paste URLs you've already seen — Claude will tell you the prior outcome instead of re-scoring.

---

## Quick start (first-time users)

You need:
- [Claude Code](https://claude.com/claude-code) installed
- Node.js 18+ (for the PDF generator)
- ~5 minutes total

The whole setup is one command, then a chat with Claude.

### 1. Clone, install dependencies, and open Claude Code

```bash
git clone https://github.com/bmitioglov/linkedin-ops.git
cd linkedin-ops
npm install
npx playwright install chromium
claude
```

The Playwright install is ~150 MB; it's only used to render your tailored PDFs.

### 2. Type `/start` in Claude Code

Inside the Claude Code REPL:

```
/start
```

That's it. Claude takes over from here. It will:

- Check what's set up and what's missing
- Auto-create the empty tracking files (`data/in-flight.md`, `applied.md`, `rejected.md`)
- Walk you through creating `cv.md` (your CV — Claude tells you what to put in it, then waits for you to edit it)
- Walk you through `config/profile.yml` (target roles, comp, contact info)
- Verify everything is clean
- Show you exactly how to grab job URLs from LinkedIn

You confirm "done" between steps. Claude won't move on until each piece is ready.

### 3. Collect LinkedIn URLs

When `/start` finishes, it shows you how to get URLs from LinkedIn:

1. Open [linkedin.com](https://www.linkedin.com) and click **Jobs** in the top nav
2. Search/filter for roles you're interested in
3. Click any job to open the listing, then copy the URL from your browser's address bar
4. Collect 5–20 URLs in any notes file. Don't bother cleaning them — pastes like
   ```
   linkedin.com/jobs/search-results/?currentJobId=4404776675&eBP=...&refId=...&keywords=...
   ```
   work fine. Claude strips the tracking junk before fetching.

### 4. Paste the list and ask Claude to evaluate

Back in Claude Code:

```
evaluate these:
https://www.linkedin.com/jobs/view/4404776675/
https://www.linkedin.com/jobs/view/4385308594/
https://www.linkedin.com/jobs/search-results/?currentJobId=4309915049&...
```

Claude will fetch each posting, score it against your `cv.md` and `profile.yml`, and render a sortable table with score, "why this score," and a recommendation. Then it asks which ones you want a tailored PDF resume for. From there the workflow takes over — see the example session below.

---

## Example session

```
you   > https://www.linkedin.com/jobs/view/1234567890/

claude> [normalizes URL, fetches JD, scores, appends to in-flight.md]

        | # | Score | Company | Role             | Location | Why this score                                      | History  | State     |
        |---|-------|---------|------------------|----------|-----------------------------------------------------|----------|-----------|
        | 1 | 4.5/5 | Acme    | Staff Backend Eng | Remote  | Direct Kafka + distributed match. Comp clears floor | No prior | Evaluated |

        Above 4.0 review threshold: Acme
        Recommend: apply now: Acme

        Which ones do you want PDFs for?

you   > Yes, make a PDF for Acme

claude> [tailors cv.md → /tmp/cv-...html, runs generate-pdf.mjs]

        | # | Score | Company | Role             | Location | URL                                            | PDF                                            |
        |---|-------|---------|------------------|----------|------------------------------------------------|------------------------------------------------|
        | 1 | 4.5/5 | Acme    | Staff Backend Eng | Remote  | https://www.linkedin.com/jobs/view/1234567890/ | output/cv-jane-acme-staff-backend-2026-05-03.pdf |

        GitHub: github.com/janesmith
        Portfolio: janesmith.dev
        LinkedIn: linkedin.com/in/janesmith/

you   > applied to Acme

claude> Moved Acme Staff Backend Eng to applied.md. Good luck!
```

You can paste the messy LinkedIn URLs straight from your browser too — long ones with `?currentJobId=…&eBP=…&refId=…&trackingId=…&keywords=…` get normalized to the canonical form before fetching.

---

## File map

```
linkedin-ops/
├── CLAUDE.md                          # Operator instructions — Claude reads this
├── README.md                          # This file (for humans)
├── .claude/commands/start.md          # The `/start` slash command — guided onboarding
├── cv.template.md                     # CV template (Jane Smith placeholder content)
├── cv.md                              # Your real CV (gitignored — `/start` helps you create this)
├── config/
│   ├── profile.template.yml           # Profile template
│   └── profile.yml                    # Your real profile (gitignored — `/start` helps you create this)
├── data/
│   ├── *.template.md                  # Empty schemas
│   ├── in-flight.md                   # Active queue (gitignored, auto-created by `/start`)
│   ├── applied.md                     # Submitted (gitignored)
│   └── rejected.md                    # Dropped (gitignored)
├── templates/
│   └── cv-template.html               # Single-column ATS-friendly HTML template (used for PDFs)
├── fonts/                             # Self-hosted DM Sans + Space Grotesk (woff2)
├── generate-pdf.mjs                   # HTML → PDF via headless Chromium
├── output/                            # Generated PDFs (gitignored)
└── package.json
```

Anything personal (CV, profile, tracking history) is gitignored. The `*.template.*` files are the only versions tracked in git, so you can safely fork this repo without leaking your data.

---

## Customizing

### The PDF template

`templates/cv-template.html` is a single-column, ATS-friendly resume. Two fonts (DM Sans, Space Grotesk) are self-hosted in `fonts/`. The placeholders (`{{NAME}}`, `{{SUMMARY_TEXT}}`, `{{COMPETENCIES}}`, etc.) are filled in by Claude per role — Claude doesn't run a templating engine; it just writes a customized HTML file to `/tmp/` and pipes it through `generate-pdf.mjs`.

To change the visual design, edit the CSS in `cv-template.html`. To change what Claude fills in, edit the workflow in `CLAUDE.md` (Section 3, "User picks PDFs → generate").

### The scoring rubric

Defined in `CLAUDE.md` Section 1c. The five dimensions (CV match, archetype fit, comp, cultural/company, red flags) and the 1.0–5.0 scale are deliberately simple. Tweak the thresholds and the policy rules (e.g., "location is not a red flag" — a hard rule because the user pre-vetted location before pasting).

### The data schema

Defined in the data files themselves. If you want extra columns (referrer, follow-up date, salary stated), add them to all three files and update the column descriptions in `CLAUDE.md`.

---

## Why this design

**One interface (chat).** Reading status takes one message. Adding a role takes one paste. Generating a PDF takes one sentence. There's no UI to maintain because there's no UI.

**Markdown is the database.** Three files. Diffable, greppable, portable, version-controllable if you want to fork privately.

**The user owns every transition.** Claude never clicks Submit, never auto-rejects, never moves a row without being told. The cost of an unwanted application is far higher than the cost of one extra confirmation.

**No retraining required.** Update `cv.md` once, and every future score and PDF tailoring uses the new content. No vector DBs, no embeddings, no fine-tuning.

**LinkedIn-first, not LinkedIn-only.** The URL normalization, dedup heuristics, and example flows are tuned for LinkedIn — that's where most user pastes come from. Greenhouse, Lever, Ashby, and company career pages go through the same `WebFetch` path and work without changes.

---

## Privacy & ethics

- Your CV, profile, and tracking files are gitignored. They never leave your machine unless you publish them yourself.
- Claude fetches public LinkedIn postings via plain HTTPS. It does not log into LinkedIn, does not use your cookies, and does not interact with application portals on your behalf.
- The `demographics` block in `profile.yml` exists so Claude can prefill EEO/self-ID dropdowns when *you* ask it to. Leave it blank to decline.
- The repository ships no analytics, no telemetry, no network calls beyond the PDF generator's headless Chromium fetching fonts from disk.

---

## Troubleshooting

**`npx playwright install chromium` failed.** Free up disk space (the install is ~150 MB). On Apple Silicon, ensure Rosetta is set up if your Node was built for x64.

**`generate-pdf.mjs` complains about fonts.** The script rewrites relative `./fonts/` URLs to absolute `file://` paths so headless Chromium can resolve them. If you moved the fonts directory, update the `fontsDir` resolution in `generate-pdf.mjs`.

**Claude isn't following the workflow.** It only reads `CLAUDE.md` from the project root when launched there. Make sure you ran `claude` from inside `linkedin-ops/`, not from your home directory.

**`WebFetch` returned a login wall for a LinkedIn URL.** Rare — usually happens for recruiter-private or region-locked postings. Open the page in your browser, copy the JD text, and paste it into chat; Claude will score it the same way.

---

## License

MIT. Fork it, change it, ship it.
