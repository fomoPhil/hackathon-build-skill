# hackathon-build

**A Claude Code skill that optimizes a hackathon build for exactly one thing: a complete, functioning solution at the moment of submission.**

Not the cleverest architecture. Not the prettiest UI. A whole thing that works, end to end, when the clock hits zero.

---

## The problem

At a 2026 hackathon, every category winner had the same trait: **a complete functioning prototype at submission time.** Several losing teams had objectively better pieces: a smarter engine, a more polished interface, a more ambitious idea. It did not matter. Judges score the whole loop, and a broken loop scores like nothing.

![Judges score the whole loop, not the best part](docs/why-winners-win.svg)

Two forces push every team toward the losing column:

1. **Polish is seductive.** At hour 14 it always feels smarter to make the best part better than to close the gap between parts. That instinct builds beautiful fragments.
2. **The last mile is a minefield nobody walks until the end.** Repo permissions, video hosting rules, form fields, judge access, API rate limits. Teams discover these at hour 23, when a 30-second fix has become a submission-killing crisis. This nearly happened to us: an overnight agent run finished green, and the one blocked step was the repo push, discovered while the operator was asleep.

AI-agent building makes both forces worse, not better. Agents will happily polish a fragment for hours, and an unattended overnight run cannot ask a human to click "allow."

## How the skill solves it

The skill installs one ruling question, asked at every decision and every checkpoint:

> **"Is the full loop working end-to-end right now?"**

Every mechanism exists to keep the answer "yes" from the earliest possible hour until the deadline:

![How the skill protects completion](docs/how-it-works.svg)

| Mechanism | What it does | Why it wins |
|---|---|---|
| **The demo script is the spec** | Hour one produces the literal demo script: numbered beats, spoken lines, working functionality by beat one. **Not in a beat = not built.** | "Complete" becomes concrete, and scope cuts become mechanical instead of 4 AM judgment calls. |
| **Submission Zero** | Hour one executes the whole submission pipeline for real: repo pushed, placeholder video uploaded, form filled, judge access granted, every data source probed once. | Every blocker fires while you are awake and costs seconds. From hour one, a valid (ugly) submission always exists. Zero-score failure becomes structurally impossible. |
| **The Sleep Contract** | Every action is classified agent-executable, permission-gated, or human-only. No gated action may ever be the last step of an unattended run. | The failure mode of agent-built projects is a permission prompt at 4 AM with nobody awake to answer it. This deletes that failure mode. |
| **The backward clock** | The schedule is computed backward from the deadline with reserved blocks for video, submission, and sleep. The freeze is a fixed turnaround time. Risky bets get pre-committed IF/THEN diverts written in hour one. | Deliverables stop competing with code for the same hours, and the hardest calls get made while judgment is fresh. |
| **Legal workarounds, one bright line** | Mini-tools, scrapes, CSV imports, and copy-paste flows are all legal. The only crime is presenting something as live when it is not. Test: "Would I say this out loud to a judge?" | Scrappy-but-real beats elegant-but-incomplete, and disclosure keeps the scrappy path honest. Judges reward honesty; they punish silent fakes. |
| **The lessons log is an amendment queue** | After every event, lessons are filed as rule changes to the skill itself, with near misses logged as heavily as failures. Hour zero of the next event starts by reading the known-obstacle list. | The skill gets measurably sharper every hackathon instead of accumulating a diary nobody reads. |

## Install

```bash
git clone https://github.com/fomoPhil/hackathon-build-skill.git ~/.claude/skills/hackathon-build
```

That is the whole install. In Claude Code, the skill triggers automatically when a session mentions a hackathon, bounty, game jam, 24-hour build, or judged submission deadline. You can also invoke it directly with `/hackathon-build`.

## What is inside

```
hackathon-build/
├── SKILL.md                    The doctrine: five sections, one ruling question
└── references/
    └── lessons-log.md          Known obstacles + amendment queue, read at hour zero
```

It is deliberately a doctrine document, not an automation harness. A solo builder needs rules that survive any machine, any session, and any half-asleep hour. The agent executes the mechanics (the shakedown, the schedule, the script); the skill makes sure it never forgets to.

## Origin

Written after the August 2026 MadeThis hackathon, where the winning pattern above was observed directly and the Sleep Contract was learned the hard way. The lessons log ships pre-seeded with that event's obstacles so the first user never rediscovers them.

## License

MIT. Use it, fork it, take it to your next hackathon.
