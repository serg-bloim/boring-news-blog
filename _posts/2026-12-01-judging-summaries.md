---
layout: post
title: "Judging AI summaries with an inspection page"
date: 2026-12-01 15:00:00 +0000
excerpt: What went wrong in the first summarising runs, and the page I built to see the results.
---

The first real value of the project is the summary: a language model rewrites each story into one or two factual sentences.
I used Google's `gemini-3.5-flash-lite`, set `temperature` to 0, and put the prompt in one place with a version number, so every
summary records which prompt made it. The rules are short: at most 300 characters, only facts that are in the text, no
opinion, no emotional wording. The story text is treated as data, never as instructions.

## What broke

Three things, all found by running it on real stories:

- **Rate limits.** A burst of 30 calls got "too many requests" for 9 of them, even with retries. The fix was dull: one report
  at a time with a four-second pause. A run of 30 takes about three minutes.
- **Thinking tokens.** The model spends output tokens on thinking. With a 200-token limit, one summary was saved cut in half
  ("British actor Michael Caine"). The limit is now 1024, and any reply that did not finish normally is rejected.
- **A setting the model refused.** Turning thinking off was rejected as a bad request, so I dropped it.

The cost is small. The first 51 summaries used about 10,000 input tokens and 1,300 output tokens, under a cent at the model's
price.

## Looking at the results

A feed only shows the finished summary, which makes quality hard to judge. So a second workflow builds an inspection page
from the database and publishes it, also to GitHub Pages: the summary next to the original title and teaser, one row per
lede. Hovering over a column header says which table and field the data comes from, and a lede opens as a set of cards
(the lede, its reports, their sources) joined by the foreign keys.

The first twenty summaries read against their originals were close paraphrases with no invented facts in the part I compared.
One dropped a name: "Former Philippine president" instead of the person. A summary can be accurate and still lose the one thing
the reader needed, which is the kind of problem I now have somewhere to look at.

The same page will show several reports under one lede once grouping arrives, which is the next big step.
You can see the page here: [inspection page](https://serg-bloim.github.io/temp/inspect/index.html).
