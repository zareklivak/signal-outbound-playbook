# Scaling the "Automation Mandate" motion

Assume the 10-lead test works. Here's the system to run it repeatedly.

## Architecture, end to end

```
                          ┌─────────────── weekly cron (Flowbench trigger) ───────────────┐
                          ▼                                                             │
  ┌─────────────┐   ┌──────────┐   ┌────────────┐   ┌────────────────┐   ┌────────────┐  │
  │  CAPTURE    │──▶│  DEDUP   │──▶│  LOOP over  │──▶│   SF-1 subflow  │──▶│  RANK +    │  │
  │  2 lanes    │   │ vs Sheet │   │  new reqs   │   │  (per req)      │   │  top N     │  │
  └─────────────┘   └──────────┘   └────────────┘   └────────────────┘   └─────┬──────┘  │
   Lane A: web search across         "seen_reqs"      Website Scraper →         │         │
   Greenhouse/Ashby/Lever for        tab in a         Enrich Company →          ▼         │
   the title set, last 14 days       Google Sheet     Extract Data (gate +   ┌──────────────┐
   Lane B: LinkedIn Job Scraper                       JD analysis) →         │ HUMAN REVIEW │
   over a derived enterprise                          Filter →               │  (Agent step)│
   account list                                       Enrich Contact →       └──────┬───────┘
                                                      Email Validator →             │ approved
                                                      score & write                 ▼
                                                                          ┌──────────────────┐
                                                                          │ CRM (HubSpot/SFDC │
                                                                          │  /Attio) + tag    │──▶ Instantly + LinkedIn tool
                                                                          └──────────────────┘
                                                                                  │
                                                                          reply/meeting data ──▶ back to Sheet ──▶ weekly rubric re-weight
```

**State** lives in one Google Sheet with tabs: `seen_reqs` (req_id, company, title, first_seen, source_url, status), `companies` (domain, employees, tier, ever_had_gtm_eng_role, disposition), `leads` (the full output record), `exclusions` (Flowbench customers, competitors, agencies), `run_log` (per-run counts).

## Automated vs human checkpoint — and why the line is there

| Stage | Mode |
|---|---|
| Capture → dedup → scrape → enrich → resolve → verify email → score → draft copy | **Fully automated.** Deterministic, auditable, cheap to re-run. |
| **Qualified list → outreach** | **Human review.** One person flips `PENDING → Y/N` on the top ~15 each week (built as a Flowbench Agent "ask" step, or a Slack approval). |
| Copy generation | Automated; human **spot-checks 2–3** per batch. |
| Send + reply handling | Human / sequencer. |

The line is at *"machine-selected list → real people's inboxes."* Everything upstream is data transformation a machine does better. The review step exists because (a) a lead can score 72 and still be obviously wrong — wrong person, dead company, a competitor the exclusion list missed — and a human catches that in seconds, and (b) it's the accountability point: someone signed off before we spent domain reputation.

## Where it breaks at 10x / 100x

| Volume | Breaks | Fix |
|---|---|---|
| **10x** (~100–200 reqs/wk) | Enrich/verify **credit cost** (~$40–50/run native) becomes ~$500/wk. | Move AI + enrichment to **BYOK API keys** (drops token cost to ~0, enrichment 60→1 credit). Batch Apollo/Hunter calls. |
| **10x** | Human review of 100+ candidates/wk is a part-time job. | Raise the auto-qualify threshold; only surface the 15–20 in the score band 65–80 for review (>80 auto-approve, <65 auto-drop). |
| **100x** (~1–2k reqs/wk) | Job-board scraping hits rate limits / IP blocks; LinkedIn Job Scraper cost explodes. | Swap to a jobs data API (e.g. an aggregator feed) instead of scraping; cache company firmo for 30 days; run Lane B only on the enterprise account list, not broadly. |
| **100x** | **You run out of the *right* people.** Net-new dedicated reqs at in-band companies is ~10–25/wk. Pushing past that means loosening the signal and quality collapses. | Don't. Add *adjacent* signals as separate motions (community exhaust: people publicly hitting tool ceilings; funding + hiring combos), each with its own rubric — don't dilute this one. |
| **100x** | Deliverability — one domain can't send the volume. | Mailbox pools grouped by intent tier (per the Unify playbook), per-mailbox reply-rate monitoring on a 2-week cadence, pause + warm mailboxes trending down. |

## Data quality, dedup, monitoring — "is it quietly broken?"

- **Dedup:** `req_id = hash(domain | normalized_title | source_url)`. Every new req checked against `seen_reqs` before entering the pipeline. Person-level: 30-day cooldown per contact (don't email someone twice for two reqs).
- **Verification discipline:** every email passes an independent validator; `risky`/`invalid` never reach the sheet; catch-all flagged so the rep knows.
- **Monitoring (Flowbench Alerts):** fire on — run failure; **0 new reqs for 2 consecutive weeks** (scraper broke); qualify-rate falls <15% or rises >60% (both mean something's wrong); email-verification pass-rate <50%; credits/run 2x baseline.
- **The real health check** is in `run_log` trended weekly: reqs_swept, new_reqs, passed_firmo, qualified, and the reject-reason breakdown. If "too-small" suddenly dominates, the ICP band drifted. If "no-email-found" spikes, an enrichment provider degraded.

## How we measure success — and what kills it

| Metric | Target | Window |
|---|---|---|
| Reply rate (positive) | ≥8% | rolling 4 weeks |
| Meetings booked / 100 leads | ≥5 | rolling 4 weeks |
| Meeting → paid pilot | ≥25% | rolling 8 weeks |
| Cost per booked meeting | < $80 (BYOK) | monthly |
| Signal → revenue attribution | ≥1 pilot traced to this signal | 12 weeks |

**Kill criteria:** if after **8 weeks and ≥150 leads** the positive reply rate is <3% *and* zero meetings convert to a pilot conversation, kill it — the signal isn't predicting intent the way we thought, or the message isn't landing, and neither is worth more domain reputation. Before killing, run one controlled test swapping *only* the message (same leads, signal-native vs generic) to isolate whether it's the signal or the copy.

## Build order

1. **SF-1** (done) — the per-req enrich → qualify → resolve → verify → score → draft subflow.
2. **Capture Lane A + dedup + loop** — get to 10 leads/week hands-off.
3. **The Google Sheet state model + run_log + the human-review Agent step.**
4. **CRM write-back** (HubSpot/Salesforce/Attio) + Instantly hand-off.
5. **Capture Lane B** (enterprise account list → LinkedIn jobs).
6. **Monitoring/alerts + the weekly rubric re-weight** (rep marks which leads replied → adjust score weights).

## What we deliberately do NOT build

- **The community-exhaust signal** (people publicly hitting tool ceilings on n8n forums / Reddit / GitHub) — higher novelty but identity-resolution is unreliable; it's a *second* motion, not part of this one.
- **Stream B (email the incoming hire) as an automated re-run** — design it, don't automate it until Stream A is proven; the delayed second pass adds orchestration complexity for a marginal lead gain early on.
- **Multivariate copy testing** — not until there's enough volume for the results to mean anything (~2k sends per variant).
- **Mailbox rotation / warmup logic inside Flowbench** — that's the sequencer's job (Instantly). Don't rebuild it.
- **A dashboard** — `run_log` + Flowbench's own analytics is enough until 10x.
