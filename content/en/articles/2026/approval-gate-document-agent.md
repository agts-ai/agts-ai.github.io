---
title: "The Approval Gate: What a Document Agent Never Does Alone"
date: 2026-12-18T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["approval gate", "document agents", "approval routing", "audit trail", "exception queue"]
summary: "A document agent extracts, checks, flags and routes. It never approves, pays or signs. How the approval gate works, and where the person stands."
draft: false
---

A document agent never approves a contract, never pays an invoice and never signs an acceptance act. It reads the document, extracts the terms, checks them against agreed rules, flags what looks off and routes the file to a person. Then it stops. That stop is the approval gate.

I build on-prem document agents for contracts, invoices and acceptance acts — for 20–200 person companies: logistics, construction, wholesale, law, finance, insurance.

Below: the gate, the roles, the failure case, 30 days.

**Key takeaways**

- The agent reads, extracts, checks, flags and routes. It never approves, pays or signs.
- The gate is planned before the first document: threshold, risk rules, exception queue, log.
- It prepares a decision; a person makes it. High-risk actions have limits and an approval step.
- Routing and approvals are part of setup, not the two-week pilot.

## A gate is not a brake. It's the condition

One: the agent reads a document and nobody looks before the file moves toward payment. Then a miss is money — a duplicate paid twice, an overpayment on a price deviation.

Two: nothing changes, because every document still waits for the same manual yes. The agent added a step and a bill.

The gate is planned before the first document, not bolted on after the first incident. I don't quote a speed-up for approvals: I have no number. The agent prepares a decision; a person makes it.

## What the gate is made of

Four parts, written down.

| Part | What it fixes | Where it comes from |
| :-- | :-- | :-- |
| Threshold | Who sees which document, at what amount, with what escalation | Routing and approvals |
| Risk rules | What counts as a missing clause, a price deviation, a duplicate invoice | Agreed with your reviewers |
| Exception queue | The agent flags and routes; a person works the priorities | Your team's roles |
| Log | Extracted fields, flags, reviewer, timestamp, per document | Your storage |

The threshold answers three questions before the first file is processed. Who sees this document? At what amount? With what escalation? The risk rules are yours: your reviewers say what a missing clause looks like in your contracts, what counts as a price deviation, what makes a second invoice a duplicate. The exception queue is where the agent stops. It flags and routes; a person sets the priorities. The log keeps all of it: fields, flags, reviewer and timestamp, per document, in your infrastructure.

![Diagram: a document passes through the agent that extracts, checks and flags it, then stops at the approval gate — who sees it, at what amount, with what escalation; a person decides, highlighted; the log keeps fields, flags, reviewer and timestamp.](/images/approval-gate-document-agent/diagram-en.png)

*One path, five stops: document, agent, gate, a person deciding, a log.*

## Who does what, by document type

| Document | The agent | The person |
| :-- | :-- | :-- |
| Contract | Extracts parties, dates, amounts, payment terms, liability caps; compares with your template; flags missing or off-policy clauses | Approves deviations, negotiates, signs |
| Invoice | Matches with the contract, the order and the acceptance act; checks amounts, VAT, dates, bank details, duplicates | Releases the payment, settles disputes |
| Acceptance act | Checks scope, amount and signatures against the contract; flags a mismatch | Accepts the work, decides on penalties |
| Incoming document | Classifies, routes to a queue, tracks the deadline, drafts a summary and a reply | Handles exceptions and priorities |

The agent never approves, pays or signs. High-risk actions have limits and an approval step. That line isn't modesty about the model; it's the design: a payment is money, a signature is liability.

## What happens when the agent is wrong

It will miss some. Every document keeps a reviewer. Errors are logged and reviewed, and the rules are updated from those cases. The monthly report shows what was missed and what changed. A miss isn't a hidden bug; it's an entry with a date, a field and a name.

No accuracy figure before I see your files: the pilot measures field-level accuracy on a labelled set, with thresholds agreed before the first document. 100% accuracy doesn't exist, and a pilot can pass on accuracy and fail on time. The report says so.

## Proof: the same gate runs in our newsroom

[Creative Teams](/case/creative-team/) is the closest public evidence I have: 11 agent roles, one person, a daily issue, a public archive.

- A gate before publishing: the brand editor checks facts and language; the publisher cannot publish an unreviewed draft. The draft flag is the gate.
- Every publication has a commit, a date and a receipt.
- No autonomous publishing. A person releases the issue. When a role fails, the failure is visible in the same archive.

Same pattern: review gate → approval before payment; receipts → logs; one owner → one reviewer per document type.

Sysadmin AI handles a request 45–55% faster — an hour becomes 25–30 minutes (confirmed 2026-11-03) — and a person approves the result. My corpus is 429 sessions as of 2026-12-09, local, read-only, tokens stripped.

Honestly: the document agent is at the pilot stage, no client numbers on contracts or invoices. The method transfers — roles, gates, logs, one accountable person — not a case. Ownership: [About AGTS AI](/about/).

## The first 30 days

| Week | What happens |
| :-- | :-- |
| 1 | Audit: document types, monthly volume, where data may live, your baseline in minutes per document |
| 2–3 | Pilot on 10–20 real documents for $500–1,000, credited to setup: accuracy per field, minutes per document, risk flags |
| 4 | Decision on three numbers: continue, change scope or stop |

One boundary: the approval flow belongs to setup, not the pilot — production rollout, integrations beyond one source and the approval flow are setup. The pilot proves the agent reads your documents; the gate is built when the process goes live.

## What it costs

Pilot $500–1,000 for two weeks on 10–20 documents, credited toward setup. Setup $3,000–5,000. Support $500–1,000 a month. What is inside each step: [offer page](/offer/).

## Questions I get

**Can the agent approve a contract or pay an invoice?** No. It reads, extracts, checks, flags and routes. A person approves, pays, signs.

**Who sets the thresholds and the route?** Risk rules are agreed with your reviewers; routing and approvals are configured in setup.

**What does the log keep?** Extracted fields, flags, reviewer and timestamp per document, inside your infrastructure.

**What if the agent misses a clause?** A reviewer stays in the loop; the error goes to the log and updates the rules.

**Do we have to change our systems?** No. It reads from a mailbox, a folder or an API; your ERP and accounting stay.

## One paragraph is enough

Send the document type, the monthly volume and where the data has to live: [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I reply with a pilot plan and a quote. Steps: [pilot page](/pilot/).
