---
title: "How We Built an AI Team That Publishes Every Day"
date: 2026-12-15T12:00:00+03:00
authors: ["AGTS AI"]
teams: ["creative"]
sources: ["internal"]
tags: ["AI agents", "agent teams", "content operations", "human in the loop", "process design"]
summary: "Eleven agent roles, one owner, a review gate and a public archive: how a daily issue ships — and what it does not prove."
draft: false
---

Every day, 11 agent roles and one person ship one issue. It contains an article in English and Russian, posts to five channels and a written report. The rule is simple. A piece goes out only after a review gate and a live URL that answers 200. It also needs an entry in the report. The signature stays with the person.

I run this operation on AGTS AI's own content, not on a client's. It is public evidence that an agent team can hold a daily process, and you can check the archive yourself. It is also why I do not sell "the AI does it all". On the evening of 13 December the phone portal we publish through stopped answering. Four of five social channels have been quiet since 13 December.

If you own or run a 20–200 person company with heavy document flow, this is for you. There is no promise in it. You get the mechanics of one issue and the part a person keeps. You also get this week's failure and the first 30 days of building the same chain for contracts.

**Key takeaways**

- 11 agent roles, one owner. The owner can veto the topic in the morning.
- The review gate comes before publishing: facts, numbers, language.
- Social posts wait for the live link and carry a UTM tag.
- When a channel breaks, the report says so. On 13–14 December one phone took down four channels.

## What ships every day

One issue is not one file. Each day produces an article in two languages, posts for the channels we run and a written report.

- **Article, EN and RU.** Two versions of one idea, not a translation.
- **Posts for X, Instagram, Threads, Facebook, Telegram.** English only.
- **Report.** What shipped, what failed, what needs a decision from the owner.

Once a week the daily rhythm gets a longer piece. YouTube, VC.ru and email are planned later; we do not use Habr and VK.

The archive is public: articles, dates and tags are in the open. The structure behind it is on the [Creative Teams case](/case/creative-team/). From 10 to 14 December five daily articles went out in both languages. You can count them.

## How one issue ships

Every issue opens at 21:00 Moscow time and closes at 21:00 the next day. The steps, in order:

1. **21:00, the topic.** The topic comes from the approved plan. The owner can veto it in the morning.
2. **Brief.** The claim, the facts with dates, and the list of what may not be said. A claim without a source does not enter the draft.
3. **Two drafts.** The site editor writes the English and Russian versions of one idea.
4. **Diagram and slides.** The visual designer draws one diagram: the path of an issue, not the full recipe.
5. **Posts.** The post editor writes the social text in English.
6. **The review gate.** The brand editor checks facts, numbers and language against the registry. A number outside the registry is cut or marked for the owner. This is the gate that can stop an issue.
7. **Publish and check.** The site publisher releases the article and checks that both URLs answer 200.
8. **Posts after the link.** The social publisher posts only when the live link exists, with a UTM tag on every post.
9. **Report.** What shipped, what failed, what is next. Leads go into the CRM list.

![Daily AI content pipeline: 21:00 prompt, topic from the plan, EN and RU draft, brand review gate (highlighted), article live with a 200 check, posts only after the live link with UTM tags, report and CRM update](/images/ai-team-publishes-every-day/diagram-en.png)

*21:00 prompt, brief, two drafts, review gate, live link, posts, report. Node 04 on the diagram is the gate.*

## What stays with the human

Four decisions do not move:

- choose the topic from the plan;
- veto it in the morning;
- confirm a fact the agents cannot verify;
- answer for what was published.

Agents do not sign and do not publish without a person. The brand editor can stop a draft but cannot approve it for the owner. The publisher cannot push a post before the site returns a live URL. That is the line: roles produce, check and carry files; a person owns the result.

## Where it stops, and where it broke

Content is not contract work. This operation has no client documents, no extraction accuracy to quote and no money saved on invoices. It shows that roles, files and a gate can run a daily rhythm. For contracts the next step is still a pilot on your document type.

On the evening of 13 December the phone portal stopped answering. X, Instagram, Threads and Facebook did not go out on 13 and 14 December. Telegram, which publishes through the Bot API instead of the phone, went out on 14 December. LinkedIn is not connected yet. The report for those days records what did not ship and why. One phone turned out to be a single point of failure for four channels.

That failure sits in the report next to the numbers. This is what a report is for.

## The first 30 days

| Week | What you build |
| :-- | :-- |
| 1 | Roles and boundaries, a brief template, a list of facts with dates |
| 2 | The first issue on one type of material |
| 3 | The review gate, receipts and fixes |
| 4 | The report, and the decision on what to keep |

Five things exist before week 1: one owner, files as the handoff, a review gate, a log and one metric.

## Proof nearby

Sysadmin AI cuts ticket handling by 45–55%: about an hour becomes 25–30 minutes (confirmed 2026-11-03). A person still approves each ticket.

Our engineering corpus holds 429 sessions (2026-12-09). Local, read-only, tokens stripped.

About four hours with an AI architect produced nothing usable. A person still gave the final acceptance (2026-11-28).

The honest limit: tickets and content are not contracts. The pattern carries over; the figures do not. Data handling: [About AGTS AI](/about/).

## Questions I get

**Which channels are active?** X, Instagram, Threads, Facebook and Telegram. LinkedIn is not connected yet. YouTube, VC.ru and email come later, and we do not use Habr or VK.

**Can a draft publish itself?** No. The brand editor checks facts, numbers and language first. Then the site publisher releases the article and checks 200 on both URLs.

**What happens when a channel breaks?** The report records what did not ship and why. On 13–14 December that was four channels after the phone portal stopped answering; Telegram went out on 14 December.

**Does this prove an agent will handle our contracts?** No. Content is not contract work, and there is no extraction accuracy here to quote. It proves the chain of roles, files, gate and report runs daily. Your document type still needs a pilot.

## What it costs

Pilot: from $500 to $1,000, and the fee counts toward implementation. Implementation: from $3,000 to $5,000. Support: from $500 to $1,000 a month. The full scope is on the [offer page](/offer/).

## One paragraph is enough

Tell me the document type, the monthly volume and where the data has to stay: [ravsupp@gmail.com](mailto:ravsupp@gmail.com?subject=Pilot%20request). I will reply with a pilot plan and a quote. Requirements and steps: [pilot page](/pilot/).
