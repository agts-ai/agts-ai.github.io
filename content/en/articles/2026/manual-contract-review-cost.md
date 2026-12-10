---
title: "The Real Cost of Manual Contract Review"
date: 2026-12-10T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["contract review", "document automation", "AI agents", "legal operations", "cost"]
summary: "Manual contract review costs hours, mistakes and waiting. Here is a formula to price it with your own numbers before you automate."
draft: false
---

Manual contract review costs three things: hours spent reading, the price of the clause nobody caught, and the days a contract waits for approval. Only the first one gets discussed, and even that stays invisible: it arrives in twenty-minute pieces across a month.

This matters most to companies of 20–200 people where contracts and invoices are read by hand. One person, often the owner, reads everything and answers "where is that contract" from memory. Here is a formula to price that with your own numbers.

## Key takeaways

- 2 hours a day is 528 hours a year — 66 working days, about three months of one person's time.
- Cost per month = hours × loaded rate + mistake cost × probability + cost of waiting.
- An agent takes reading, extraction, risk flags and routing — not responsibility, signature or judgment.
- First 30 days: audit, a two-week pilot on 10–20 documents, a decision on numbers.

## The hours you don't count

A contract arrives, someone reads it, someone retypes the terms into a tracker, then it waits for approval and gets filed where nobody can find it.

Only the first step looks like review. The rest is handling, and nobody measures handling.

| Step | Value |
| :-- | --: |
| Hours per day | 2 |
| Hours per month | 44 |
| Hours per year | 528 |
| 8-hour working days | 66 |
| Months of one person's time | about 3 |

Two hours a day across 22 working days is 44 hours a month, more than a working week on documents. A year of that is 528 hours: 66 full working days, roughly three months of one person's time. This is an example, not a measurement: I picked 2 hours because it is a common shape of the problem. Use your own figure.

![Manual contract review flow: reading, re-keying terms, policy check, approval queue, signature](/images/manual-contract-review-cost/diagram-en.png)

*Where the hours go: six steps from arrival to filing. The queue is where documents wait.*

## The cost of a mistake

- **A missed clause.** Auto-renewal for another year, a penalty bigger than the margin, a payment term that quietly moved from 30 to 14 days.
- **A missed date.** The notice period passes and the contract rolls over because nobody watched the calendar.
- **A duplicate payment.** The same invoice paid twice, or against an old version of an act.

You can estimate the probability without a risk model. Count, don't guess. Take the last 12 months, count documents, count incidents you can name: a penalty paid, a credit note issued, a renewal you meant to renegotiate. Divide incidents by documents — that is your base rate — then multiply by what one incident cost.

If you had zero incidents, don't set the probability to zero. One clean year is a small sample, not a guarantee. A missed renewal notice costs more than a typo, and most of the bill is three people dropping their work for two days.

## A formula you can use

Cost per month = (hours × loaded rate) + (cost of one mistake × mistakes per month) + cost of waiting.

Loaded rate is the real cost of an hour: salary, taxes and benefits divided by productive hours. A specialist on $60,000 costs closer to $40–50 an hour, not $30. Cost of waiting is the part people skip — a contract sits unsigned for a week and the deal slips. Price it, or set it to zero and admit you are ignoring a cost.

| Loaded rate, $/hour | Per month, hours only | Per year, hours only |
| :-- | --: | --: |
| 25 | 1,100 | 13,200 |
| 40 | 1,760 | 21,120 |
| 60 | 2,640 | 31,680 |

Replace the rate with your own loaded cost. Write the result down before you talk to a vendor: your own number beats a nice demo.

## What an agent changes

- **A summary.** Parties, term, value, payment terms, termination conditions, and where the document departs from your template.
- **Field extraction.** The same terms as structured fields: dates, amounts, renewal windows, liability caps.
- **Risk flags.** Rules check those fields against your policy: no liability cap, an odd payment term, an auto-renewal you never approved.
- **Routing.** The document reaches the right approver with the facts attached, not a shared folder.

Reading and retyping go first, then the "where is it" question. A visible approval queue often beats the extraction: you see how long documents wait and who holds them. The agent does not decide — a flag is a candidate for review, not a verdict.

## What it does not change

- **Responsibility.** The person who signs still owns what they signed.
- **Signature.** Approval authority stays with the people who have it.
- **Payments.** Money moves through finance, with the controls finance already has.
- **Legal judgment.** An unusual clause, a first-of-its-kind contract, an amendment written in an email — still a lawyer's call.
- **Non-standard documents.** The further a document sits from your template, the worse extraction gets.
- **Scans and handwriting.** A clean PDF is one problem. A photo of a stamped page with a handwritten correction is another, and accuracy drops.

The model can be wrong. Human-in-the-loop is a design decision, not an apology: the agent prepares, the person decides, the log records both.

## The first 30 days

**Week 1 — audit.** Document types, monthly volume, the fields that matter, the risks that hurt, where the data may live. One page, not a strategy deck.

**Weeks 2–3 — pilot.** 10–20 real documents, a labelled set your reviewer marks by hand. The pilot costs $500–1,000 and is credited toward setup. Setup runs $3,000–5,000; support $500–1,000 a month.

**Week 4 — decision.** On pilot numbers, not on a demo. If they are bad, stop and keep the report.

Measure five things, with the thresholds agreed before the first document: extraction accuracy per field, minutes per document against your baseline, escalation share, missed clauses counted by hand, cycle time to signature. A pilot can pass on accuracy and fail on time. That is a real outcome, and should be reported as one.

## Proof: the same pattern, another domain

Creative Teams: 11 agent roles and one person, publishing every day, with a public archive. Sysadmin AI: ticket handling 45–55% faster, from about an hour to 25–30 minutes.

It is not a contract case: the document agent is in pilot, with no contract numbers yet. The method carries over — narrow scope, one measured process, a human in the loop, numbers before scale. The [Creative Teams case](/case/creative-team/) shows the review gates; [About AGTS AI](/about/) explains ownership: your environment, your data, your logs.

## The next step

The useful next step is not a call. It is one paragraph: document type, monthly volume, where the data may live. Send it to [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request) and I will reply with what the agent would extract, what it would flag, what it would miss. The [pilot page](/pilot/) and the [offer](/offer/) have the scope, criteria and prices.
