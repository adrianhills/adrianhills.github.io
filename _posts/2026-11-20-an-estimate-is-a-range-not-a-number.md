---
layout: post
title: "An estimate is a range, not a number"
date: 2026-11-20
description: "A task duration is a distribution, not a single date. How I use the three-point estimate — and why a symmetric estimate finishes on time only half the time."
tags: [tpm, planning, program-management]
image: /assets/images/og-estimate-is-a-range.png
---

Your estimate isn't a number. It's a range.

That shift changed how I ask for dates on every program I run. The technical idea sits at the center of PERT, but most teams still ask a single question: "How long will this take?"

That question almost guarantees a single number. And a single number is a bad description of work that hasn't happened yet.

## A duration is a distribution

The shift is this: a task duration is not a number, it's a distribution. Pretending otherwise is the root of most blown schedules.

So don't ask for one number. Ask for three:

- Optimistic — if this goes unusually well.
- Most likely — the realistic case, not the hopeful one.
- Pessimistic — if the usual things go wrong, and a few unusual ones do too.

That's the basis of PERT. The expected duration is (optimistic + 4 × most likely + pessimistic) / 6. The standard deviation is the range (pessimistic minus optimistic) divided by six.

You can roll that up a critical path: use expected durations to get a project mean, and sum the variances along the path. Because you're adding many uncertain activities together, the project duration starts to look like a bell curve. That is when you can finally answer the question leadership actually asked — not "what's the date," but "what's the chance we make this date?"

## Two assumptions that break in the real world

Here is where PERT quietly fails, and this is the part I use as a TPM.

First, it assumes one path constrains the program. In reality, a path that is only a little shorter in expectation can still finish later than the "critical" one, because its uncertainty is different. Always check the near-critical paths. A second path can have a meaningful chance of finishing later than the one the network called critical.

Second, it assumes activity durations are independent. They're not. Real delays cluster around shared causes — a vendor, a review board, a platform migration, a holiday week. When one thing slips, a family of related work tends to slip with it. If you treat those as independent, you will be more confident than you should be.

## The planning fallacy, and four counters

The human side is the planning fallacy: we systematically underestimate time and cost because we imagine the success scenario, ignore our other obligations, and underweight history.

Four counters actually help:

1. Ask someone else. The bias largely evaporates when you estimate someone else's task instead of your own.
2. Use historical data. How long did similar work actually take?
3. Run a pre-mortem. Imagine the work badly overran, and ask what caused it. That "prospective hindsight" surfaces risks you'd otherwise miss.
4. Build monitoring with enough psychological safety that people can say they're behind.

One last point, and the one I repeat in planning rooms: if your estimate is symmetric — if the mean equals the most likely — then "on average on time" means you finish on time only half the time. Set a committed deadline against your risk appetite, not against the mean.

When someone asks me for a date, I give them a range, the assumption underneath it, and the date I'd actually commit to at the risk level they care about. That's the estimate. The number in the middle is just one point on it.
