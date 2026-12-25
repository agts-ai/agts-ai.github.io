---
title: "The Vendor Demo Trap: One Document Chosen by the Seller"
date: 2026-12-25T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["vendor demo", "document agents", "contract review", "pilot", "on-prem AI"]
summary: "A vendor demo runs on a document the seller chose. It proves the agent can read that one. Your 10–20 documents, a bad scan included, show the rest."
draft: false
---

The demo runs on a document the seller picked: a clean PDF, a familiar layout, a good scan. The agent pulls out the parties, the dates, the amounts, the payment terms, and the room nods.

Nothing in that demo is false. It shows what the agent does with a file chosen for it. The trouble is that the sample isn't yours.

I build on-prem document agents for contracts, invoices and acceptance acts. Owners often judge the agent by the demo. This matters to a 20–200 person company where contracts are read by hand. In my experience, one missed liability cap costs more than the pilot. Below: what a demo shows, why the seller's sample is a storefront, four moves to test it, what your sample changes, and what stays with a person.

**Key takeaways**

- A demo answers "can the agent read at all". It doesn't answer "will it hold on your three contract types, a fax scan and a handwritten edit".
- The sample comes from files the seller already processed. Format and fields are known in advance. A clean PDF is the easiest case, not the hardest.
- Test from inside the demo: your own file, your most expensive field, where the data goes, what happens on a miss.
- Your sample: 10–20 documents, 1–2 messy, at least one bad scan. Thresholds agreed before the first file.
- A flag is a reason to look, not a verdict. Decision and signature stay with a person.

## What the demo shows

On a prepared document the agent extracts fields: parties, dates, amounts, payment terms, termination, liability caps. It checks them against your template, flags missing and out-of-policy clauses, and shows the route. That is a real answer.

| The demo answers | The demo does not answer |
| :-- | :-- |
| Can the agent read at all? | Will it hold on your three contract types? |
| Do the fields land in the right place on a clean file? | What happens with a fax scan or an edit by hand? |

A demo that answers the first well looks like it answered both.

## Why the seller's sample is a storefront

The document is chosen from files already processed. Layout and fields are known in advance. No dirty data: no bad scan, no handwritten edits, no odd numbering, no appendices.

A storefront works the same way: you see the window, not the storeroom. I do it myself and pick a file where the agent does well. That isn't deception. The buyer pays for that choice later, in the pilot.

## How to test a demo without leaving it

The seven questions from the [buyer's checklist](/articles/2026/document-agent-buyers-checklist/) still apply. These four you can ask on a live call.

1. **Hand over your own file.** One typical document and one bad scan. Not a template, not a copy you retyped — the file as it arrived.
2. **Ask for the field that costs you most.** The liability cap, the payment term, the penalty clause. Look at the answer from your document, not theirs.
3. **Ask where the document is processed and what leaves.** On-prem by default: documents, extracted data and logs stay with you; nothing goes out without written consent.
4. **Ask what happens on a miss.** Who finds it, where it is written, what changes after. "It doesn't miss" is not an answer.

If the bad scan never appears, you watched a presentation.

## What your sample changes

The pilot runs on 10–20 of your documents: typical contracts or invoices, 1–2 messy files, at least one bad scan. The NDA is signed before the first file. One reviewer, 2–3 hours in total, labels the fields and checks the flags.

Thresholds are agreed before the first document and don't move after: field accuracy on a labelled set, minutes per document against your baseline, flags — accepted, noise, missed.

![Diagram: a vendor demo reads one clean document chosen by the seller; a pilot reads 10–20 of your documents, including 1–2 messy files and at least one bad scan, highlighted.](/images/vendor-demo-trap/diagram-en.png)

*Demo: one document chosen by the seller. Pilot: your 10–20 files, one bad scan included.*

## What stays with a person

Decision, signature, responsibility. The agent doesn't approve, pay or sign. A flag is a reason to look, not a verdict. A miss goes into the log, the cause gets reviewed, the rule changes.

## Boundaries

A demo is not a pilot. A pilot is not setup. A pilot can pass on accuracy and fail on time; the report says so. I don't name an accuracy number until I've seen your files. Scans need OCR, so we test it on your samples. A local model reads bad scans and handwritten edits worse than the largest cloud models — my experience, not a benchmark.

## The first 30 days

| Week | What happens |
| :-- | :-- |
| 1 | Audit: document types, weekly volume, baseline in minutes, cost of one miss |
| 2–3 | Pilot: 10–20 real documents, $500–1,000, credited toward setup. Three criteria: field accuracy on a labelled set, minutes per document against your baseline, flags accepted, noise and missed |
| 4 | Decision on numbers: go, change scope or stop |

Setup runs $3,000–5,000. If the pilot fails, you pay for the pilot and stop; no setup invoice, and the test environment is deleted on request.

## Proof: the same gate in our own work

The document agent is at pilot stage; no client numbers on contracts.

**Creative Teams.** 11 agent roles and one person, a daily issue, a public archive, 429 sessions as of 2026-12-09. The brand editor checks facts and language; the publisher doesn't publish an unreviewed draft. Every publication has a commit, a date and a receipt. Roles and gates: the [Creative Teams case](/case/creative-team/).

**Sysadmin AI.** A ticket is handled 45–55% faster — about an hour becomes 25–30 minutes (confirmed 2026-11-03) — and a person approves the result. No contract case here; the method carries over: narrow scope, one measured process, a person in the loop. [About AGTS AI](/about/) explains ownership: your environment, your data, your logs.

## Questions I get

**Is the seller's document fake?** No. It is a real file that happens to be clean. The question isn't honesty, it's whose sample got tested.

**Can I send my own document during the demo?** Ask. If only prepared samples are allowed, you know what the demo is for.

**What if my bad scan breaks the agent?** Then you'll see where. The report lists errors and their causes.

**Where is the document processed?** On-prem by default: documents, extracted data and logs stay with you. Nothing goes out without written consent.

**What if the numbers are bad?** You pay for the pilot, keep the report, and stop. No setup invoice, and the test environment is deleted on request.

## One paragraph is enough

Send the document type, the weekly volume and where the data has to live to [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I'll reply with a pilot plan and a quote. Scope and criteria: the [pilot page](/pilot/). What the agent extracts and routes: the [offer page](/offer/).
