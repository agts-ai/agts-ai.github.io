---
title: "On-Prem AI Agents for Contracts: Where Data Goes"
date: 2026-12-12T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["on-prem", "contract review", "AI agents", "data privacy", "architecture"]
summary: "An on-prem AI agent leaves three copies of a contract: on disk, in the model, in the logs. The data path, step by step, and what to ask a vendor."
draft: false
---

A contract that goes through an AI agent leaves three copies: on your disk, in the model that read it, in the logs. On-prem answers for the first and the third. Not for the second — that depends on which model ran and what you sent it.

So "we are on-prem" is not an answer. On-prem is three decisions, not one checkbox. A vendor who answers only "our solution is on-prem" and never names the model or the log store has skipped two of them.

This is for companies of 20–200 people where one person still reads most contracts and invoices.

## Key takeaways

- Three copies, three decisions: storage, processing, logs.
- A local model keeps documents on your hardware; hard scans read worse.
- An NDA covers liability, not architecture. Logs are the audit.

## The path of one contract

| Step | What happens | Where it lives | Who can open it |
| :-- | :-- | :-- | :-- |
| Inbox | Mailbox or shared folder | Your server | You, mailbox admin |
| Parse and OCR | Text extracted | Your server | Service account |
| Queue | Waits for its turn | Your server | Queue operator |
| Model | Text interpreted | Your machine or API | You or vendor |
| Fields and flags | Summary, amounts, flags | Your server | Reviewer, you |
| Approval | Signs off or returns | Your system | Approver |
| Archive | Version and result | Your storage | Archive owner |

The model is the only stop that can sit outside your network. The rest is yours — if built that way and the backup stays home.

![On-prem contract agent data path: local parsing, queue, model, extracted fields and flags, human approval, archive](/images/on-prem-ai-contracts-where-data-goes/diagram-en.png)

*From inbox to archive. The model is the one that can move outside the line.*

## Three places, not one

"At the client" means something different in each place.

| Place | What it means | What to ask |
| :-- | :-- | :-- |
| Storage | Documents, fields, archive on your disk | Backups? Keys? |
| Processing | Model on your hardware or a vendor API | What text is sent? Retained? Trained on? |
| Logs | Prompts, answers, access, model version | Where? Who reads? Deleted when? |

Local storage with cloud processing works if it is a decision.

## Three setups, and what each costs

**A. Fully local model.** Parsing, model and logs run on your hardware. You need a machine that runs the model and someone to keep it alive. On badly scanned or heavily amended documents a local model reads worse than the largest cloud models — that is my experience, not a benchmark. Most control, highest fixed cost.

**B. Hybrid.** Parsing, extraction and archive stay local. Only the fragment needed for one question goes to the model, under a contract that excludes training. The boundary is what you send: one page, not the folder. Control depends on retention terms as much as on your server.

**C. Cloud agent.** Everything sits with the vendor. Fastest start, least work, lowest control.

None of the three is always better, and on-prem is not automatically cheaper: hardware, power, uptime are real costs. Pick by what you must keep.

## What stays with you

Documents, fields, logs, access rights and the archive stay yours, if built that way. What leaves is the text you send to the model — measurable by pages, not folders.

An NDA covers a breach after it happens. It does not stop text from leaving.

## Logs and access

An audit is a record, not a sentence in a contract. Per document: who opened it, what was extracted, which model version ran, who changed the result, when it is deleted.

Retention is part of the design: full-text logs kept a year are a second copy you did not plan.

## Where it breaks

- **Scans.** OCR on a photographed page loses text, sometimes the clause.
- **Handwriting.** The pen mark overrides the printed term.
- **Email.** The signed PDF is not the agreement.
- **Non-standard contracts.** The further from the template, the more misses.
- **Small local models.** Clean PDFs read well, messy scans badly.
- **Responsibility.** On-prem does not remove human-in-the-loop. Someone still approves and signs.

## The first 30 days

**Week 1 — audit.** Document types, volume, where data may live. Choose the contour first — local, hybrid or cloud — then the model.

**Weeks 2–3 — pilot.** 10–20 real documents through one section, labelled by your reviewer. $500–1,000, credited toward setup. Setup runs $3,000–5,000; support $500–1,000 a month.

**Week 4 — decision.** Three numbers: extraction per field, minutes per document against baseline, text sent to the model. If the third is bigger than expected, the boundary sits wrong.

## Proof: we already run this way

Creative Teams — 11 agent roles, one person, daily publishing, a public archive — runs on the gates above: a person approves, the log records it. My corpus is 429 sessions as of 2026-12-09, stored locally, read-only, tokens stripped before export.

Honestly: the contract agent is in pilot, no client numbers on contracts yet. The method transfers, not a case. How the gates work: [Creative Teams](/case/creative-team/). How we handle data: [About AGTS AI](/about/).

## One paragraph is enough

Send the document type, monthly volume, where the data must live: [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I will answer with what the agent extracts, flags, misses, and which part of that text ever leaves your network. Scope: [pilot page](/pilot/); prices: [offer](/offer/).
