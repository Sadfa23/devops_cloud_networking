# Track: Business Automations

Focus: automations that a real business would pay for, built entirely from free/open-source tooling — no Zapier, Make, n8n cloud, or paid RPA subscriptions. Every project replaces a manual, recurring, time-costly process with a script, and every project ends with a **measured before/after number**, not just "it works."

This track sits apart from the infra tracks on purpose. Where CI/CD, AWS, DevOps, Network Automation, DevSecOps, and IaC prove you can build and secure systems, this track proves you can find a business's actual pain (time lost, errors, slow response, missed revenue) and remove it — the pitch that lands freelance/consulting work and internal-tooling roles.

## Zero-cost stack

Everything here is buildable with:
- **Python** (stdlib + free libraries: `requests`, `beautifulsoup4`, `playwright`, `pandas`, `pytesseract`)
- **Free-tier APIs**: Gmail API, Google Sheets API, Telegram Bot API (fully free, no trial limit), Google Forms
- **Free schedulers**: cron (if you have an always-on machine) or GitHub Actions on a schedule trigger (free minutes on public/private repos)
- **SQLite** as the free "database"
- **Tesseract OCR** (open source, local) for document/image text extraction
- **Claude** for the reasoning/extraction/classification steps — usage on projects this size costs low single-digit cents on Haiku-class models; if you want genuinely $0, swap in a local model via Ollama and note the trade-off in your write-up (slower, less accurate, but free)

No project here should require a credit card. If a step seems to need a paid tool, the assignment is to find or build the free substitute — that constraint is itself a marketable skill ("I automate without vendor lock-in or SaaS fees").

## Measurable impact — the part that makes these resume/blog-worthy

For every project, capture a **baseline** before you automate anything (time a human takes to do it manually, current error rate, current response lag) and the **after** number once the automation runs. That before/after pair is the actual deliverable — "built a script that parses invoices" is forgettable, "cut invoice entry from 6 minutes to 15 seconds per document, 0 transcription errors across 50 test docs" is not.

---

## Project 1 — Leads go cold because nobody follows up for two days

**Scenario:** A small business (real estate agent, local service provider, freelancer's own inbound leads) collects leads through a form or spreadsheet, but follow-up happens whenever someone remembers — sometimes same day, sometimes never. Studies and every sales team's gut agree: response time is the single biggest predictor of conversion, and most small operations are terrible at it.

**Why it matters / demand signal:** "Automate my lead follow-up" is one of the most commonly requested automations on freelance platforms, because the ROI is direct and easy to explain to a non-technical business owner: faster response = more closed deals.

**Timeline (~14h):**
- 2h — set up the intake: a Google Form (or existing spreadsheet) as the "CRM" source of truth
- 4h — script (Python + Google Sheets API) that polls for new rows, no manual refresh needed
- 4h — auto-send a personalized first-contact email within minutes via Gmail API (template + basic personalization from form fields)
- 2h — auto-tag lead status in the sheet (contacted / awaiting reply / stale) and flag anything untouched after 48h
- 2h — measure: simulate 20 test leads, record actual response latency vs. a manual-baseline estimate

**Approach:** Keep the "CRM" as a spreadsheet — the value being demonstrated is the automation layer, not a database. Use the Gmail API's send-as-authenticated-user flow so replies land in a real inbox, not a script's black box.

**Deliverables to document:**
- Response-time baseline (manual/typical) vs. measured automated response time
- The escalation flag catching a deliberately-ignored test lead at 48h
- Write-up: what a business owner would need to trust this enough to turn off their own manual checking

**Stretch (not counted in timeline):** point this at your own job/freelance application pipeline instead of sales leads — same structure (new opportunity → fast first action → status tracking → stale-flagging), directly useful to your own job search.

---

## Project 2 — Someone retypes every vendor invoice into a spreadsheet by hand

**Scenario:** A small business gets invoices/receipts as PDFs or photos and a person manually types vendor, amount, date, and line items into a bookkeeping spreadsheet before it goes to an accountant. It's slow, boring, and error-prone — transposed digits on an amount are a classic, costly mistake.

**Why it matters / demand signal:** Document data entry automation is one of the highest-volume real automation requests (invoices, receipts, purchase orders) because the manual version scales linearly with headcount and the error cost compounds at tax time.

**Timeline (~16h):**
- 3h — collect/generate a test set of 15-20 varied invoices/receipts (different vendors, layouts, some scanned photos, some PDFs)
- 4h — OCR extraction with Tesseract (or `pdfplumber` for text-based PDFs) to get raw text out
- 5h — structured extraction: feed the raw text to Claude with a fixed schema (vendor, date, amount, line items) and parse the response into structured rows
- 2h — write results to a spreadsheet/CSV, flag anything the model was unsure about or where the extracted total doesn't match a detected subtotal+tax
- 2h — measure: time and error rate, automated vs. manual, on your test set

**Approach:** Build the "flag for human review" path deliberately — a real bookkeeping automation that silently gets something wrong is worse than useless. Confidence-based flagging (not just try/except) is the actual engineering here.

**Deliverables to document:**
- Accuracy against manually-verified ground truth on your test set (e.g., "47/50 fields correct, 3 flagged for review, 0 silently wrong")
- Time-per-document, manual vs. automated
- Write-up: how you handled the documents it got wrong, and what that tells you about production-readiness

---

## Project 3 — The shared support inbox is a black hole

**Scenario:** A small team's support/contact inbox gets 20-50 emails a day, all mixed together — urgent bug reports next to "how do I reset my password" next to spam. Nobody prioritizes; things sit for days. This is the same story behind most bad support experiences at small companies.

**Why it matters / demand signal:** Inbox triage and draft-response automation is a constant ask because support headcount is expensive and response-time SLAs are a real, measured business metric (CSAT correlates directly with first-response time).

**Timeline (~16h):**
- 3h — connect to a test Gmail inbox via the Gmail API (read-only to start)
- 4h — classification step: Claude tags each incoming email (urgency: high/med/low, category: billing/technical/general) and the script applies labels automatically
- 4h — draft-reply generation for the common, low-risk categories (e.g., password reset, "where's my order") — draft only, never auto-send, saved for human approval
- 3h — a simple daily digest (email or Telegram message) summarizing what came in, what's flagged urgent, and what's waiting
- 2h — measure: simulate a day's worth of test emails (mix of categories), time to triage manually vs. time to review the automated output

**Approach:** Draft-only is a deliberate, defensible design choice — full auto-send on support email is a real liability. Say so explicitly in your write-up; understanding where automation should stop is as valuable as building the automation.

**Deliverables to document:**
- The classification accuracy on your test set
- A sample daily digest output
- Write-up: why draft-and-approve beats full autonomy here, and where you'd draw that line differently for a lower-risk use case

---

## Project 4 — Nobody notices a competitor cut prices until sales already dropped

**Scenario:** A small e-commerce seller or local business needs to know when a competitor changes price or goes out of stock on a key product, but checking manually across several competitor sites is tedious enough that it just doesn't happen consistently.

**Why it matters / demand signal:** Price/stock monitoring is a recurring, well-understood automation category (comparison shopping, dynamic repricing) — the version that's genuinely valuable to a small seller is a lightweight alert, not a full repricing engine.

**Timeline (~12h):**
- 3h — pick 3-5 target product pages (public, scraping-permitted — check `robots.txt` and terms, or use a site you control/a sandbox site for the exercise)
- 4h — scraper (`requests`/`BeautifulSoup`, or Playwright if the page needs JS rendering) that extracts price and stock status
- 2h — scheduled run (GitHub Actions cron, free) that stores a snapshot and diffs against the last run
- 2h — alert on change via Telegram bot (free, instant) or email
- 1h — measure: detection latency (time between a simulated price change and your alert firing) vs. a manual-checking baseline

**Approach:** Respect scraping boundaries — this is the project where doing it wrong (ignoring `robots.txt`, hammering a real site with polling) has real consequences. Pick targets accordingly and rate-limit your polling.

**Deliverables to document:**
- Diff detection working against a deliberate test change
- Alert latency measurement
- Write-up: the ethical/legal boundary you drew around scraping, and why

---

## Project 5 — The Monday morning report takes two hours to compile by hand

**Scenario:** A manager pulls numbers from 3-4 different places (a GitHub repo's issues, a spreadsheet, an analytics dashboard, maybe a support tool) every week to write a status update. It's the same 15 minutes of copy-paste and 90 minutes of writing, every single week.

**Why it matters / demand signal:** Reporting automation is one of the most universally relatable time-sinks in any org — anyone who's ever had to write a weekly/monthly status update recognizes this instantly, which makes it an easy story to pitch and an easy demo to show.

**Timeline (~14h):**
- 3h — pick 2-3 real, free-to-query data sources (GitHub API for issues/PRs is a good one — free, no auth headaches for public repos; a Google Sheet as a stand-in for a second source)
- 4h — pull script that aggregates the raw numbers (issues opened/closed, PRs merged, whatever's relevant to your chosen sources)
- 4h — feed the aggregated data to Claude with a fixed report template/tone, generate the narrative digest
- 2h — auto-deliver it (email via Gmail API, or post to a Slack/Discord webhook — both free) on a schedule
- 1h — measure: time to produce the report manually vs. time to review/approve the generated one

**Approach:** Keep a human-in-the-loop review step before it goes out the first several runs — the automation's job is to remove the compilation grind, not to remove judgment about what's worth saying.

**Deliverables to document:**
- A real generated digest, side by side with what a manually-written one would have taken
- Time saved, measured over at least 2-3 real runs, not a single lucky one
- Write-up: what you'd need to trust before letting this send with zero review

---

## Documentation checklist (in addition to the repo-wide template)

For this track specifically, every write-up should answer:
1. **Who would pay for this** — be specific (a role, a business size, a scenario), not "companies."
2. **The before/after number** — the actual measured metric, not an estimate.
3. **Where you deliberately capped the automation's autonomy** — what stays human-reviewed and why.
4. **Total cost to run** — should be $0 or single-digit cents; state it explicitly, it's part of the pitch.
