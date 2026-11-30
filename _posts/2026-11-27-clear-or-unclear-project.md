---
layout: post
title: "Clear or Unclear? Score a Project Before You Staff It"
date: 2026-11-27
description: "Before you staff a program, score how clear the outcomes and methods are. Here's the diagnostic I use, and how that score changes the team I ask for."
tags: [tpm, program-management, staffing]
slug: clear-or-unclear-project
published: true
image: /assets/images/og-clear-or-unclear.png
---

Is your project clear or unclear? Score it before you staff it.

That is the whole method, and it is the step most teams skip. They hear a date, ask for a team, and hope clarity will arrive once people are busy. Sometimes it does. More often, a large team makes an unclear program look like progress: tickets move, meetings fill the week, and the outcome stays a slogan until it is expensive to change.

The diagnostic I use is simple. I rate the work on two axes, from 1 (vague) to 10 (clear): how clear are the outcomes you must deliver, and how clear are the methods you will use to deliver them? Then I plot it. The score is not a grade. It is a staffing decision.

What follows is how I use it on programs I run — including what I do with each part of the grid, and why I will not staff a delivery team against a low score.

## How I actually score it

I write the two numbers down. I do not average them into a feeling.

**Outcomes** are clear when I can say, in one sentence, what will be true when we are done, who it is for, and how we would know we missed. A date helps, but a date without a definition of done is just a calendar threat. "Improve reporting" is not an outcome. "By the planning freeze, finance can pull last week's numbers without a manual spreadsheet pass" is closer.

**Methods** are clear when we know the shape of the work: the system of record, the main build sequence, the teams who have to change something, and the dependencies we cannot wish away. I do not need a perfect design. I need to know whether we are walking a path we have walked before, or inventing one.

I score with the people who can actually change the outcome, not in a private notebook. If we disagree by more than a couple of points, that disagreement is the finding. It usually means two leaders think they have already agreed.

I do not spend a workshop on this. Twenty honest minutes beats a half-day of calibration theater. Then I write the scores where the team can see them, with one line of evidence for each number. If I cannot point to a sentence, a ticket, or a decision, the number is a wish.

## The four places a score can land

Here is how I read the grid.

The top right — clear outcomes, clear methods — is the work I am willing to staff to a plan: a workback from the date, a critical path, a capacity check, a delivery team that can run.

The bottom left — vague outcomes, vague methods — is the danger quadrant. Programs here run late, spend more than anyone intended, and frustrate the people waiting on them. The mistake is not the low score. The mistake is hiring as if the score were high.

The bottom right is a failure mode I call a hammer looking for a nail: the methods are clear, the outcomes are not. The team knows how it wants to work — a platform, a process, a preferred stack — and is looking for a problem that will justify it. That is not a staffing plan. That is a solution in search of a brief. I stop and define the outcome before I add people.

The remaining quadrant is the one people under-name: clear outcomes, unclear methods. You know the destination and not the path. That is real work, and it is not the same as being lost. It is discovery. I staff it like discovery — a smaller, more senior slice, with timeboxed spikes — not like a factory that is missing a few tickets.

## A composite, with no company named

Here is a composite. Leadership wants "a single place for admins to export an audit log," in time for a contract renewal. Someone already sketched a page. An engineer thinks it is a weekend if they can query an existing table. Legal thinks "export" means a retention policy, a redaction rule, and an access review. Security has not been asked.

If I score it honestly, outcomes might sit around a 4: the sentence sounds clear, but "export" is doing too much work. Methods might sit around a 3: there is a sketch and a hopeful table, not a path. That is the danger quadrant, dressed up as a small ask.

Staffing a squad against that score would produce a page that exports the wrong thing, or the right thing for one stakeholder and a surprise for the others. Scoring it first changes the first two weeks. I do not ask for a squad. I ask for a short, named discovery: one product partner, one engineer who has seen the data, one conversation with legal, and a date to rescore. The output of that slice is not a build. It is a tighter outcome, a real method, and a staffing ask that matches both.

That is the same instinct I use in [a program's first two weeks](/writing/2026/front-load-first-two-weeks/): spend influence while it is still cheap. The score tells me what those two weeks are for.

## What I do with a low score before I ask for people

A low score is a to-do list, not a verdict.

If outcomes are unclear, I go back to the five kickoff questions I use at the start of a program: what is the outcome and the date, what is fixed versus flexible, who owns the decisions, what is the critical path, and what does failure look like. I wrote about how those questions sit inside a wider [program operating system](/writing/2026/ai-native-program-operating-system/). I do not hire a team to discover the brief in stand-ups.

If methods are unclear, I buy information on purpose. A spike with a written question and a date. A prototype that is allowed to be thrown away. A walk through the system of record with the people who actually operate it. I want the score to move because we learned something, not because we got more confident in the hallway.

I also write down what would have to be true to move the work up and to the right. "We need more people" is rarely the first thing on that list. "We need to agree whether this is a file, an API, or a weekly email" often is.

Only then do I make a staffing ask. The ask should match the quadrant, not the volume of the request.

- Clear / clear: staff to the plan. Check capacity before you promise the date.
- Clear outcomes, unclear methods: a small senior group, timeboxed discovery, a rescore date. Do not hire a large build team to find the path.
- Clear methods, unclear outcomes: pause the build instinct. Write the outcome until a critic can score it above a shrug. Then rescore methods, because a method that served a vague goal may not serve a real one.
- Unclear / unclear: the smallest team that can frame the work, with an explicit end to the framing period. If we cannot move the score in that period, the honest output is "not ready," not a quiet expansion of scope.

I treat the rescore date as a real meeting, with the same people who set the first numbers. If the score has not moved, I do not add staff to compensate.

## What this is not

This is not a reason to stall forever. Unclear work still needs a start. It needs a different start.

It is also not a claim that every program must reach a 10 and a 10 before anyone writes code. Some work will never be that clean, and some discovery has to happen in the product. The point is to stop pretending a 3 and a 3 is a 9 and a 9 because the date is uncomfortable.

The score is a snapshot. When the outcome changes, or a dependency disappears, or a spike answers the method question, I score it again. A stale score is just another kind of slogan.

And it is not a substitute for judgment. A grid will not tell you which stakeholder is being polite and which one will reopen the brief in week six. It will tell you whether you are about to staff a plan, a discovery, or a hope. That is enough to change the first conversation.

## Score it, then staff it

I have come to treat this as a gate, the same way I treat a claims check before a status update goes out. The team is the most expensive decision I make in the first two weeks. I will not make it on an unscored brief.

Write the two numbers. Write one line of evidence under each. If the score is low, change the work or change the ask. Then, and only then, ask for people.

---

*I use this score in the first two weeks of a program; that sequence is in [Front-Load: What I Do in a Program's First Two Weeks](/writing/2026/front-load-first-two-weeks/). For the operating system I run after the start, see [The AI-Native Program Operating System](/writing/2026/ai-native-program-operating-system/). Everything else I've written starts at [Start here](/start/).*
