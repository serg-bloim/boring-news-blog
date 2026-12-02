---
layout: post
title: "boring_news: what it is and why"
date: 2026-12-01 09:00:00 +0000
excerpt: A personal news feed that says what happened in one or two sentences and nothing else.
---

Most news arrives wrapped in something: a headline built to make you click, an adjective built to make you feel, a few
paragraphs built to keep you on the page. The information inside is usually a sentence or two.

boring_news is my attempt to keep only that. It gathers stories from public sources and compresses each one into a short,
factual summary. The long-term goals are three: facts only, one entry per event (ten outlets covering the same story become
one item), and no clickbait.

It is a personal tool. There are no accounts and no users but me, and the first output is deliberately modest: a compact list
of the last week's news that I can read in a minute.

## How it started

The first plan was a Python application: a database, an API, a small web page, an RSS importer. I built the first milestones
that way, spec first, with tests, and decided early that the web page would be only a front end: every page reads its data
through the API, so a phone app or a widget could use the same API later. The reasoning is in
[ADR 005](https://github.com/serg-bloim/boring_news/blob/main/docs/decisions/005-api-as-the-boundary.md).

Then I changed course. Before committing to a design, I wanted to find out what the product should be, and a prototype
in n8n is a much faster way to find out than a polished codebase. The next posts are about that prototype.

## What this blog is

Notes written while building: what worked, what broke, what I would do differently. Each post links to the decision records
in the [project repository](https://github.com/serg-bloim/boring_news) rather than copying them, so the repository stays the
source of truth.
