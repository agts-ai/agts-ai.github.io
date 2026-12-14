---
title: "How to Measure an AI Contract Pilot: Three Numbers"
date: 2026-12-13T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["engineering"]
sources: ["internal"]
tags: ["contract review", "AI pilots", "evaluation", "AI agents", "operations"]
summary: "Extraction per field, minutes per document and accepted risk flags: how to set thresholds before the first file so a pilot can say stop."
draft: false
---

Two weeks. Ten to twenty contracts. Three numbers agreed before anyone opens a file: extraction per field, minutes per document against your baseline, flags a reviewer accepted. Agree the thresholds later and you have bought a presentation.

This is for the owner of a 20–200 person company who saw the demo. The question is whether the agent survives your own paperwork.

The subject is measurement: where the threshold sits, what accuracy needs, how the baseline is taken.

## Why a threshold before the first file

Set the pass mark after the result and the result gets fitted to it, explanation included. Nobody plans that.

Day one is paperwork: what counts as correct, what counts as a miss, minutes before the agent existed, which score means stop. All signed before the first PDF.

It protects me too: an agreed threshold lets me say "this failed" without an argument.

## Accuracy needs a denominator

"98% accuracy" from a demo means nothing without three things.

**Fields.** Twenty-plus things in a contract, not equally hard. Payment term is not liability cap. 98% on one field is not 98% on the contract.

**Set.** Ten to twenty signed, scanned, amended documents. Not templates.

**Labeller.** Whoever reads contracts today, not me, not the agent. Disagreement goes in the report.

Example, not our result: twenty contracts, three fields. Payment term 20 of 20, amount 19 of 20, termination notice 15 of 20. The field whose error costs money is the weak one.

## Baseline first

Minutes per document: week one, same documents, same person, stopwatch, before the agent touches them. Otherwise you compare the agent to a memory of "it used to be faster".

Two or three hours of a reviewer's time. Skip it and the time number cannot fail, so it proves nothing.

## Three numbers

Three numbers, one set of documents, one report.

| Criterion | How it is measured | What it proves | What it does not prove |
| :-- | :-- | :-- | :-- |
| Extraction, per field | Field scores on labelled documents | Which fields are usable | That the contract is read right |
| Review time | Stopwatch, same documents, same person | Whether the day shrinks | That the hour is spent well |
| Risk flags | Accepted flags, noise, missed dangerous clause | Whether flags can be trusted | That nothing else was missed |

![Contract review pilot: 10–20 documents, baseline review time, labelled set, three measured numbers, report with go, change scope or stop](/images/2-week-pilot-10-contracts-what-we-measure/diagram-en.png)

*A baseline, a labelled set, three numbers, one report that can say stop.*

## Ten business days

| Days | What happens | What you get |
| :-- | :-- | :-- |
| 1–2 | NDA, sample, field list, thresholds signed | Pass/fail definition |
| 3–4 | Schema, first rules, three documents | A draft on your formats |
| 5–8 | Whole batch, corrections, every miss logged | Error log with causes |
| 9–10 | Scoring, report | Three numbers, verdict, limits |

A pilot needing a quarter is an implementation with a trial label.

## What a failure looks like

Failure rarely means all three numbers are bad.

**Accuracy passes, time fails.** Someone re-reads every field before signing. Accuracy was never the bottleneck.

**Flags get noisy.** Say forty flags on twenty contracts, four worth reading. The reviewer stops reading; the dangerous clause is the thirty-ninth.

**A dangerous clause is missed.** This stops everything: a missed liability cap is a signature under text nobody read.

The report names which one failed. Not "there are nuances".

## What stays with you if it fails

The report with every miss, the extraction schema, the rule list, what the agent cannot do. You pay the pilot fee; the test environment is deleted on request; no implementation invoice.

## Proof: the same discipline, on tickets

Sysadmin AI handles a ticket 45–55% faster, from about an hour to 25–30 minutes (confirmed 2026-11-03), because the baseline was taken before, on the same tickets.

Creative Teams: 11 agent roles, one person, daily publishing, a public archive. A person approves, the log records. Corpus: 429 sessions as of 2026-12-09, local, read-only, tokens stripped.

Tickets, not contracts: the contract agent is in pilot, no client numbers yet. The method transfers; a case does not. How the team runs: [Creative Teams](/case/creative-team/). How data is handled: [About AGTS AI](/about/).

## What it costs

Pilot: from $500 to $1,000, credited toward implementation. Implementation: from $3,000 to $5,000. Support: from $500 to $1,000 a month — [offer page](/offer/). The report you keep either way.

## One paragraph is enough

Send the document type, weekly volume, where the data must live: [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I will reply with the thresholds I would propose for your documents. Requirements: [pilot page](/pilot/).

