# Signal: "The Automation Mandate"

**One line:** A company opens a *net-new, dedicated* go-to-market / RevOps **engineering or automation role**, and the job description names the manual work and the tools they're trying to hold together.

---

## What the signal is

We monitor company career pages (Greenhouse, Ashby, Lever), LinkedIn Jobs, and job aggregators for **newly posted** requisitions matching a tight title set:

> GTM Engineer · GTM Systems Engineer · RevOps Engineer · Revenue Operations Engineer · Marketing Operations Engineer · Marketing Automation Manager/Engineer · Growth Engineer · Sales Operations Engineer · Automation Engineer (GTM context) · Head/Director of RevOps *(enterprise "first-ever" variant)*

A hit only counts as signal when it's **net-new** — the company didn't have this posting last time we checked, and (for enterprise) it's the company's *first* requisition of this type. We then read the JD itself for two things: the **manual pain** it describes ("stitch our tools together," "replace brittle spreadsheets," "less time on manual data entry") and the **incumbent tooling** it names or implies (Salesforce Flow, HubSpot workflows, Zapier, Make, Workato, Clay).

## Why it predicts intent

Opening a requisition for this specific function is **three buying signals compressed into one event**:

1. **Budget was approved.** Headcount for a named role cleared finance. There is now a line item for "make GTM run on systems."
2. **An executive mandate exists.** Someone with authority decided the go-to-market motion needs to be engineered, not hand-cranked. That decision doesn't reverse.
3. **A 90-day clock started.** The person they hire is expected to *ship*. Their first quarter is spent auditing the stack and choosing tools. That is the exact window a platform like Flowbench needs to be in the conversation.

Flowbench's own description of its buyer is *"the technical operators who get handed 'can we automate this?'"* This signal catches the moment that handoff is **created** — often before the person who'll own the tooling has even started.

And the JD is a confession. A req that says *"experience with no-code/low-code automation platforms"* and *"a GTM stack held together with manual work"* is telling us, in the company's own words, that they are **in-market and in the evaluation stage** — not the education stage. Most teams run "hiring for sales" as a job signal and stop there. Almost nobody reads the JD for which competitor the company is one quarter from outgrowing, then routes to the person who'll make that call.

## Who we route to

Two streams off one signal:

- **Stream A — the budget owner / hiring manager.** From the JD we infer the reporting line (Head of RevOps, VP Marketing Ops, Director of RevOps, COO at smaller companies). We can email this person *now* — the seat they're hiring for is still empty, and they own the decision.
- **Stream B — the incoming owner.** 0–90 days after the req, we resolve whoever filled it. This is the higher-converting target (person-level signals convert ~2x company-level, per the Unify/Galaxy data) but it lags, so it's a second pass on the same requisition.

The first 10-lead test list is Stream A. Stream B is the immediate next iteration (see the scale-up doc).

## What it predicts well

- **Timing.** The 90-day "new function, must ship" window is real and narrow. Timing, not targeting, is what produces cold-outbound conversion — a funding-signal campaign we studied booked 26 interested and closed 4 off 2,961 InMails (15% close from cold) *because every company on the list needed the thing that month.*
- **Qualification is cheap.** The JD does most of the disqualification for us — it tells us the company size band, whether they're B2B, and whether they already have the category solved.
- **It's checkable.** Every lead ships with a live job-posting URL and a posted date. A rep (or a reviewer) can verify the signal in ten seconds.

## What it misses — the honest limitations

1. **Silent automators.** Plenty of companies build GTM automation without ever posting a dedicated role — a founder does it, or it gets absorbed into an existing ops person's scope. This signal is blind to all of them.
2. **Bottoms-up / PLG adoption.** An individual contributor signs up for a free Flowbench account and champions it internally. No requisition anywhere. That's a different (1P) signal.
3. **The req→hire lag.** On day one of the posting, the person who will actually own the tool eval may not exist yet. We mitigate with the two-stream resolve (email the manager now) and a delayed second pass, but there's an inherent timing imprecision.
4. **Ghost and evergreen postings.** Some companies keep reqs open perpetually or repost backfills. We mitigate with recency weighting and the "first-ever such req" check for enterprise, but a few false positives get through.
5. **Enterprise procurement routing.** At a 5,000-person company, the new GTM engineer may have zero say in tooling — it routes through a platform/procurement committee. The enterprise variant of the signal (new *leader* hire, first-ever function) is a partial fix, not a complete one.
6. **It's semi-public.** Competitors can see the same job postings. Our edge isn't *detection* — it's the JD-reading (which incumbent are they outgrowing), resolving to the right human, and hitting the 90-day window. A competitor running "companies hiring GTM engineers" as a flat list, blasting everyone, gets a much worse result.
7. **Volume ceiling at the very top of quality.** Net-new, dedicated, tightly-titled reqs at in-band B2B companies are not infinite. This signal produces ~10–25 genuinely warm companies a week, not thousands. That's a feature for a precision motion and a constraint for a volume one (addressed in scale-up).

## Sources we pull from

| Layer | Sources |
|---|---|
| Discovery (mid-market) | Google/web search across `boards.greenhouse.io`, `jobs.ashbyhq.com`, `jobs.lever.co` for the title set, last 14 days |
| Discovery (enterprise) | Curated/derived account list → LinkedIn Job Scraper per company |
| Firmographics | SimilarWeb → Apollo/EnrichLayer fallback (employees, industry, geo, revenue, funding) |
| JD analysis | AI extraction: qualifies gate, incumbent tooling, manual-pain quote, reporting line |
| Person + email | Enrich Contact (Apollo → Proxycurl → Hunter waterfall) + independent Email Validator |

Everything above is orchestrated on Flowbench (see the agent build + the scale-up architecture).
