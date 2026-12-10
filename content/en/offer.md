---
title: "Offer: an on-prem document agent"
description: "What AGTS AI delivers: a document agent for contracts and invoices, a two-week pilot, setup, monthly support and client-side ownership."
summary: "What we deliver: a document agent for contracts and invoices, a two-week pilot, setup, monthly support and data that stays on your side."
layout: page
kicker: "Offer"
---

A document agent reads a contract, an invoice or an acceptance certificate, extracts the terms, flags risks and sends the document to the person who decides. It runs on your servers. The documents, the logs and the rules stay with you.

This page describes exactly what we deliver, what it costs and where the line between the agent and your team sits.

## What the agent does

| Document | The agent | The person |
|---|---|---|
| Contract | Summarizes, extracts parties, dates, amounts, payment terms, termination and liability caps; compares with your template; flags missing or off-policy clauses | Approves deviations, negotiates, signs |
| Invoice | Matches the invoice with the contract, the purchase order and the acceptance certificate; checks amounts, VAT, dates, bank details and duplicates | Releases the payment, settles disputes |
| Acceptance certificate | Checks that the scope, the amount and the signatures match the contract; flags a mismatch before closing | Accepts the work, decides on penalties |
| Incoming document | Classifies, routes to the right queue, tracks the deadline, drafts a summary and a reply | Handles exceptions and priorities |

## What you get

- **An extraction schema for your documents.** The fields your team actually checks, not a generic list.
- **Risk rules agreed with your reviewers.** What counts as a missing clause, a price deviation or a duplicate invoice.
- **Routing and approvals.** Who sees which document, at what amount, with what escalation.
- **Deployment in your perimeter.** The agent runs on your infrastructure, with your storage and your logs.
- **A runbook and monitoring.** How to restart it, where the errors are logged, what to do when a document fails.
- **A monthly quality report.** Volume, extraction accuracy on a sample, review time and open issues.

## Who it is for

An owner or an operations director in a company of 20–200 people with a steady flow of contracts, invoices or acceptance certificates: logistics, construction, wholesale, law, finance, insurance.

You recognize the problem if your team spends two or more hours a day reading documents and re-typing numbers into other systems, if invoices are paid late because nobody checked them, or if the answer to "where is that contract" takes a search through mail and folders.

It is not for you if you expect the agent to sign, pay or replace your legal team. It prepares a decision; a person makes it.

## What stays with you

| Item | Where it lives |
|---|---|
| Documents and the extracted data | Your storage |
| Logs and the audit trail | Your infrastructure |
| Roles, prompts and risk rules | Your repository, exported at handover |
| Approvals and payments | Your people and your systems |
| Model | On your hardware, or the one you approve |

There is no lock-in on our side: at handover you get the configuration and the runbook. If you stop the contract, the agent keeps working on your infrastructure without us.

## Pilot

Two weeks on 10–20 of your real documents, with success criteria agreed before the start. You get a written report: extraction accuracy on a labelled set, review time against your current baseline, and how many risk flags a reviewer accepted.

The pilot costs **$500–1,000** and is credited to setup if you continue. Details and the timeline are on the [pilot page](/pilot/).

## Setup

Setup turns the pilot into a working process: **$3,000–5,000**, depending on the number of document types, integrations and security requirements.

It covers the pipeline, the extraction schema, the risk rules, the connection to your sources (mailbox, folder, API), the approval flow, monitoring and the handover session with your team.

## Support and SLA

Monthly support is **$500–1,000**: monitoring, updates, a monthly quality report and a named contact for incidents.

The SLA fixes the support response window, the update windows and the escalation path. The exact response window depends on the support tier and is written into the contract before setup starts.

## Security

- **On-prem by default.** Documents, extracted data and logs stay in your perimeter. Nothing goes to an external service unless you approve it in writing.
- **NDA before samples.** We sign your NDA, or provide ours, before the first document leaves your side.
- **Human in the loop.** The agent never approves, pays or signs. High-risk actions have limits and an approval step.
- **Data path documented.** Before the pilot we write down what is sent where, which model runs and what is logged.
- **No client names in public.** We do not publish your name, your documents or your numbers without written permission.

## FAQ

### Which document types can it handle?
Contracts, invoices, acceptance certificates and the documents around them. PDF, DOCX and scans: scans need OCR, and we test it on your samples during the pilot rather than promise it in advance.

### How accurate is the extraction?
It depends on the document quality, the layout and the field. We do not quote an accuracy figure before seeing your files. We measure field-level accuracy on a labelled set in the pilot and agree the threshold with you before the start.

### Where does the data go?
By default nowhere: the model, the documents and the logs run on your infrastructure. If a cloud model is part of the design, we document the data path and you approve it before anything is processed.

### What happens when the agent misses a clause?
It will miss some. Every document keeps a reviewer, errors are logged and reviewed, and the rules are updated from those cases. The monthly report shows what was missed and what changed.

### How is the price set?
From three things: the number of document types, the number of integrations and the security requirements. The ranges above are starting points; the final quote follows the audit, and the pilot fee is credited to it.

### Do we have to replace our systems?
No. The agent reads from the sources you already use — a mailbox, a folder, an API — and returns a summary, the extracted fields and flags. Your ERP, accounting and storage stay in place.

<div class="cta-band">
  <div>
    <h2>Get the pilot plan</h2>
    <p>Send the document type, the weekly volume and where the data must stay. You get a plan and a quote within one business day.</p>
  </div>
  <div class="cta-actions">
    <a class="btn" href="mailto:ravsupp@gmail.com?subject=Pilot%20request" data-umami-event="pilot-email">Email ravsupp@gmail.com</a>
  </div>
</div>
