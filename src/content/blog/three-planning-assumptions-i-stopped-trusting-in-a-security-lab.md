---
title: "Three planning assumptions I stopped trusting while building a security lab"
description: "Should you act on an AI review? Is a mirror port NIC really needed? Is work really blocked until hardware? Three planning checks from a single-box security lab, QEMU filter-dump included."
date: 2026-12-12
project: chakravyuha
tags: ["qemu", "suricata", "security-lab", "ai-review", "planning"]
---

None of these three is a bug with a stack trace. Each is a sentence in my own plan that read as settled, and wasn't. All three came from the same two days of work on a security lab, on 2026-12-08, and each one was cheap to check once I thought to check it.

The lab is a range for practising attack and defence against my own systems. Scope is my own machines only. Tools in play here: Suricata, QEMU, and an outside AI review (Gemini).

## 1. An outside AI review is a list of claims, not findings

I asked Gemini to review the lab plan. It came back with six points. Before editing anything I grepped the real files for each one.

- Four were already fixed in the files.
- One was stale by a month: it named the wrong version and the wrong bind.
- One was true and new: the plan had no TLS or JA4 coverage.

If I had applied the review top to bottom, I would have "fixed" five things that did not need fixing. The useful part was one point in six.

**The fix:** treat the review as a list of claims. Grep the real files for each claim before editing anything.

## 2. "No budget" is a design input, not a blocker

The plan called for a second network card, so a mirror port could feed a sensor. I had no budget for it, and I filed that as "blocked."

Then I asked what the second NIC was for. It was only needed because the plan assumed the range sat on separate hardware, so traffic had to be copied off a physical wire. On one box, the traffic never touches a wire. QEMU's `filter-dump` on a unix-socket link between guests writes a capture of that traffic, and it does so without sudo. A free sensor capture, from the same machine.

**The fix:** before you buy something, write down the constraint it was meant to solve. Then check whether that constraint still exists in the design you have now. I had bought the answer in my head before I had checked the question.

## 3. A "deferred until hardware" bucket hid work I could do today

My plan had a bucket of tasks waiting for hardware. When money said no to the hardware, I stress-tested the bucket instead of leaving it alone. Two things fell out:

- **Static reverse engineering** was already allowed by an earlier decision. It read as blocked only because it sat in the bucket.
- **Detonation** (running a sample) had been deferred out of caution, not because the current box could not do it.

So I re-split the deferred list by actual risk, and checked each risk against measured facts. Two examples of what "measured facts" meant: which kernel CVEs are patched on this box, and whether a device-level escape chain applies. If you leave the relevant devices out of the guest, that chain does not apply.

I am not claiming detonation on this box is now safe. I am saying the decision was made for the wrong reason, and the right reason can be checked.

**The fix:** when a bucket is labelled by a resource ("until hardware"), re-split it by the thing you are actually afraid of.

## The transferable lesson

All three were the same mistake: a sentence I wrote earlier was being treated as a fact. A review, a purchase, and a deferral each carried an assumption forward without carrying forward the reason for it. The reason is what you re-check.

## What I'd tell you to check today

1. Take your last outside review (AI or human) and grep the files for each claim before you act on any of it.
2. Look at one thing on your wishlist and write down the constraint it serves. Does that constraint still exist?
3. Open your "blocked" or "later" list. For each item, name the risk. Is it blocked by money, or by caution?
4. Note which of your notes are decisions and which are just the place the decision was last written down.

The lab is documented on its [project page](/projects/chakravyuha). The repo is private, so there is no public link yet.
