---
title: "Before the Pilot: The Audit That Sets the Scope"
date: 2026-12-20T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["document audit", "pilot scope", "document agents", "on-prem AI", "pricing"]
summary: "The audit fixes one document type, its volume and where the data stays. The quote follows it; the pilot fee is credited to setup."
draft: false
---

The first step is an audit, not a quote. Before I name a price I need four answers: the document type, its weekly volume, where the data may live, and the cost of a mistake. That beats a discovery call.

I build on-prem document agents for companies of 20–200 people: contracts, invoices, acceptance certificates. The quote is made of three things — document types, integrations, security requirements. The audit fixes those numbers, and the pilot fee is credited to setup.

Below: audit, quote, pilot, first 30 days.

**Key takeaways**

- The audit fixes one document type, its volume and the cost of a mistake.
- The quote follows the audit, not a price list.
- First email: document type, weekly volume, where the data must stay.
- The pilot fee is credited to setup.

## The audit is not a sales call

It is not a demo either: no agent on your files, no slide deck. The audit records four answers — the document, its weekly volume, where the data may live, and the cost of a mistake. That last one decides whether the pilot is worth running.

I also need the baseline: who checks these documents today and how many minutes per document it takes. Without that number, "time saved" has nothing to stand on. The [about page](/about/) starts the process here: one document type, its volume, the cost of a mistake.

## What we ask in the first email

Three things: the document type, the weekly volume, and where the data must stay. The same three are on the [offer page](/offer/).

Then two questions: who checks these documents today, and how many minutes per document it takes? And what breaks most often — a deadline slipping, numbers re-typed, a duplicate getting through? Without them the quote is a guess.

## What the quote is made of

Three things: the number of document types, the number of integrations and the security requirements.

![Diagram: request (document type, weekly volume, where data stays) → audit, highlighted in orange (one document type, volume, cost of a mistake) → scope and quote (document types, integrations, security) → pilot (2 weeks, 10–20 documents) → decision (accuracy, review time, risk flags).](/images/audit-before-the-pilot/diagram-en.png)

*One line, five stops: request, audit, scope and quote, pilot, decision.*

A second document type pulls the extraction schema and the risk rules with it. An ERP connection means an API, error handling and a mapping. Security requirements — on-prem or a documented cloud path — add approval steps.

| Step | Starting range |
| :-- | :-- |
| Pilot — two weeks, 10–20 documents | $500–1,000, credited to setup |
| Setup | $3,000–5,000 |
| Support, monthly | $500–1,000 |

Setup covers the pipeline, the extraction schema, the risk rules, connections (mailbox, folder, API), the approval flow, monitoring and the handover session. Ranges are a starting point; the final quote comes after the audit.

## What the audit does not do

- It does not replace a legal review of your contracts. A lawyer reads the contract; the agent flags the clause.
- It does not name an accuracy figure before seeing your files. Accuracy is measured field by field on a labelled set in the pilot; the threshold is agreed before the first document.
- It does not show the agent at work. That is the pilot.
- It does not decide for a person. The agent does not approve, pay or sign.

## After the audit: the two-week pilot

The [pilot](/pilot/) runs two calendar weeks, ten business days, on 10–20 real documents. Three criteria: extraction accuracy, review time, risk flags. Thresholds are agreed before the first document. A pilot can pass on accuracy and fail on time — the report says so.

From you: 10–20 documents — typical, one or two messy, one bad scan; an NDA before the first file; a test server or VM in your perimeter, documents read-only; a source (test mailbox, folder or API); one reviewer for 2–3 hours.

You get a written report with the three numbers and the error list, the extraction schema and rules (yours to keep), what the agent cannot do, and a setup quote with a recommendation: go, change the scope or stop.

If the pilot fails: you keep the report, schema and error list, pay the pilot fee, no setup invoice follows, the test environment is removed at your request.

One boundary: production rollout, extra integrations and the approval flow are setup, not the pilot.

## The first 30 days

| Week | What happens |
| :-- | :-- |
| 1 | Audit and NDA: document type, weekly volume, where the data may live, your baseline |
| 2–3 | Pilot on 10–20 documents for $500–1,000, credited to setup: accuracy, minutes, risk flags |
| 4 | Report, three numbers, decision: go, change scope or stop |
| Then | Setup and the handover session |

Inside the pilot: days 1–2 kickoff, NDA, samples, field list; 3–4 schema and rules; 5–8 the batch and the log; 9–10 evaluation, report, quote.

## Proof: the same discipline in our own operation

[Creative Teams](/case/creative-team/) runs on one rule: handoff is a file. Eleven agent roles and one person publish a daily issue. A review gate stands before publishing, logs are commits, dates and receipts, one person is accountable. No autonomous publishing.

Sysadmin AI handles a request 45–55% faster — about an hour becomes 25–30 minutes (confirmed 2026-11-03) — and a person approves the result. The corpus is 429 sessions as of 2026-12-09, local, read-only, tokens stripped.

Honestly: Creative Teams is not a client case, and the document agent is at the pilot stage. No client numbers yet. What transfers is the method.

## What it costs

Pilot $500–1,000, credited to setup. Setup $3,000–5,000. Support $500–1,000 a month for monitoring, updates, a monthly quality report and a named contact for incidents. The SLA fixes the response window and escalation path; the exact window goes into the contract before setup starts.

## Questions I get

**What is the audit?** Four answers plus your baseline: document type, weekly volume, where the data may live, cost of a mistake, reviewer, minutes. A first step, not a price list line.

**Can we skip the audit and go straight to the pilot?** There is nothing to skip: the audit is those four answers. Send the three from the first email today; without a baseline there is nothing to measure review time against.

**What do we send in the first email?** The document type, the weekly volume, where the data must stay.

**We have no test server — can we start?** A test server or VM in your perimeter is required; a VM is enough, documents read-only. If there is none yet, say so in the first email.

**What happens after the audit?** A scope and a quote. If they fit, we sign an NDA, pick 10–20 documents and start the pilot.

## One paragraph is enough

Send the document type, the weekly volume and where the data must stay: [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I reply with a pilot plan and a quote within one business day. Steps and scope: [pilot page](/pilot/) and [offer page](/offer/).
