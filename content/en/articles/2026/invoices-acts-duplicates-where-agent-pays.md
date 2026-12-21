---
title: "AI Invoice Matching: Contracts, Acts and Duplicates"
date: 2026-12-17T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["invoices", "document agents", "invoice matching", "duplicates", "accounts payable"]
summary: "AI invoice matching checks an invoice against the contract, purchase order and act — amounts, VAT, dates, duplicates — before a person releases payment."
draft: false
---

The invoice queue is where a document agent pays for itself first. Not contracts. AI invoice matching is the step that makes that work: an invoice is a claim with three references — a contract, a purchase order and an acceptance act — and it is checked against all three before money moves. The agent matches and checks amounts, VAT, dates, bank details, duplicates, flags an exception and routes it. It doesn't pay; a person releases the payment.

I build on-prem document agents for contracts, invoices and acceptance acts. For an owner or operations director of a 20–200 person company with a steady invoice flow: logistics, construction, wholesale, law, finance, insurance.

Below: the cost of one wrong invoice, the match table, the arithmetic, the limits, the first 30 days.

**Key takeaways**

- Three references, five checks: amount, VAT, dates, bank details, duplicate.
- The agent matches, checks, flags and routes. A person releases the payment.
- Payback is your arithmetic: invoices a month × minutes per check × cost of your minute, plus one duplicate caught × the invoice amount.
- No accuracy number before the pilot. It's measured on 10–20 of your documents.

## A mistake on an invoice is money

A contract error costs later, in a dispute. An invoice error costs on the next payment run.

A duplicate: the same invoice paid twice; getting the second payment back is its own project. A wrong amount: an overpayment. A missed date: a penalty. None of that needs a bad system. It needs a busy Tuesday.

I don't quote a market error rate for invoices: I have no source. Count your queue, the minutes per match and the cost of a minute.

## What to match against

An invoice on its own proves nothing. It's a claim, and claims need references.

| Document | What it gives | What the agent checks |
| :-- | :-- | :-- |
| Contract | Price, terms, payment dates | Whether it matches the agreed price and terms |
| Purchase order | What was ordered | Whether it was ordered, and at what price |
| Acceptance act | What was accepted | Whether the work was accepted before payment |
| Invoice | The claim | Amount, VAT, dates, bank details, duplicate |

Three-way match: invoice against contract, purchase order and act. Five fields: amount, VAT, dates, bank details, duplicate. Duplicates are looked up by number, date, amount and counterparty, not by file name.

![Diagram: an invoice matched against a contract, a purchase order and an acceptance act; the agent checks amount, VAT, dates, bank details and duplicates; a person releases the payment, highlighted.](/images/invoices-acts-duplicates-where-agent-pays/diagram-en.png)

*Three documents, five checks, one signature — and a person at the end releases the payment.*

## What the agent does, what stays with the person

| The agent | The person |
| :-- | :-- |
| Extracts fields from the invoice and its references | Releases the payment |
| Matches the invoice against all three references | Settles disputes with the supplier |
| Checks amount, VAT, dates, bank details and duplicates | Accepts the work |
| Flags an exception and routes it to the approver | Decides on penalties |

It never approves, pays or signs. That's the design: a payment is money, and a person makes that decision.

## Where it pays for itself

Two lines of arithmetic, both yours:

1. Invoices a month × minutes to match one × the cost of your minute.
2. One duplicate caught × the invoice amount.

An illustration, not a benchmark: 400 invoices a month × 6 minutes × $0.50 a minute = $1,200 a month (example). Then add one duplicate caught and compare it with the fee. Pilot $500–1,000, credited toward setup; setup $3,000–5,000; support $500–1,000 a month. The pilot tests both lines on your queue in two weeks, before setup. No percentage promised: your numbers replace mine in the report.

## The limits, stated plainly

- **Not a lawyer, not a tax adviser.** The agent checks that VAT matches the reference documents; it does not interpret tax rules or advise on rates and penalties.
- **Bad scans and handwriting.** Scans need OCR. Handwritten corrections, terms in email and non-standard contracts are weak spots; we test OCR on your samples.
- **Missing references.** No contract, no order or no act means nothing to match against. The agent marks the invoice unmatched instead of guessing.
- **False flags.** Dirty data gives false flags — a reused number, a credit note read as an invoice. The reviewer sees a flag, not a verdict.
- **Accuracy.** No figure up front; measured field by field on a labelled set in the pilot. 100% accuracy doesn't exist. Every miss goes to the log and the rules are updated.
- **Data.** On-prem by default: documents, fields and logs stay in your perimeter. Nothing goes out without written approval. NDA before the first sample; data path written down before the pilot.

## The first 30 days

| Week | What happens |
| :-- | :-- |
| 1 | Audit: document types, monthly volume, where the data may live, your baseline in minutes per invoice |
| 2–3 | Pilot on 10–20 real invoices for $500–1,000, credited toward setup: accuracy per field, minutes per document against your baseline, risk flags |
| 4 | Decision on three numbers: continue, change the scope or stop |

The pilot does not include production rollout, a legal review, a guaranteed accuracy figure or fine-tuning.

## Proof: we already run this way

[Creative Teams](/case/creative-team/) runs 11 agent roles and one person on a daily issue with a public archive: a gate before publishing, commits and receipts, a person who approves. Sysadmin AI handles a request 45–55% faster: about an hour becomes 25–30 minutes (confirmed 2026-11-03), and a person approves. My corpus is 429 sessions as of 2026-12-09, local, read-only, tokens stripped.

Honestly: the document agent is at the pilot stage, no client numbers on invoices yet. The method transfers — roles, gates, logs, one owner — not a case. Data: [About AGTS AI](/about/).

## What it costs

Pilot $500–1,000 for two weeks on 10–20 documents, credited toward setup. Setup $3,000–5,000. Support $500–1,000 a month. Scope and ranges: [offer page](/offer/).

## Questions I get

**Can the agent pay an invoice?** No. It extracts, matches, checks and flags; a person releases the payment.

**Does it catch duplicates?** It flags likely duplicates by number, date, amount and counterparty; a person decides.

**Do we have to change our ERP?** No. It reads from a mailbox, a folder or an API and returns fields and flags. Your accounting system stays.

**What if the agent is wrong?** A reviewer stays in the loop; errors are logged and rules updated. Accuracy is measured in the pilot, not promised.

## One paragraph is enough

Send the document type, the monthly volume and where the data has to stay: [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I reply with a pilot plan and a quote. Steps: [pilot page](/pilot/).
