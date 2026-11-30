---
layout: post
title: "Meeting Notes to Execution: From Transcript to Owners and Dates"
date: 2026-11-30
description: "Don't file the auto-summary. After every meeting, turn the transcript into decisions, owners, and dates — then verify each one against a quote before anything is written to the tracker."
tags: [tpm, ai, tools, program-management]
slug: meeting-notes-to-execution
published: true
image: /assets/images/og-meeting-notes-to-execution.png
---

Don't file the auto-summary. File the decisions, owners, and dates.

Most meeting tools will now hand you a recap before you've stood up from the table. It sounds finished. It is usually not. The recap is a story of the conversation. The work is what has to happen next, who owns it, and by when — and whether those three things were actually said.

If I paste the auto-summary into the tracker, I have filed a story. I have not moved the program.

## What I take out of the room

I don't need a better recap. I need a short ledger:

- The decisions that were made, in language I can defend.
- An owner for each one, named as a person, not a room or a function.
- A date for each one, or an honest "no date was set."

Each row has to be tied to a quote from the transcript. If I cannot point to the line, it is not a decision yet. It is a vibe.

This is the second of the seven flows I use to run a program — meeting to action. The rest of the operating system is in [The AI-Native Program Operating System](/writing/2026/ai-native-program-operating-system/). What follows is the flow itself.

## After each meeting

I run the same five steps.

**1. Read the full transcript, not the summary.**

The auto-summary compresses. It also invents a tidiness the room did not have. "The team will follow up on the date" is the kind of sentence a summary loves, and a transcript often does not support. I have the agent read the whole transcript first.

**2. Ledger the decisions, owners, and dates, each tied to a quote.**

One row per item. Claim, owner, date, and the line it came from. If the transcript has a decision and no owner, the ledger says so. If it has a wish and no decision, the ledger says so. I do not let the agent "help" by filling the gap.

**3. Read the channel since the meeting and drop what is already done.**

Meetings leak into chat. By the time I look, someone may already have closed the thing we just assigned. The agent reads the channel and strikes what is done, so I don't re-file work that already moved.

**4. Stage a channel draft plus a list of proposed tracker writes.**

Nothing is posted. Nothing is created. I get two artifacts: a short message I can paste into the channel, and a list of ticket writes — new items, owner changes, dates — still waiting for my yes.

**5. I approve. The agent writes, then re-reads each change.**

After any approved batch, the agent re-reads every object it changed and reports done or failed per item. I do not assume the write landed because the draft looked right.

## The gate

A fluent, wrong owner in a tracker costs more than a missed note.

The gate is a verifier that never sees the draft. It gets the ledger — every owner, every date — and checks each one against the transcript. If the quote does not support the row, the row is cut or sent back, not argued into existence.

One rule I copy into the skill and do not bend: a room microphone label is not a person. "Conf Room A," "Speaker 3," and "the mobile team" never become the task owner. If the transcript does not name someone, the ledger does not invent someone.

I hold myself to a simple standard on this flow: zero wrong owners in anything I send. If a name is wrong, I would rather have an open question than a tidy ticket.

## A composite, because this is where it goes wrong

Here is the pattern, with the names and the program invented.

We had a 30-minute launch review. The auto-summary arrived two minutes later: "Jordan will slip the API date to the 19th and update the tracker. The client team will confirm the migration window."

The transcript said something else. Jordan said, "We should look at the 19th." No one accepted the date. The "client team" was a microphone labeled "Room 4C." Nobody was named, and no one was asked.

If I had filed the summary, I would have assigned a date Jordan did not own, and a task to a room. The verifier's job is to stop that before I ever see a polished draft.

The same standard I use at kickoff applies here. Named owners are confirmed in the system of record, not inferred from a meeting list. I wrote about that, and about leaving a room with a person and a date for the answers you could not lock, in [Front-Load: What I Do in a Program's First Two Weeks](/writing/2026/front-load-first-two-weeks/).

If what the room actually decided is "we need a call from leadership," I do not file that as a task on someone who was in the meeting. I build a menu. That template is in [The Escalation Menu: How to Bring Your VP a Decision, Not a Problem](/writing/2026/the-escalation-menu/).

## What this is not

This is not a way to skip the meeting, or to let an agent speak for me in the channel.

The judgment — which "decision" was real, which owner will actually do the work, what to say in the follow-up versus what to hold — is still mine. The flow takes the tax off finding the raw material, and it stops me from filing a sentence that was never said.

You still approve. The agent drafts. You own the owners.

---

*This is flow 2 in [The AI-Native Program Operating System](/writing/2026/ai-native-program-operating-system/). The earlier catalog includes a [meeting-notes skill](/writing/2026/ai-native-tpm-skills/) that extracts decisions, owners, and dates; this essay is the gated version I actually run after the meeting. Everything else I've written starts at [Start here](/start/).*
