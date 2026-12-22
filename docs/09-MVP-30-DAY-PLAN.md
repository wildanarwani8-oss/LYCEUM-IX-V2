# 09 — MVP 30-Day Plan

> Thirty days is the maximum envelope. The plan is outcome-driven and should compress whenever dependencies allow.

## 1. MVP outcome

A first integrated LYCEUM prototype that demonstrates the ecosystem's core value and can be used to create and review a short learning/content asset. The first revenue path is Kelas Santai Pak Guru Aidan inside Studio, connected to the broader Learning experience.

## 2. Suggested phases

| Window | Focus | Demonstrable outcome |
|---|---|---|
| Days 1–3 | Baseline and scope lock | Confirm current repo/runtime, select first user journey, acceptance criteria |
| Days 4–7 | Usable app shell | Navigate Home, Learning, Faber Ludens, Studio; clear preview states |
| Days 8–12 | Content workflow | Brief → research/outline → script → human review |
| Days 13–17 | Audio and subtitles | Produce/review audio and caption assets using a verified runtime |
| Days 18–22 | Composer and export | Compose scenes, verify actual output path and playback |
| Days 23–26 | Persistence and resilience | Save project, recover drafts, handle offline/failure safely |
| Days 27–30 | Pilot and revenue readiness | User test, polish, package a small pilot offer, measure completion |

This is a planning proposal, not a claim that any phase has started or is complete.

## 3. Critical path

1. Confirm target repository and current branch.
2. Verify existing app shell and media tooling from source/runtime.
3. Pick one narrow end-to-end workflow.
4. Resolve media export proof early; it is a key uncertainty.
5. Keep authentication optional for the first local/guest prototype only if data safety permits; never fake an authenticated identity.
6. Define how the first pilot is delivered and what value is charged for, if any.

## 4. MVP exclusions

- Full multi-tenant institution administration.
- Full autonomous agent execution.
- Production payments/subscriptions before legal, security, and provider review.
- Guaranteed offline generation on low-spec devices before benchmarking.
- Multi-platform parity beyond the first validated journey.

## 5. Daily checkpoint format

Each checkpoint should state:
- Goal and tangible output.
- Evidence and status label.
- Files/components affected.
- Blockers and decision needed.
- Next action and concise recommendation.
- Explicitly state whether any write, install, commit, push, merge, deployment, or production action occurred.

## 6. MVP exit criteria

- One complete user journey works from start to finish.
- User can save/reopen the project without silent data loss.
- Media output is real and playback-verified, or export blocker is documented with a working alternative.
- Main UI is usable on Android-sized screens.
- Failures are visible and recoverable.
- Pilot user can understand and use the workflow with minimal guidance.
