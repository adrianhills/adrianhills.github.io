---
layout: post
title: "The AI-Native Program Operating System"
date: 2026-11-25
description: "TPM work is gather, verify, and communicate. Here is the operating system I use: seven gated flows, a claims ledger, and a five-day plan to build your own."
tags: [tpm, ai, tools, program-management]
slug: ai-native-program-operating-system
published: true
image: /assets/x/seven-layers/og.png
---

I don't ask an AI to write my status update.

I ask it what changed, what's at risk, and whether every claim traces back to a source I can open. Then I write the sentence only I can write — the trajectory, the decision needed, the ask — and I press send.

That loop is the operating system. The [20 skills I published earlier](/writing/2026/ai-native-tpm-skills/) are the catalog: one skill, one job, from kickoff through retrospective. This post is the system that runs them. Seven flows. A gate on everything that reaches another person. And a five-day plan to stand up a smaller version of the same thing.

The catalog is live at [adrianhills.github.io/ai-pgm](https://adrianhills.github.io/ai-pgm/). I built the examples in Claude Code, but every layer maps to any agent that can read a rules file, run tools, and be scheduled.

## TPM work is gather, verify, communicate

Most of the job still has the same three moves.

Gather is the easy win. An agent can read a tracker, a chat channel, a doc folder, a calendar, and an inbox in parallel, in minutes. This is where most people stop, and it's why so many "AI status updates" read fluently and still miss the one fact that matters.

Verify is the hard part. A fluent, wrong fact in a status post costs more than a missed task. "Shipped," when it didn't. An owner who was actually a room microphone label. A date pulled from a sidebar conversation instead of the system of record. Once people have to double-check your posts, the speed advantage is gone.

Communicate is your voice, and your send. The agent drafts and stages. You read it. You press send. Every time.

I design for trust first and speed second. Speed follows once people stop auditing you.

## Every flow has the same shape

Whether the job is a weekly status, a kickoff package, or a morning brief, the shape does not change:

1. Gather per system — one worker per source, with links.
2. Ledger the facts — each claim gets a source and a time fetched.
3. Draft from the ledger only — answer first, then changes, risks, and asks.
4. Gate it — an audit that can fail the draft.
5. Stage it for me — I edit, then I send.

If a source is unreachable, the agent has to say so. It does not guess, and it does not substitute a nearby document for the system of record.

## The weekly loop I actually run

The loop I run every week is three skills, chained.

`/tpm-rockstar` is a chief-of-staff brief. It reads what moved — messages, tickets, meeting notes — and tells me what actually changed, not what was discussed.

`/comms` triages what needs a reply from me and drafts the easy ones.

`/status-update` turns the week's evidence into an exec summary, with every factual claim traced back to where it came from.

Then I read it, I fix what's wrong, and I send it. The agents draft. I own every word that goes out.

The point is not that the update takes less time, although it does — a status that used to take 45 minutes now takes under ten, on my own clock. The point is that nothing important slips because I was in meetings all week. The sweep still happens. The risks still surface. The ask still gets written.

This is also why I don't start from "write my status update." That prompt invites prose. I want a ledger: what changed, what's at risk, and what I need from the person reading it. Prose comes last, and only from rows I can defend.

## Seven flows, each with a gate

The weekly loop is one flow. I packed six others the same way, because the rest of the job has a repeatable shape too. The names below are the jobs; the gates are the part that makes them safe to delegate.

**1. Status update.** A staged update in my voice. The gate is a claims ledger plus one audit. Any claim that something shipped or closed gets opened live in the system of record. Shipped status comes from ticket history, never from chat or memory.

**2. Meeting to action.** Decisions, owners, dates, and drafts, checked against the full transcript — not the auto-summary. A verifier that never sees the draft checks every owner and date against a quote. A room microphone label is not a person, and it never becomes a task owner. I walk through the five steps, and the gate, in [Meeting Notes to Execution](/writing/2026/meeting-notes-to-execution/).

**3. Launch kickoff.** Channel, pre-read, milestones, owners confirmed first. Team-visible writes wait for my yes. The agent searches for an existing project before it creates a new one.

**4. Verified doc.** Research across sources, then critics for completeness, voice, and links, then a blind claims check. Claims that are still unverified after one repair pass get cut. The doc keeps one URL; I don't let a connector spawn a new copy on every edit.

**5. Triage.** Proposed merges, moves, and owners on a messy board, after a search across teams for duplicates. Before more than a few changes to items other people own, I see the count and one before-and-after sample. The agent proposes in chat. It does not create backlog nobody asked for.

**6. Audit evidence.** Overnight snapshots, evidence drafts, and owner reminders, using the system of record only — never a copied doc that might be stale. Any conclusion about a person has to show up in two independent systems before I would share it.

**7. Morning prep.** One meeting-first page, built overnight: goal, talking points, open asks. One push to me, and to nobody else. I score it: items I actually act on, words I had to read, minutes it cost me. If it stops earning its keep, I revert it.

You don't need all seven on day one. You need one flow you already run every week, and a gate you're willing to trust.

## Build the claims gate before you automate

If you only take one design idea from this, take this one.

When a draft is ready, split it into a numbered list of atomic factual claims. Hand that list — not the draft — to a verifier, so the prose cannot talk anyone into a yes. A script reconciles the verdicts: a contradiction blocks, and support requires agreement plus a quoted source. One repair pass. Whatever still fails is cut, not argued. Keep the ledger, because someone will ask.

Watch especially for claims that something was done. Agents invent those more easily than any other kind of sentence. Open each one live.

I also set autonomy by reversibility, not by how confident the model sounds.

- Scoped to me — my files, my branches, my own tickets: just do it.
- Recoverable writes — drafts, my own PRs: standing go-ahead.
- Other people will see it, or it is hard to undo: confirm first.
- Direct sends to anyone but me, destructive git, silent sharing: blocked in code, not in a paragraph of instructions.

Hooks — scripts that run before or after an agent action and can stop it — are harder to talk around than a rules file. Some fail open, so I test them. The short version of the policy the agent reads every session is: restate my ask, trace every fact to a source from this session, draft and stop, and never guess when a source is down.

I use a strong model to draft and to verify, and cheaper models only to fetch. Fetchers return rows, links, and gaps — never conclusions. Small models will sometimes report a self-check they never ran. Format guarantees belong in code.

## A five-day plan to start

You can stand up a useful version of this in a week, then let it earn the next layer.

**Day 1.** Write one policy file. Ten hard rules, not a manifesto, plus the four autonomy tiers above. Keep step-by-step mechanics out of this file so it stays short enough to be obeyed.

**Day 2.** Add two guardrails in code: the agent may only message you, and destructive commands are blocked.

**Day 3.** Package your most frequent weekly flow as a skill, with its gate. For me that was status. For you it might be meeting notes, or a Friday risk review.

**Day 4.** Put a claims ledger in front of anything that might be shared. Source every fact. Run one audit.

**Day 5.** Schedule one overnight routine and score it for two weeks before you add another. I use three numbers: the share of surfaced items I actually act on, how many words I have to read, and how many minutes it costs me. One fabricated fact, or a morning brief that doesn't show up, is a rollback.

Then keep a list of every correction you make. That list is next month's test suite. I rebuild those corrections as cases on fictional data — a good answer should pass, a planted bad one should fail — and I don't weaken a check just to get a green result. If a skill barely beats the base model, it doesn't ship. I wrote more about that catalog, and what actually changed when I started using it, in [the earlier post](/writing/2026/ai-native-tpm-skills/).

## What this is not

This is not a way to stop doing the job.

The judgment work — which risks are real, which update can wait, what to say in the room versus what to hold — still requires experience, context, and relationship. An operating system does not replace that. It takes the tax off it.

It is also not a prompt you run once. It is a small set of rules, a flow you repeat, a gate you will not skip, and a routine you will retire if it stops paying for itself.

Start small: one rules file, one flow, one routine. Gate everything that reaches another person. Measure what you keep, and retire what you don't.

The tools run. The agents draft. I own what goes out.

If a hiring loop asks how you use this, don't describe the system. Show an artifact it produced. I wrote about walking into that question with evidence, not a tool list, in [How Do You Use AI? Show an Artifact, Don't Describe One](/writing/2026/how-do-you-use-ai/).

---

*The 20 skills behind this system, and a day of them running on events and on a schedule, are at [adrianhills.github.io/ai-pgm](https://adrianhills.github.io/ai-pgm/). More writing at [adrianhills.github.io](https://adrianhills.github.io).*
