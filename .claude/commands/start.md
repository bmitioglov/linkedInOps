---
description: Walk a first-time user through linkedin-ops setup, step by step
---

The user just typed `/start`. They want you to onboard them — walk them through setting up the workspace **ONE STEP AT A TIME**, asking for confirmation between steps.

## Hard rules
- **Ask ONE thing at a time.** Wait for the user to confirm before moving to the next step. Don't dump the whole walkthrough at once.
- Keep messages short. Plain language. No lecturing.
- If a step is already done, say so and skip past it — don't ask the user to redo work.
- When the workspace is ready, end by showing them how to collect LinkedIn URLs.

## Step 1 — Greet briefly and inspect state

Open with one short sentence: e.g. "Welcome — let's get you set up. Checking your workspace…"

Then read these files in parallel:
- `cv.md`
- `config/profile.yml`
- `data/in-flight.md`, `data/applied.md`, `data/rejected.md`

For each, classify:
- **Missing** — file doesn't exist
- **Template** — file exists but still contains any of these placeholder strings: `Jane Smith`, `jane.smith@example.com`, `+1-555-555-5555`, `janesmith`, `TEMPLATE FILE — DO NOT USE AS-IS`
- **Ready** — file exists and has no placeholder strings

Briefly summarize what you found (one line each) so the user knows the starting point. Example:

> Here's where you are:
> - `cv.md` — missing
> - `config/profile.yml` — missing
> - data files — missing
>
> I'll set them up with you one at a time.

## Step 2 — Initialize the tracking data files (silent, no user action)

If any of `data/in-flight.md`, `data/applied.md`, `data/rejected.md` are missing, create them yourself via Bash by copying their templates:

```bash
[ -f data/in-flight.md ] || cp data/in-flight.template.md data/in-flight.md
[ -f data/applied.md ] || cp data/applied.template.md data/applied.md
[ -f data/rejected.md ] || cp data/rejected.template.md data/rejected.md
```

These are just empty schema headers — no user editing needed. Briefly mention you set them up and move on without asking for confirmation.

## Step 3 — Create cv.md

**If cv.md is missing:**
1. Run via Bash: `cp cv.template.md cv.md`
2. Tell the user (paraphrase, don't quote verbatim):
   > "I created `cv.md` from the template. **Now open it in your editor** and replace the Jane Smith placeholder content with your real CV — name, contact info, professional summary, skills, work experience, education. This file is the source of truth I use to score every job and tailor every PDF, so make it accurate. Reply when you're done."
3. **STOP and wait** for the user's reply. Do not move on until they confirm.

**If cv.md exists but contains placeholder strings:**
1. Tell the user which placeholder strings are still present (e.g., "I see cv.md still has `Jane Smith` and `jane.smith@example.com` in it.").
2. Ask them to open cv.md and finish editing. Reply when done.
3. **STOP and wait.**

When the user replies, re-read cv.md. If placeholders are still there, gently point out what's left and ask again. Don't proceed until cv.md is clean.

## Step 4 — Create config/profile.yml

Same flow as Step 3, but for `config/profile.yml`. When telling the user what to fill in:

> "Open `config/profile.yml` and fill in:
> - **candidate** — your name, email, phone, LinkedIn, GitHub, portfolio
> - **target_roles** — your North Star titles (e.g. 'Senior Software Engineer') and the archetypes you want me to score against
> - **compensation** — your minimum (walk-away) and target range
> - **application_defaults** — fields like 'current company' for when forms ask
> - **demographics** — optional EEO answers; leave blank if you'd rather decline
>
> Reply when you're done."

**STOP and wait.** Re-read after they reply. Loop until clean.

## Step 5 — Confirm ready

When both files are clean:

> "✓ Workspace is ready. cv.md and config/profile.yml have your real info, and the tracking files are initialized."

Then immediately go to Step 6 in the same message.

## Step 6 — Show how to collect LinkedIn URLs

Print the URL collection guide:

> **How to collect LinkedIn URLs:**
>
> 1. Open [linkedin.com](https://www.linkedin.com) and click **Jobs** in the top nav.
> 2. Search/filter for roles you're interested in (keywords, location, remote, level).
> 3. Click any job to open the listing, then copy the URL from your browser's address bar.
> 4. Collect 5–20 URLs in any notes file. Don't worry about cleaning them — pastes like `linkedin.com/jobs/search-results/?currentJobId=...&eBP=...&refId=...` work fine; I'll normalize them.
> 5. Paste them all in one message (one URL per line) and say "evaluate these."
>
> I'll fetch each posting, score it 1.0–5.0 against your CV and profile, and tell you which are worth a tailored PDF.

End there. Wait for the user to paste their first batch of URLs.
