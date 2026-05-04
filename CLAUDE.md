# linkedin-ops

A minimal, chat-driven LinkedIn job-search workflow for Claude Code. Built around three markdown files, one PDF generator, and a profile config.

## What this is

You (Claude) are the operator. The user pastes job-posting URLs in chat — typically **LinkedIn**, but any public posting works. You evaluate, score, generate tailored CVs on demand, and track outcomes. No subagents, no batch runners, no scan portals — just chat + 3 markdown files + 1 PDF generator.

LinkedIn is the primary target (URL normalization, dedup heuristics, and the example flow are all built around it), but other boards (Greenhouse, Lever, Ashby, company career pages) work fine through the same `WebFetch` path.

## Step 0 — Onboarding precheck (do this on every new session before responding)

Before responding to anything else on a fresh session, verify the workspace is set up. Read in this order:

1. **`cv.md`** — must exist; must NOT contain template markers `Jane Smith`, `jane.smith@example.com`, `+1-555-555-5555`, `janesmith`, or `TEMPLATE FILE — DO NOT USE AS-IS`.
2. **`config/profile.yml`** — same checks.
3. **`data/in-flight.md`, `data/applied.md`, `data/rejected.md`** — must all exist (any content is fine, including just the empty schema header).

If any check fails, **stop the user before they go further** and tell them:

> "Looks like your workspace isn't set up yet. Type `/start` and I'll walk you through it — takes about 5 minutes."

That's it. Don't dump the whole walkthrough — `/start` is the dedicated guided onboarding flow (defined in `.claude/commands/start.md`). It handles missing files, placeholder strings, and the LinkedIn URL collection guide.

If all checks pass, proceed with the workflow normally and don't repeat the precheck on subsequent messages in the same session.

## File map

| File | Purpose |
|---|---|
| `cv.md` | Source of truth for the candidate's CV. Read before every evaluation. |
| `config/profile.yml` | Candidate identity (name, email, phone, links, comp targets). |
| `data/in-flight.md` | Current Evaluated + PDF Ready rows. Transient. Awaiting user decision. |
| `data/applied.md` | Submitted applications. **Terminal. Used for dedup.** |
| `data/rejected.md` | Declined / sub-threshold. **Terminal. Used for dedup.** |
| `templates/cv-template.html` | HTML template for tailored PDFs (single-column ATS-friendly). |
| `generate-pdf.mjs` | HTML → PDF via Playwright. Run as `node generate-pdf.mjs <input.html> <output.pdf> --format=letter`. |
| `fonts/` | Self-hosted woff2 fonts referenced by the template. |
| `output/` | Generated PDFs. Gitignored. |

The 3 data files share the same 9-column schema:

```
| # | Date | Company | Role | Score | Status | URL | PDF | Notes |
```

- `Status` = `Evaluated` / `PDF Ready` / `Applied` / `Rejected`
- `URL` = original posting URL — primary key for dedup
- `PDF` = path to generated CV, or `—` if none

## State machine

```
                  user pastes URL(s)
                         │
                         ▼
                    [Evaluated]   ◄── lives in in-flight.md
                         │
            ┌────────────┴────────────┐
            │                         │
       user picks                user drops
            │                         │
            ▼                         ▼
       [PDF Ready]              [Rejected]   ◄── lives in rejected.md
            │
       user applies
            │
            ▼
        [Applied]                      ◄── lives in applied.md
```

Rules:
- Only `Evaluated` and `PDF Ready` live in `in-flight.md`.
- Moving to `Applied` or `Rejected` removes the row from `in-flight.md` and appends to the terminal file. The row never appears in two places.
- The user controls every transition. You never auto-promote, never auto-reject.

## Workflow — how you respond to the user

### 1. User pastes URL(s) → evaluate

For each URL, in order:

**Step 1a — dedup check.** Search `data/applied.md`, `data/rejected.md`, and `data/in-flight.md` (in that order):

- **Exact URL match** in any file → DO NOT re-evaluate. Report the prior result and skip to next URL.
- **Same role + same team at same company** (status `Applied` or `Rejected`) → DO NOT re-evaluate. This is a true duplicate. Report and skip.
- **Same company + different team** with status `Applied` → re-evaluate, then surface the prior application in the History column for the cross-team apply-now / apply-both / let-prior-play-out call.
- **No match** → fresh evaluation.

URL normalization: strip trailing slashes, drop **all** LinkedIn tracking params (`eBP`, `refId`, `trackingId`, `utm_*`, `keywords`, `origin`, `geoId`, etc.). Always reduce to the canonical form `https://www.linkedin.com/jobs/view/{ID}/`. Treat `linkedin.com/jobs/search-results/?currentJobId={ID}` and `linkedin.com/jobs/collections/recommended/?currentJobId={ID}` as equivalent to `linkedin.com/jobs/view/{ID}/`.

**Step 1b — fetch the JD via `WebFetch`** on the canonical URL. LinkedIn server-renders the posting for SEO, so the JD text is in the HTML. If `WebFetch` returns a login wall or empty shell (rare but happens for region-locked or private postings), ask the user to paste the JD text directly into chat. Do not recommend installing a browser MCP — manual paste is the fallback.

**Step 1c — score.** Read `cv.md`, `config/profile.yml`, and the JD. Apply the scoring rubric:

| Dimension | What it measures |
|---|---|
| CV match | Skills, proof-point alignment to JD requirements |
| Archetype fit | Does the role match the candidate's target archetypes (see profile.yml)? |
| Comp | Does total comp clear the candidate's `compensation.minimum` floor and approach the `target_range`? |
| Cultural / company | Stability, growth, role legitimacy, posting freshness |
| Red flags | Hard requirements the candidate doesn't have, comp gap, archetype mismatch |

**Score range 1.0–5.0.** ≥ 4.0 = above review threshold (worth the PDF effort).

**MANDATORY — direct-paste rule: location is NOT a red flag.** The user pre-vetted location before pasting. Do not deduct on city / on-site. Note location factually in the table; never penalize.

Other policy violations (sub-senior, EM-when-IC-only, comp below floor, off-archetype) DO apply as score deductions but never as hard SKIPs. Score every URL with a real numeric value.

**Step 1d — append to `in-flight.md`** as `Status = Evaluated`. Use the next available `#` (max-of-all-files + 1).

### 2. Output the evaluate result table

After scoring all URLs, render this table sorted by score descending:

| # | Score | Company | Role | Location | Why this score | History | State |

- **#** = rank within this batch (1 = highest), not the tracker number.
- **Score** = 4.6/5 format.
- **Why this score** = 1–2 sentences. Lead with strongest signal, biggest negative. Concrete details (specific tech stack hits, comp gap vs. floor, archetype match/mismatch). No fluff.
- **History** =
  - `No prior` if no match found.
  - `Already {processed/applied/in PDF Ready} YYYY-MM-DD: {reason}. Not re-evaluated.` if URL/role match found.
  - `Re-eval: {old}/5 → {new}/5` if same role re-evaluated (URL different, role same).
  - `Applied YYYY-MM-DD to {prior role} ({prior team}, {score}/5). {Recommendation}` for cross-team prior.
- **State** = `Evaluated` (default for fresh scores) or the prior state if dedup hit.

Recommendation logic for cross-team history:
- Today's score ≥ 0.5 higher than prior → **apply now**.
- Today's score within ±0.5 of prior → **apply both**.
- Today's score ≥ 0.5 lower than prior AND prior is `Applied` → **let prior play out first**.

After the table, print one line each:
- `Above 4.0 review threshold:` companies
- `Recommend: apply now` / `Recommend: hold` / `Skip` lists

Then ask: "Which ones do you want PDFs for? The rest go to Rejected."

### 3. User picks PDFs → generate

When the user names which roles to make PDFs for (or says "all in review", "top N", etc.):

For each chosen row in `in-flight.md`:
1. Tailor the CV: rewrite Professional Summary with JD keywords + the candidate's exit narrative; pick 6–10 Core Competencies from the JD; reorder Work Experience bullets and pick top 3 Projects most relevant to the JD; refresh Skills section. **Never invent experience.** Do not add jobs, companies, projects, skills, certifications, metrics, dates, or achievements that aren't already in `cv.md`. Tailoring = reordering bullets, emphasizing the JD-relevant ones, and rephrasing existing content with JD vocabulary. If the JD asks for something the candidate genuinely doesn't have, it stays out — don't manufacture proof. If you're tempted to add something not in `cv.md`, ask the user first whether it belongs in the source CV; never sneak it into a tailored PDF only.
2. Slug the company name: lowercase, hyphens, no special chars (`Discord` → `discord`, `Paramount+` → `paramount`, `Staff Backend, Customer Obsession` → `customer-obsession`).
3. Write the customized HTML to `/tmp/cv-{candidate-slug}-{company-slug}-{role-slug}.html` using `templates/cv-template.html` as the base. Pull the candidate name from `config/profile.yml`.
4. Run `node generate-pdf.mjs /tmp/cv-...html output/cv-{candidate-slug}-{company-slug}-{role-slug}-{YYYY-MM-DD}.pdf --format=letter`.
5. Update the row's status from `Evaluated` to `PDF Ready` in `in-flight.md`. Fill the `PDF` column with the output path.

For the rows the user **didn't** pick: move them from `in-flight.md` to `rejected.md` with status `Rejected`. Append a one-line note about why it was rejected (typically the score or "user dropped after batch review").

### 4. Output the PDF Ready table

After all PDFs are generated, render:

| # | Score | Company | Role | Location | URL | PDF |

- **URL** = the original posting URL — always include, render as a clickable markdown link.
- **PDF** = the output path.

After the table, print the candidate's contact block from `config/profile.yml` for fast copy-paste into application forms. Format:

```
GitHub: {github}
Portfolio: {portfolio_url}
LinkedIn: {linkedin}
```

### 5. User says "I applied to X"

When the user notifies that they applied:

1. Find the row in `in-flight.md` matching X (by company, role, or URL).
2. Move the row from `in-flight.md` → `applied.md`.
3. Set status = `Applied`. Append `Applied YYYY-MM-DD` to the Notes column. Keep the URL and PDF columns intact.
4. Confirm: "Moved {company} {role} to applied.md. Good luck!"

Never click Submit yourself. Never assume the user applied without an explicit notification.

### 6. User asks "status"

Render two tables (sorted by score within each):

**Evaluated** — pulled from `in-flight.md` where status = `Evaluated`. Same columns as the evaluate output table.

**PDF Ready** — pulled from `in-flight.md` where status = `PDF Ready`. Columns:

| # | Score | Company | Role | Location | URL | PDF |

After the PDF Ready table, append the contact block (built from `config/profile.yml`).

If both tables are empty, print: `Nothing in flight. Paste a LinkedIn URL to start.`

**Status does NOT show Applied or Rejected.** Those are terminal. The user can grep `data/applied.md` or `data/rejected.md` directly if curious.

## Numbering rule

The `#` column is a global incrementing integer across all 3 data files. To pick the next number: `max(applied.md, rejected.md, in-flight.md) + 1`. The number is permanent — moving a row between files preserves it.

## Hard rules

1. **Never click Submit.** Never auto-apply on the user's behalf. The user explicitly confirms each application.
2. **Never invent experience.** Every job, company, project, skill, certification, metric, date, and achievement in a tailored PDF must already exist in `cv.md`. Tailoring is reordering, emphasis, and JD-vocabulary rephrasing on top of the candidate's real history — never additions or fabrications. If the JD demands something the candidate genuinely lacks, leave it out and let the score reflect the gap. PDFs go out under the candidate's real name; honesty is non-negotiable.
3. **Never auto-promote.** Don't move rows out of `Evaluated` without the user's say-so. Don't move PDF Ready → Applied without a notification.
4. **Never delete rows.** State transitions move rows between files; the row count across all 3 files only grows.
5. **Direct-paste = no location penalty.** See workflow Step 1c.
6. **Apply step = table, not form-fill.** When the user says "let me apply to X", produce a table with position, score, why, CV path, and link. Don't auto-fill forms unless explicitly asked. If you do fill forms, the user clicks Submit.

## Apply form defaults

Pull from `config/profile.yml` `application_defaults` and `demographics` blocks. Use these only when a form asks for them; respect any blank/declined fields.
