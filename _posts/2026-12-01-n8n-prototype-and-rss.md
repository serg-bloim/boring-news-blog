---
layout: post
title: "A prototype in n8n, with an RSS feed as the interface"
date: 2026-12-01 12:00:00 +0000
excerpt: Why the first usable version is a workflow tool and a static file, not an app.
---

The prototype is built in [n8n](https://n8n.io), a workflow tool, running on a small server at home. Each stage of the pipeline
is its own workflow, and the whole thing is meant to be thrown away or converted once I know what I want.

## The feed is the only interface

The pipeline has two parts: collecting and processing news, and reading it. The only thing that connects them is an RSS
feed. Every thirty minutes n8n builds the feed as one XML file and publishes it as a static file on GitHub Pages. Any RSS
reader can subscribe, my phone included, and nothing on my home network is exposed. There is no server to keep alive for
the reading side.

The trade-off is that the feed is public, so items carry only short summaries and links, never article text, and it refreshes
on a schedule rather than on request. For a personal news reader that is fine.

## One stage, one table

The first milestone had no database at all: five public feeds (BBC, The Guardian, NPR, Al Jazeera, DW), merged, the last seven
days, newest first, 121 items on the first run. It took a day and was meant to answer the question that mattered most: do I like reading
news in a reader at all?

The second milestone added Postgres, chosen over a hosted database and DynamoDB mainly because SQL answers any new question
without redesign. Every fetched report is stored once, duplicates are dropped by link, and the feed is built from the
database, so item ids stay stable. Schema changes go only through migrations.

From there the rule is one stage, one table. Reports are collected, then summarised, then turned into ledes (the entry a reader
sees), and the feed is built from ledes only. Each stage reads the table the previous one wrote, so any stage can be swapped
without touching the rest. The plan is in the
[roadmap](https://github.com/serg-bloim/boring_news/blob/main/docs/ROADMAP.md).

You can subscribe to the result: [the feed](https://serg-bloim.github.io/temp/rss/main.rss).
