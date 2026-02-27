# CC Header Task Processor Indicator

**Project ID:** MST-097  
**Status:** 🟢 active  
**Category:** engineering  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/command-center.git

Add visible red/green light indicator to CC header showing task processor lock status. Link to daily summary. Remove settings and search icons.

---

## Tasks (7 total)


### ✅ DONE (4)

#### T-1493: Completing daily wizard unlocks morning gate

Red/green light in CC header shows task processor status. If gated (red) → clicking takes to /daily. If running (green) → clicking takes to /activity. Links to daily summary when locked, activity page when unlocked.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1587: Bug: Task pipeline not respecting morning gate

2026-02-19T01:56:39.746019Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T01:56:39.759129Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T01:56:39.781789Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T01:56:39.803610Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T01:56:39.827837Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T01:56:39.851789Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-19

---

#### T-1494: Header indicator links: gated→daily, running→activity

Clickable red/green dot in CC header, gated→/daily, unlocked→/activity, polls gate status endpoint, 2 tests

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-12

---

#### T-1549: CC Markdown Editor — unified screen for MEMORY.md, HEARTBEAT.md, workspace files

Implemented unified Workspace Files editor with Monaco + live preview

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 3min
- **Completed:** 2026-02-18

---

