---
name: hackathon-build
description: This skill should be used for any hackathon, bounty build, game jam, 24-hour build, or judged demo project with a submission deadline. It optimizes for one thing above all else, a complete functioning solution at the moment of submission. Trigger on phrases like "hackathon", "bounty", "24-hour build", "judged demo", "submission deadline", "game jam", or the start of any project that will be judged against a brief.
---

# Hackathon Build

## The one thing this skill optimizes for

**A complete, functioning solution at the moment of submission.**

Winners have a whole working prototype. Losers have better parts. At the Aug 2026 MadeThis hackathon, every category winner had a complete functioning solution at submission time, even when losing projects had more polished pieces of the challenge.

The ruling question, asked at every decision and every checkpoint:

> **"Is the full loop working end-to-end right now?"**

Every rule below exists to keep the answer "yes" from the earliest possible hour until the deadline. When any two rules conflict, the one that protects completion wins.

Before doing anything else at hour zero, read `references/lessons-log.md` and confirm every known obstacle in it is handled in this event's plan.

## 1. The Prime Directive

Complete the core essence of what the brief asks, end-to-end, functional, demoable in a real-world scenario. Mission accomplishment is priority one, period.

- The priority order is fixed: **P0** a functional end-to-end version, **P1** real results flowing through it, **P2** polish. Never reorder.
- A whole working loop always beats better parts. Cut features before cutting completeness.
- **Workarounds are legal.** Mini-tools, scrappy scraping, CSV imports instead of APIs, copy-paste flows instead of platform integrations. Scrappy-but-real beats elegant-but-incomplete.
- **The only illegal move is presenting something as live or real when it is not.** Disclosure makes a shortcut legal. The one-line test for any boundary case: "Would I say this out loud to a judge?" Seeded data replayed with disclosure is legal. A silent mock presented as live is a fake.
- Keep the design simple and obvious. Simple UI, simple user flow, simple graphs if the app touches data. Extravagant design actively works against winning. The next step on every screen must be obvious within 5 seconds.

## 2. Define "complete" in hour one: the demo script is the spec

Before writing any code, write the literal demo script into WARPLAN.md at the project root: numbered beats, the exact click path, the sentence spoken over each beat. Working functionality must appear by beat one (judges decide within about 90 seconds). One flow only; if the script runs long, cut beats and the features go with them.

The script is four artifacts in one:

1. **The build spec.** Agents build to the beats.
2. **The scope filter.** Not in a beat = not built. This makes cuts mechanical instead of 4 AM judgment calls.
3. **The video narration.**
4. **The README skeleton.**

Also write into WARPLAN.md: the one-sentence testable "mission complete" definition, and the judging criteria extracted verbatim from the brief. The script may be revised once at the midpoint if the first read of the brief was wrong; after that it is locked.

## 3. Be submittable from hour one: Submission Zero

In hour one, execute the entire submission pipeline for real, at low stakes, adapted to what this event actually requires:

- Create the repo and push a stub.
- Upload a placeholder video (even 10 seconds) to whatever host the rules require.
- Open the submission form and fill every field with placeholders.
- Grant judge access to everything.
- Make one probe call to every candidate data source and log the status codes and rate-limit headers.

Every permission prompt, classifier block, throttle, and account problem fires now, while the operator is awake and a fix costs seconds. From this point on, a valid (ugly) complete submission always exists, and the rest of the event only upgrades it. Zero-score failure is structurally impossible.

**The Sleep Contract.** Classify every planned action as agent-executable, permission-gated, or human-only. A permission-gated action may never be the last step of an unattended run. Gated actions execute before the operator sleeps, or wait in a "Phil's queue" section of WARPLAN.md as exact ready-to-paste commands with a stated deadline. Any unattended run produces its fallback deliverable before attempting anything gated.

Log every blocker hit, and its workaround, to `references/lessons-log.md` so it is never rediscovered.

## 4. Protect completion from the clock

Compute the schedule backward from the deadline, whatever the event length, and write it into WARPLAN.md with named reserved blocks that the build may not eat:

- Submission window (form, upload, final checks).
- Video production.
- One timed end-to-end run-through on the actual machine.
- Sleep.

Rules of the clock:

- **Walking skeleton first.** The thinnest real end-to-end path through every layer gets built before any part gets deepened.
- **The freeze is a turnaround time.** At the pre-computed freeze, feature work stops no matter how close anything feels. Mountaineering rule: submission death happens on the descent.
- **Pre-commit the diverts.** Every risky bet gets an IF/THEN line written in hour one: "IF X is still failing at T-12, THEN fallback Y, no debate." Hard calls get made while judgment is fresh, not at hour 20.
- **Checkpoint question, every checkpoint:** "If the deadline were now, could we submit a complete working solution?" If no, drop everything until yes.
- **Before freeze:** re-read the judging criteria from WARPLAN.md and self-score the demo against them. Then count deliverables like a surgeon counts instruments: video publicly viewable, repo accessible, every form field filled, judge access confirmed, fallback copies verified openable.

## 5. Compound: the lessons log is an amendment queue

After every event, update `references/lessons-log.md`. No prose diaries. Each entry is one of:

- **A rule diff:** old SKILL.md text, new text, and the incident that justifies it. Merge accepted diffs into this file immediately.
- **A known-obstacle row:** the blocker, the workaround, and whether it needs the operator awake.
- **"Observed, no rule yet"** with the cost paid in hours.

Near misses get logged with the same weight as failures. The most valuable lesson from Aug 2026 was a near miss that never became a failure.

At hour zero of every event, read the log first (see the top of this file). That read is what turns last event's pain into this event's checklist.
