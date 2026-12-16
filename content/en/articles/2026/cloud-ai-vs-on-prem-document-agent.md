---
title: "Cloud AI vs On-Prem Document Agent: Where the Line Sits"
date: 2026-12-16T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["on-prem", "document agents", "contract review", "data residency", "total cost of ownership"]
summary: "Cloud or on-prem is the wrong question. Three places — storage, model, logs — decide what leaves, and the first-year bill is not the invoice."
draft: false
---

Cloud or on-prem is the wrong question. The right one is what crosses the line. A contract that goes through an agent leaves copies in three places — storage, the model, the logs — and the three setups differ only in how many of those places sit outside your perimeter.

I build on-prem document agents for contracts, invoices and acts, on-prem by default. That does not make the other two setups wrong. It makes the comparison specific: what leaves, who answers, what year one costs.

This is for owners and operations directors of 20–200 person companies with heavy document flow. Below: the first-year bill nobody shows, one table, the first 30 days.

**Key takeaways**

- Three places decide the answer: storage, model, logs.
- Compare year one for one scope: pilot, setup, support, your own kit.
- One row matters most: what leaves.
- Hybrid works only if the boundary is measured: one page, not the folder.

## Two invoices, compared wrong

The cloud invoice is one line: a subscription for a model and vendor storage. Vendor prices vary, so I don't quote them; any number is an illustration (example). The on-prem invoice looks bigger because it shows work. Both miss the same two lines: the reviewer's hours and the cost of one missed clause.

Pilot: $500–1,000 for 10–20 documents over two weeks, credited toward implementation. Implementation: $3,000–5,000. Support: $500–1,000 a month. A year of support is $6,000–12,000 — my arithmetic, 12 × $500–1,000 — and on-prem it is the largest line of year one, not the implementation. Add your hardware, power and uptime hours if the model runs on your machine. Support sits in both setups; the reviewer and the mistake sit in neither.

## The line, side by side

| Criterion | Cloud agent | Hybrid | On-prem agent |
| :-- | :-- | :-- | :-- |
| Where documents live | Vendor storage | Your disk | Your disk |
| Where the model runs | Vendor model | Vendor model, one page per question | Your hardware or an approved model |
| Where the logs are | Vendor logs | Your logs | Your logs |
| **What leaves** | Documents, fields and logs | Only the text sent — one page, not the folder | Nothing unless you approved an outside model |
| Who answers for a mistake | A person on your side | A person on your side | A person on your side |
| First year in money | The subscription; reviewer hours excluded | Setup and support, plus what crosses the line | Setup $3,000–5,000, support $6,000–12,000 (arithmetic), hardware, power, uptime |

The row that decides it is **what leaves**. If you can't answer it in pages, you have a slogan.

![Diagram: where the line sits — cloud, hybrid and on-prem compared by storage, model and logs](/images/cloud-ai-vs-on-prem-document-agent/diagram-en.png)

*Three setups, three places. Only the model can sit outside your perimeter.*

## What the agent does, what stays with you

The agent summarizes a document, extracts terms and amounts, flags risks and routes an exception to the approver. It does not decide. A person approves deviations, signs, pays and answers for the result. Cloud, hybrid and on-prem change where the text sits; they do not move that line.

You get the configuration and a runbook. If the contract stops, the agent keeps running on your infrastructure.

## Where each setup breaks

- **Cloud.** It breaks on the "what leaves" row: a folder crosses the line and no NDA stops the transfer. Cloud is not automatically unsafe: local storage with cloud processing works if the boundary is measured.
- **Hybrid.** Legitimate only if you count the text; if nobody can say how many pages went out last month, the boundary sits wrong.
- **On-prem.** Not automatically cheaper: hardware, power and uptime are real costs. A local model reads bad scans and handwritten amendments worse than the largest cloud models — my experience, not a benchmark. Weak spots: photocopies, handwritten changes, terms changed in email, non-standard contracts.
- **NDA.** It covers liability, not architecture. Logs are the audit.

## The first 30 days

| Week | What you do |
| :-- | :-- |
| 1 | Audit: document types, monthly volume, where data may live. Contour first, then the model |
| 2–3 | Pilot on 10–20 real documents, $500–1,000, credited toward implementation |
| 4 | Decide on three numbers: extraction per field, minutes per document against your baseline, text sent to the model |

## Proof: we already run this way

[Creative Teams](/case/creative-team/) runs 11 agent roles and one person on a daily issue with a public archive. It holds on gates: a person approves, the log records it. My corpus is 429 sessions as of 2026-12-09, local, read-only, tokens stripped before export.

Sysadmin AI cuts ticket handling by 45–55%: about an hour becomes 25–30 minutes (confirmed 2026-11-03), and a person approves the result.

Honestly: the contract agent is in pilot, no client numbers on contracts yet. The method transfers, not a case. Data: [About AGTS AI](/about/).

## What it costs

Pilot: $500–1,000, credited toward implementation. Implementation: $3,000–5,000. Support: $500–1,000 a month. Scope: [offer page](/offer/).

## Questions I get

**Is cloud AI unsafe for contracts?** Not by itself. The risk is unmeasured text: what was sent, to which model, kept how long.

**Is on-prem cheaper?** Not automatically. Year one's biggest line is support, and your hardware, power and uptime hours sit on top.

**Can the agent sign a contract?** No. It extracts, flags and routes. A person approves deviations, signs and pays.

**What about bad scans?** A photographed page loses text in OCR; a local model reads those worse than the largest cloud models — my experience, not a benchmark.

## One paragraph is enough

Send the document type, the monthly volume and where the data has to stay: [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I will reply with a pilot plan and a quote. Steps: [pilot page](/pilot/).
