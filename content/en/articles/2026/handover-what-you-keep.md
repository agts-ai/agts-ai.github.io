---
title: "The Handover: What You Keep When the Agent Stays"
date: 2026-12-19T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["handover", "vendor lock-in", "runbook", "data ownership", "document agents"]
summary: "At handover you get the configuration and the runbook. Documents, logs, prompts and risk rules stay on your side — with or without us."
draft: false
---

At handover you get the configuration and the runbook. If you stop the contract, the agent keeps working on your infrastructure without us. Documents, extracted data, logs, roles, prompts, risk rules and the model stay on your side.

I build on-prem document agents for companies of 20–200 people: logistics, construction, wholesale, law, finance, insurance. Contracts, invoices, acceptance certificates — the paper arrives faster than a person can read it.

Below: what crosses to you, what stays with me, what a person decides, the first 30 days.

**Key takeaways**

- At handover you get the configuration and the runbook; the agent stays on your infrastructure.
- Documents and extracted data live in your storage; logs live in your infrastructure.
- Roles, prompts, extraction schema and risk rules go to your repository.
- Support is separate. If the contract ends, the agent keeps working; updates stop.
- The answer to "what do we keep if we stop paying" should exist before you sign.

## Handover is the last step of setup, not a farewell

Setup costs $3,000–5,000. It covers the pipeline, the extraction schema, the risk rules, connection to your sources — mailbox, folder or API — approval flow, monitoring, and a handover session with your team. Handover is in that list, not extra.

The question "what stays with us if we stop paying" needs an answer before the signature, not after. So the answer is a list you can check.

## What stays with you

| What | Where it lives |
| :-- | :-- |
| Documents and extracted data | Your storage |
| Logs and audit trail | Your infrastructure |
| Roles, prompts and risk rules | Your repository — exported at handover |
| Approvals and payments | Your people and your systems |
| The model | On your hardware, or the one you approve |

![Diagram: from pilot and setup to the handover — configuration, runbook and a session with your team; your repository keeps roles, prompts and risk rules; the agent stays on your infrastructure, highlighted.](/images/handover-what-you-keep/diagram-en.png)

*One line, five stops: pilot, setup, handover, your repository, the agent stays.*

## What you get at handover

The configuration and the runbook. The runbook says how to restart the agent, where errors are logged, and what to do when a document fails. The configuration is yours: roles, prompts, extraction schema and risk rules go to a repository you control. After the pilot, the extraction schema and the rule set already stay with you. The [about page](/about/) puts it plainly: after handover the code and prompts are yours; the configuration and runbook live in your repository, not on my side. A session with your team is part of setup; afterwards, someone on your side can restart the agent.

## What stays on my side

Support is optional: $500–1,000 a month. It covers monitoring, updates, a monthly quality report and a named contact for incidents.

The SLA fixes the response window, update windows and the escalation path. The exact response window depends on the support tier and is written into the contract before setup starts.

If the contract ends, support and updates stop. The agent does not — it keeps working on your infrastructure without us.

## What this means for security

On-prem is the default: documents, extracted data and logs stay in your perimeter, and nothing leaves without written consent. The cloud model exists only with written approval and a documented data path.

We sign an NDA before the first sample. Access to your infrastructure is limited to the people doing the work and closes when the project ends. Client names, documents and numbers are not published without written permission.

No lock-in follows from where everything lives.

## What the person still decides

Handover does not make the agent autonomous. The agent does not approve, pay or sign. High-risk actions have limits and an approval step; a person decides.

It will miss some. Every document keeps a reviewer; errors go into the log and get reviewed, and the rules update from those cases. The monthly report shows what was missed and what changed. 100% accuracy doesn't exist.

## Proof: the same principle runs my own newsroom

[Creative Teams](/case/creative-team/) works on one rule: handoff is a file. Work moves between roles as files in a repository, not as a conversation in a chat. If it is not written down, it did not happen. Eleven agent roles and one person put out a daily issue. A review gate stands before publishing; logs are commits, dates and receipts; the archive is public; one person is accountable. There is no autonomous publishing.

Sysadmin AI handles a request 45–55% faster — about an hour becomes 25–30 minutes (confirmed 2026-11-03) — and a person approves the result. The corpus is 429 sessions as of 2026-12-09, local, read-only, tokens stripped.

Honestly: Creative Teams is not a client case, and the document agent is at the pilot stage. No client numbers on contracts or invoices yet. What transfers is the method — roles, gates, logs, one accountable person — not a case.

## The first 30 days to handover

| Week | What happens |
| :-- | :-- |
| 1 | Audit: document types, monthly volume, where data may live, your baseline in minutes per document |
| 2–3 | Pilot on 10–20 real documents for $500–1,000, credited to setup: accuracy per field, minutes per document, risk flags |
| 4 | Decision on three numbers: continue, change scope or stop |
| Then | Setup ($3,000–5,000) and the handover session with your team |

One boundary: routing, approvals and integrations beyond one source belong to setup, not the pilot.

## What it costs

Pilot: $500–1,000 for two weeks and 10–20 documents, credited toward setup. Setup: $3,000–5,000. Support: $500–1,000 a month.

## Questions I get

**What exactly is handed over?** The configuration and the runbook: how to restart, where errors are logged, what to do when a document fails. Plus roles, prompts, extraction schema and risk rules in your repository, and a session with your team.

**What happens if we stop the contract?** The agent keeps working on your infrastructure without us. Documents, data, logs and configuration stay with you. Support and updates stop.

**Who owns the prompts and the rules?** You do, after handover. They go to a repository you control.

**Where do the logs live?** In your infrastructure: extracted fields, flags, reviewer and timestamp per document.

**Do we need support for the agent to work?** No. Support is optional; it covers monitoring, updates, the quality report and a named contact. Without it the agent keeps running, but nobody updates it.

## One paragraph is enough

Send the document type, the monthly volume and where the data has to live: [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I reply with a pilot plan and a quote. Scope and steps: [pilot page](/pilot/) and [offer page](/offer/).
