---
title: "The Document Agent Buyer's Checklist: 7 Questions"
date: 2026-12-21T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["document agents", "buyer checklist", "on-prem AI", "contract review", "vendor evaluation"]
summary: "Seven questions to ask a document agent vendor before you sign: scope, what leaves, misses, approvals, pilot numbers, exit, year-one cost."
draft: false
---

A demo answers the questions the vendor wants asked. Seven written answers show whether the agent survives your documents. I build on-prem document agents for contracts, invoices and acceptance certificates, and this is the checklist I would want a vendor to answer before I signed.

If you own or run operations at a 20–200 person company, the risk is not the model. It is a clause nobody read, a number re-typed by hand and a reviewer's hour that sits in no invoice. Below: seven questions, what a straight answer contains, and what should end the call.

**Key takeaways**

- Seven questions on one page, before any signature.
- The second question — what leaves — decides the other six.
- Demand a number, a name and a date, not an adjective.
- No written answer is itself an answer.
- A pilot can pass on accuracy and fail on time; agree the thresholds first.

![Diagram: Seven questions before you sign — scope, what leaves, misses, approval, pilot numbers, exit, year-one cost; the "what leaves" stop is highlighted.](/images/document-agent-buyers-checklist/diagram-en.png)

*Seven stops before you sign. Question 2 decides the rest.*

Same pattern throughout: what to ask, an honest reply, a red flag.

## 1. Scope: one document type, weekly volume, who reviews it today?

**Ask:** Which single type do we start with — contract, invoice or acceptance certificate — how many arrive each week, who checks them now, and how many minutes per document that takes?

**Honest answer:** One type, a number, a named reviewer and a baseline in minutes. The field list is named too: parties, dates, amounts, payment terms, termination, liability caps. What the agent does is on the [offer page](/offer/): it extracts terms, flags risks and routes exceptions.

**Red flag:** "We handle any documents." A vendor who will not pick one type has measured nothing.

## 2. What leaves: where do storage, the model and the logs live?

**Ask:** Name three places — where files are stored, where the model runs, where logs sit. What crosses your perimeter, and is it one page or a folder?

**Honest answer:** Three named locations and a written data-path diagram. NDA signed before the first sample. On-prem by default: nothing goes out without written consent; a cloud model only with written approval and a documented route.

**Red flag:** "It's a secure cloud." An NDA covers liability, not architecture. If nobody can say how many pages left last month, the boundary sits in the wrong place.

## 3. Misses: what happens when the agent skips a clause?

**Ask:** Show the procedure for a missed field or an unflagged liability cap. Who finds it, and what changes after?

**Honest answer:** Stop, review, test case, rule, re-run, report — each step with a date and a log entry. The error is logged, the reviewer records the cause, rules update from that case; the monthly report shows what changed.

**Red flag:** "99% accuracy" and "it learns by itself." Accuracy means nothing without the field, the labelled set and the labeller. A miss without a written procedure is hope.

## 4. Approval: who approves deviations, signs and pays?

**Ask:** When the agent flags a deviation, who decides? Where are the limits, and who gets the escalation?

**Honest answer:** A named role on your side. The agent never approves, pays or signs; it extracts, flags and routes. High-risk actions carry limits and an approval step, and the escalation path is written down. Escalation names a role, not a chat channel.

**Red flag:** "Fully autonomous" or "replaces your legal team." A system that claims to approve answers for your money. A person answers.

## 5. Pilot numbers: what exactly gets measured?

**Ask:** Which numbers come out of the pilot, and how are they counted?

**Honest answer:** Three. Extraction accuracy field by field on a labelled set your reviewer marks; minutes per document against your own baseline from week one; risk flags split into accepted, noise and missed. Thresholds are agreed before the first file.

**Red flag:** "Satisfaction", "efficiency", "productivity". A pilot that reports a feeling cannot fail — it can only be extended. A real result can pass on accuracy and fail on time.

## 6. Exit: what stays with you if the contract ends?

**Ask:** If we stop paying, what do we keep and what keeps running?

**Honest answer:** The extraction schema, risk rules, configuration and runbook in your repository; documents, data and logs in your infrastructure. The agent keeps working without the vendor. Support and updates stop; the agent does not. The runbook tells your team how to restart it and where errors are logged.

**Red flag:** "Only a subscription" or "the configuration is our IP." Ask for the list before you sign, not after.

## 7. Year-one cost: what is the bill for twelve months?

**Ask:** What do we pay in year one, including everything the invoice leaves out?

**Honest answer:** Pilot $500–1,000 for two weeks and 10–20 documents, credited to setup; setup $3,000–5,000; support $500–1,000 a month. Twelve months of support is $6,000–12,000 — my arithmetic, 12 × $500–1,000. On-prem, add hardware, power and uptime hours. The reviewer's hours sit in neither estimate.

**Red flag:** A subscription compared with a setup invoice and no full year. Ask for one column: all-in first year, with your time named separately.

## What I don't promise

- The agent will miss. Every document keeps a reviewer; the log records the miss and the rule changes.
- A pilot can pass on accuracy and fail on time. The report says which.
- A local model reads bad scans and handwritten edits worse than the largest cloud models — my experience, not a benchmark. Test your worst photocopy in the pilot.
- The contract agent is at pilot stage. There are no client numbers on contracts yet.

Proof: Sysadmin AI handles a request 45–55% faster, about an hour becomes 25–30 minutes (confirmed 2026-11-03), and a person approves the result. Creative Teams runs 11 agent roles and one person, 429 sessions as of 2026-12-09; the public archive is [Creative Teams](/case/creative-team/), and data handling is on [About AGTS AI](/about/).

## Questions I get

**Are seven questions enough?** As a first filter, yes. The answers become the pilot's acceptance criteria.

**What if the vendor won't answer in writing?** That is a red flag on any question.

**Can the agent sign?** No. It extracts, flags and routes; a person approves, signs and pays.

## One next step

Send the document type, the weekly volume and where the data must stay: [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). One email is enough. Steps: [pilot page](/pilot/).
