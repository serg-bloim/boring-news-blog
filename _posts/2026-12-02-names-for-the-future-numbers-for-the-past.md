---
layout: post
title: "Names for the future, numbers for the past"
date: 2026-12-02 19:08:45 +0000
excerpt: I renumbered my project plan twice in two days. Now planned work gets a name, and only work that has started gets a number.
---

I renumbered my own roadmap twice in two days, and both times the job was the same: find every document that said "M12" and
make it say "M13".

Here is how it happened. The prototype was planned as eight milestones, M6 to M13, numbered in the order I meant to build
them. On 1 December I wanted an inspection page between the summaries and grouping, so it became M9, and the old M9 to M13
turned into M10 to M14. The next day I wanted a blog, put it after the inspection page, and the old M10 to M14 became M11 to
M15.

## What a number cost

Planned milestones were mentioned by number in 11 files, about 40 times: the roadmap, the milestone index, and the documents
of finished milestones that said where grouping would come, as "(M12)". A search-and-replace cannot tell a live reference
from a changelog line that records what a number used to mean, so each pass was done by hand. And a number in an old line
is wrong the moment the next milestone is slipped in.

## One number, two jobs

The number was doing two jobs at once. It was an identifier that other documents point to, and it was a place in the queue.
Inserting work changes the queue, and the identifier has to follow it.

My first thought was a prefix: `F1`, `F2` for future work, `M` for what has started. But `F2` is still a position, so
slipping something in front would shift the F numbers the same way. The fix was to stop using one label for both jobs.

## The rule

Every milestone has two properties:

- a **slug**, a short name assigned when the milestone is planned, which never changes (`grouping-v1`);
- a **number**, assigned when the milestone starts, in start order, which never changes either.

They live in one table in the milestones page, with `#` where a planned milestone has no number yet:

| Number | Slug | Status |
|---|---|---|
| M10 | `project-blog` | implemented |
| # | `grouping-v1` | planned |

The order of the planned rows is the plan, so slipping work in means adding or moving a row and renaming nothing. The
milestone's document is written when it starts, not before. In text, a milestone is `M15` by number, or `M-grouping-v1` by
slug. Both stay valid, and anything that refers to work that has not started uses the slug, so it never goes stale.

The cost is that a planned milestone has no number to remember, so I have to learn the names. The reasoning and the
alternatives I dropped are in [ADR 007](https://github.com/serg-bloim/boring_news/blob/main/docs/decisions/007-milestone-slug-and-number.md).

## Not solved yet

Nothing checks that a slug mentioned in a document exists in the table; the `M-` prefix would make such a check possible, but I
have not written it. And I do not know whether the names stay readable at thirty milestones. Ask me again at M30.
