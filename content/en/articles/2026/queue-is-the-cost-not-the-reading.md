---
title: "The Queue Is the Cost, Not the Reading"
date: 2026-12-24T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["approval queue", "document agents", "contract review", "on-prem AI", "cycle time"]
summary: "A contract gets 20 minutes of reading and a week in the approval queue. The waiting is the cost — and the first thing a document agent makes visible."
draft: false
---

A contract gets 20 minutes of attention and a week in the approval queue. Reading is a task: it has a slot in the calendar or task list, and you can count it. The queue is not a task. The document sits there, nobody works on it, and no report shows it.

That gap is where the money goes. I build on-prem document agents for contracts, invoices and acceptance acts. Most owners count the reading. Nobody counts the waiting. This matters to a 20–200 person company where contracts are read by hand.

Below: why the queue stays invisible, how to measure it, what the agent changes, and what stays with a person. Numbers are examples, not measurements.

**Key takeaways**

- Reading is a task: 20 minutes of attention. Waiting is not: a week of calendar. Example, not a measurement.
- 20 minutes is 0.33 hours; five working days is 40 hours. The queue is 120 times longer. Example arithmetic.
- Take the last 10 contracts and three dates: arrived, ready to sign, signed. The gap is your queue.
- An agent turns the queue into a list: how long, who holds it, what blocks it. A person decides.
- If the approval route stays the same, the agent adds a step and a bill.

## The queue is not a task

While a document is in the queue, nothing happens to it. It waits. That waiting has no line in the task list or the hours report.

The [earlier cost article](/articles/2026/manual-contract-review-cost/) covered hours and mistakes. This one is about the third part of the bill: waiting.

Example, not a measurement: 20 minutes of reading, five working days in the queue. Put your own numbers in the same slots.

| Step | Example value |
| :-- | --: |
| Reading | 20 minutes = 0.33 hours |
| Queue | 5 working days = 40 hours |
| Queue vs reading | 120× |

20 minutes = 0.33 hours. Five working days at 8 hours = 40 hours. 40 ÷ 0.33 = 120: the queue is 120 times longer. An example, not a measurement.

![Diagram: a document passes reading in 20 minutes, then waits 5 days in the approval queue, highlighted; the queue is the cost, not the reading.](/images/queue-is-the-cost-not-the-reading/diagram-en.png)

*Five stops: arrived, read, ready to sign, approval queue, signed. The queue is the long stop.*

## How to measure the queue

You don't need a system. Take the last 10 contracts. For each one, write down three dates: when it arrived, when it was ready to sign, when it was signed. The difference between the second and the third is the queue. Then write down who held the document longest.

One page, 10 rows: arrived, ready, signed, days in queue. Minutes per document is one of the three pilot criteria; time to signature is what you can measure yourself right now.

## What the agent changes

Not "reads faster" as the goal. The agent reads the document, extracts the fields, checks them against your rules, flags what looks off and routes the file. The approver gets the facts attached — parties, dates, amounts, payment terms, termination, liability caps, deviations from your template — not a message that says "please take a look".

The second change is smaller and often more useful: the queue becomes a list. How long each document waited, who holds it, what blocks it. A visible queue is often worth more than the extraction.

## What stays with a person

Decision, signature, responsibility. The agent never approves, pays or signs. A flag is a candidate for review, not a verdict. Thresholds, risk rules, the exception queue and the log are agreed with your reviewers before the first document. The log keeps the fields, the flags, the reviewer and the timestamp, per document.

## Where the agent does not help

Three limits, said plainly.

- **A slow approver.** If one person holds most of the documents, an agent won't make them faster. It will show you the queue. Useful, but not a speed-up.
- **A broken process.** If the approval route stays the same, the agent adds a step and a bill. Routing and approvals belong to setup, not to the two-week pilot.
- **A pilot that passes on accuracy and fails on time.** That is a real result, and the report says so. If the numbers are bad, stop: you pay the pilot, keep the report, and no setup invoice follows.

A local model reads bad scans and handwritten edits worse than the largest cloud models — my experience, not a benchmark. The document agent is at pilot stage; no client numbers on contracts yet.

## The first 30 days

| Week | What happens |
| :-- | :-- |
| 1 | Audit: document types, monthly volume, baseline in minutes, three dates on the last 10 documents |
| 2–3 | Pilot: 10–20 real documents, $500–1,000, credited toward setup. Three criteria: field accuracy on a labelled set, minutes per document against your baseline, flags accepted, noise and missed |
| 4 | Decision on numbers: go, change scope or stop |

Setup runs $3,000–5,000. Routing and approvals are built at setup, not in the pilot.

## Proof: we run the same gate in our own work

The document agent is at pilot stage; no client numbers on contracts. The method, in another domain:

**Creative Teams.** 11 agent roles and one person, a daily issue, a public archive, 429 sessions as of 2026-12-09. The brand editor checks facts and language; the publisher does not publish an unreviewed draft. Every publication has a commit, a date and a receipt. The [Creative Teams case](/case/creative-team/) shows the roles and gates.

**Sysadmin AI.** A ticket is handled 45–55% faster — about an hour becomes 25–30 minutes (confirmed 2026-11-03) — and a person approves the result. There is no contract case here. The method carries over: narrow scope, one measured process, a person in the loop. [About AGTS AI](/about/) explains ownership: your environment, your data, your logs.

## Questions I get

**Is 20 minutes and a week a benchmark?** No. It is an example, not a measurement. Use the last 10 contracts and the three dates.

**Why doesn't the queue show up in our reports?** Because waiting is not a task. No one is assigned to it, no hours are booked to it. Dates catch it; hours don't.

**Does the agent shorten the queue by itself?** No. If the approval route stays the same, the agent adds a step and a bill. Routing and approvals are part of setup, not the two-week pilot.

**Who approves and signs?** A person. The agent extracts, flags and routes; it never approves, pays or signs. A flag is a candidate for review, not a verdict.

## One paragraph is enough

Send the document type, the weekly volume and where the data has to live to [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I'll reply with a pilot plan and a quote. The scope and criteria are on the [pilot page](/pilot/); what the agent extracts and routes is on the [offer page](/offer/).
