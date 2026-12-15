# Signal-Based Outbound Playbook: "The Automation Mandate"

A complete, runnable outbound motion built around one buying signal: **a company opens a net-new, dedicated GTM-engineering / RevOps-automation role, and the job description confesses the manual work and the tools they've outgrown.**

It covers the whole loop: why the signal predicts intent (and where it fails), how leads are found, qualified and rejected, the 6-touch multi-channel sequence a rep can run as-is, and the system that runs it weekly at scale.

> **Example scenario:** *Flowbench*, a fictional AI workflow-automation platform whose buyer is "the technical operator who gets handed *can we automate this?*" The pipeline itself is designed to run on the kind of platform it sells. The companies in the candidate list are real, public job postings from August 2026; no personal contact data is included.

> **Why the commit history is short:** this was developed in a private repo and published here as a clean snapshot, with company names and data replaced by fictional stand-ins. The working history stayed private.

## Read in order

| # | Doc | What it answers |
|---|---|---|
| 1 | [Signal thesis](1-signal-thesis.md) | What the signal is, why it predicts intent (budget approved + exec mandate + a 90-day clock), who to route to, and **seven honest limitations** |
| 2 | [Lead candidates](2-lead-candidates.md) | 15 real candidate requisitions, tiered, plus the **rejected** ones and why (competitor overlap, too small, wrong geo, staffing-adjacent, aggregators) |
| 3 | [Sequence](3-sequence.md) | 12 business days, 6 touches across LinkedIn + email; what is templated vs. generated per lead; objection handling for the replies that actually come back |
| 4 | [Scale-up](4-scale-up.md) | End-to-end architecture, where the human checkpoint sits and why, what breaks at 10x and 100x, data-quality monitoring, success metrics and **kill criteria** |

## The ideas worth stealing

- **Read the JD, not just the job title.** "Companies hiring a GTM engineer" is a list anyone can buy. The edge is extracting *which incumbent tool they're about to outgrow* and *who owns the decision*, then hitting the 90-day window when the new hire picks their stack.
- **Two streams off one signal.** Email the budget owner now (the seat is empty, they own the decision); re-resolve the incoming hire 0-90 days later as a second pass.
- **The signal test for copy.** Every touch must fail if you delete the signal line. If the email still works without it, it's a generic email.
- **Automate everything upstream of the inbox; put the human at "machine-selected list → real people's inboxes."** That's where judgment is cheap and mistakes cost domain reputation.
- **Decide the kill criteria before launch.** After 8 weeks and 150+ leads, under 3% positive replies and zero pilot conversations means stop. Before killing it, run one controlled test swapping only the message to isolate signal vs. copy.

## The per-requisition pipeline ("SF-1")

`SF-1` is the subflow each requisition runs through:

```
job-posting URL → scrape JD → enrich company (firmographics, tier)
  → AI extraction: qualify gate, incumbent tooling, manual-pain quote, reporting line
  → filter → resolve the decision-maker → enrich + independently verify email
  → score (FIT_SCORE) + draft the 6 personalized copy fields
```

Scale-up wraps it in a weekly capture → dedup → loop → rank → human review → CRM + sequencer hand-off, with a `run_log` that tells you when it's quietly broken.
