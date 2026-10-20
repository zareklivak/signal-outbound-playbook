# Lead candidates — "Automation Mandate" signal (as of 2026-08-28)

These are real, currently-open requisitions that match the signal. **Run each through SF-1** (paste company + domain + the job-posting URL; SF-1 scrapes the JD, gates it, resolves the RevOps/GTM-systems owner, verifies the email, scores it, and drafts copy). Then rank by `FIT_SCORE` and take the top 10.

> Note: several JD pages are JS-rendered (Ashby) and couldn't be fully read from here — SF-1's scraper handles them. Employee counts are estimates for triage; SF-1's Enrich Company node sets the real number and the tier.

## Tier A / core candidates (run these first)

| # | Company | Domain | Req title | Reports to (inferred) | Signal evidence | Source |
|---|---|---|---|---|---|---|
| 1 | **Attentive** | attentive.com | GTM Engineer | VP of Revenue Operations | "building technical solutions for GTM ops… workflow automation, data enrichment, internal tooling… reducing manual work." Names Salesforce, Snowflake, Gong, **Zapier**, "AI workflow tools." ~$140–175k. | job-boards.greenhouse.io/attentive/jobs/4135931009 |
| 2 | **Hightouch** | hightouch.com | Go-to-Market Engineer | RevOps | "Audit GTM workflows to identify AI automation opportunities. Design **agentic workflows** using Clay, Claude, and Hightouch." $160–220k, SF/NYC. Textbook in-market. | job-boards.greenhouse.io/hightouch/jobs/5823552004 |
| 3 | **Webflow** | webflow.com | Senior GTM Engineer, Marketing Operations | Marketing Ops leadership | "5+ years hands-on GTM engineering / marketing ops / revenue ops in a SaaS environment." Series C, ~1,000+ employees. | job-boards.greenhouse.io/webflow/jobs/7980379 |
| 4 | **Greenhouse Software** | greenhouse.io | GTM Engineer / Revenue Intelligence Engineer | Senior Manager, Revenue Operations | "bridge the gap between engineering and business logic… translating real-world requirements into deployed software that drives productivity across the… lifecycle." ~600 employees. | job-boards.greenhouse.io/greenhouse/jobs/7958633 |
| 5 | **Finix** | finix.com | GTM Engineer | RevOps / Growth | Payments infrastructure, Series C, ~250 employees. GTM-engineering build role. | jobs.lever.co/finix/6056d77a-6959-4fc9-9397-79e06b03985a |
| 6 | **Snorkel AI** | snorkel.ai | GTM Engineer | RevOps | "developing internal tools and improving GTM data quality." AI data-development platform, ~250 employees. | job-boards.greenhouse.io/snorkelai/jobs/5826835004 |
| 7 | **Roboflow** | roboflow.com | RevOps GTM Engineer | Head of RevOps | "support and extend go-to-market systems." Computer-vision platform, ~150 employees. | jobs.ashbyhq.com/roboflow/c878667f-01c3-4c44-8f1e-07c8e03423df |
| 8 | **Causaly** | causaly.com | GTM Engineer / RevOps Manager | — | "help build and evolve a modern, **AI-native go-to-market engine**." Biomedical-research AI, ~200 employees, London/US. | jobs.ashbyhq.com/causaly/62628911-9d93-45d8-be5b-0bc82bb7a08f |
| 9 | **Kadence** | kadence.co | Marketing Operations Engineer (MarTech / GTM Systems) | Head of Marketing | "architect and technical backbone of Marketing, optimizing the tools, data, and **automation** that power Demand Gen, ABM, and bowtie GTM execution." | careers.kadence.co/jobs/7068467 |

## Tier B / borderline (run if we need more, or to pressure-test the gate)

| # | Company | Domain | Req title | Likely SF-1 verdict | Source |
|---|---|---|---|---|---|
| 10 | Nooks | nooks.ai | GTM Engineer, Marketing | Borderline — ~150 emp, and Nooks sells AI sales tooling (adjacent). Watch the competitor flag. | jobs.ashbyhq.com/nooks/24cd4a21-97ac-4739-843a-5503331d84c1 |
| 11 | Checkbox Technology | checkbox.ai | GTM Engineer / RevOps Builder | Borderline size (~150), legal-tech + AI. | jobs.ashbyhq.com/Checkbox Technology/85d750c5-c761-4a04-af5a-3d161ad5e7ef |
| 12 | Ben | thanksben.com | GTM Engineer | Borderline size, employee-benefits platform. Posted 2026-06-26 (recency weaker). | jobs.ashbyhq.com/Ben/20619c15-de52-455a-98c5-2c061adbc345 |
| 13 | Campfire | campfire.ai | Marketing Ops / AI GTM Engineer | Likely too small; finance/accounting AI. | jobs.ashbyhq.com/campfire/6f40c036-95e6-4c7f-aa4b-d6b4e9202cd7 |
| 14 | Glimpse | — | GTM Engineer | "owns and scales technical systems powering the outbound engine, building AI automation" — strong JD but likely sub-150. | jobs.ashbyhq.com/glimpse/8801746a-61e2-4aff-8796-4335bc9a83f1 |
| 15 | Concourse | concourse.co | GTM Engineer | Finance-AI, likely too small. | jobs.ashbyhq.com/concourse/2ab4f993-41cb-47d3-9315-a8fb87223db9 |

## Rejected candidates + why

| Company | Req | Reason rejected |
|---|---|---|
| **Airtable** | GTM Engineer | Category-adjacent competitor — Airtable is a no-code database/app platform with a native automations product. Selling Flowbench into their GTM team invites a "we build this ourselves" objection and muddies positioning. Judgment reject even though firmo fits. |
| **Conveo.ai** | GTM Engineer | Too small — JD literally says "scaling from 20x revenue in 2026"; ~20 people. No budget/mandate weight, founder likely still owns tooling. |
| **Cruva** | GTM Engineer | Too small / near-stealth. 2–5 yrs experience ask but tiny headcount. |
| **Pylon** | GTM Engineer | Too small (~80 employees, Series A support platform). Below the 150 floor; the hire will likely *be* the whole ops function, not a buyer of a platform. |
| **Apaleo** | RevOps Engineer | Vertical + geo fit weak — hospitality/property-management software, Munich-HQ, EU-first buyer. Outside the US/CA/UK email-norms band and not a core ICP vertical. |
| **Jobgether** | GTM Operations Engineer | Recruiting/hiring marketplace — staffing-adjacent business model; our disqualifier list excludes staffing/RPO-type companies. |
| **"Cargo" / aggregator listings** | various | Not a company hiring — a jobs aggregator. |

## How to run the batch

1. Add a **Website Scraper** node to SF-1 between Input and Enrich Company: scrape `Source Url` → feed its text output into Extract Data's Content field (replaces pasting jd_text by hand). *(Or paste jd_text manually per run — slower.)*
2. For each candidate: set Input defaults `company_name`, `company_domain`, `source_url`. Run.
3. Copy the Output block into the Google Sheet / CSV.
4. After all runs: sort by `FIT_SCORE` desc, keep top 10, move the rest to a "near-miss" tab with their score + reason.
5. Switch the `score and write` and Extract Data models to Claude Sonnet / GPT-4.1 for the scored run (better copy + judgment).
