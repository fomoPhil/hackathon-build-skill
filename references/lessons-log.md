# Lessons Log: Amendment Queue

Read this file at hour zero of every hackathon, before anything else. Confirm every known obstacle below is handled in the current event's plan.

Entry format (no prose diaries):
- **Rule diff:** old SKILL.md text -> new text, plus the incident that justifies it. Merge accepted diffs into SKILL.md immediately.
- **Known obstacle:** blocker, workaround, needs-operator-awake yes/no.
- **Observed, no rule yet:** what happened, cost paid in hours.

Near misses count the same as failures.

---

## Known obstacles

| Obstacle | Workaround | Needs operator awake |
|---|---|---|
| Permission classifier blocks unattended public-repo creation/push (Aug 2026, almost cost the submission) | Create and push the repo in hour one (Submission Zero); never leave a push as the last step of an overnight run | Yes, once at hour one |
| Platform API rate limits and throttling (TikTok, Aug 2026: "rate-limit spam" degraded the product) | Probe every data source once in hour one and log rate-limit headers; prefer CSV import / scrape / copy-paste flows; snapshot first real responses and replay with disclosure | No |
| Demo video production eats unbudgeted hours (repo + 3 to 5 min video were the deliverables) | Reserved video block in the backward schedule; placeholder video uploaded at hour one; keep a fallback video from the last green build | Partially (narration) |

## Event: Aug 2026 MadeThis "Self-Improving GTM Agent" (project Encore)

- **Observed, core doctrine:** all three category winners had a complete functioning solution at submission; losers had more polished parts. This is the reason the skill exists.
- **Observed, cost ~6 hours:** 4 AM pivot verdict "engine right, surfaces wrong. No clear user journey, rate-limit spam, felt fake." Real-ish data was flowing, yet the product still read as fake. Completion includes reading as real to a stranger. The pivot was survivable only because the surfaces carried no logic and were cheap to replace.
- **Near miss, cost ~0 hours (luck):** overnight run finished green (403 tests) but the repo push was blocked by a permission classifier; the command waited for a 9:30 AM wake-up. A valid submission existed only because a fallback video happened to be produced. Source of the Submission Zero and Sleep Contract rules.
- **Observed:** "Post now" copy-paste flow beat the throttled TikTok API. Choosing the scrappy path early would have saved the fight with the API entirely.
- **Observed:** banking a tempting adjacent idea (Teardrop growth engine) in writing as "do not build" successfully kept it out of the event.
