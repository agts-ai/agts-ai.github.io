---
title: "How article intake works"
date: 2026-12-08T10:00:00+03:00
authors: ["Engineering"]
teams: ["engineering"]
sources: ["internal"]
tags: ["process", "publishing"]
summary: "A draft lands in the repository, Hugo builds it, and Pages publishes it. Here is the path from an idea to a live page."
---

This hub exists so that team materials do not get lost in chats and scattered documents. Every article has a team, a source and a date, which is how you can tell where a text came from and how the archive grows.

## The path of an article

1. The author creates a draft in `content/en/articles/<year>/<slug>.md` (or under `content/ru/` for Russian).
2. The header records the team, the source, tags and a short summary.
3. The draft stays with `draft: true` and is not published.
4. After review the flag is removed and the commit goes to `main`.
5. GitHub Actions builds the site and publishes the new version within a couple of minutes.

## What it gives us

- **Transparency.** You can see who wrote the material and where it came from.
- **History.** Git keeps every edit; nothing disappears.
- **Speed.** A new article is one file and one commit.

> The rule is simple: if a material is not in the repository, it is not in the archive.

From there it is just header discipline: team, source and a short summary are mandatory.
