# Outreach Conversion Pipeline

**Project ID:** MST-059  
**Status:** 🔵 in_progress  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Designed around Nick's constraints: follow-up fatigue, pitch aversion, context switching, tracking entropy, and first-message paralysis.
Primary UX in Discord; CC provides Kanban view and one-click actions; CRM stages auto-advance based on activity.

---

## Tasks (14 total)


### ⏳ QUEUED (2)

#### T-999103: Fix 11 failing integration tests (detached HEAD, missing _gh_pr_create, atomic claim, regressions)

- **Priority:** 95
- **Owner:** Fox
- **Category:** content

---

#### T-999100: Fix missing logger parameter in _ensure_pr_created_and_automerge integration tests

PR #337 created but CI tests still failing. Needs investigation.

- **Priority:** 90
- **Owner:** Fox
- **Category:** content
- **Estimated:** 30min
- **Completed:** 2026-02-26

---


### ✅ DONE (12)

#### T-675: Confirm CRM backend + data model (Prospect, Activity, Draft, Resource)

CRM backend data model confirmed + enums locked

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-676: Implement simplified CRM fields + computed metrics (days in stage, days since touch, next action)

Simplified CRM fields + computed metrics implemented

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-677: Build CC Kanban view for outreach pipeline with one-click actions

Implemented /crm/outreach Kanban (columns=stages), prospect cards with computed metrics, and one-click actions (draft/snooze/log sent/mark lost).

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-678: Prospect Queue intake + weekly review UX in Discord

Prospect queue intake improved - Discord formatting + batch commands

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-679: Draft generator v1 (connection requests, first message, follow-ups, resource send, close-loop)

Draft generator v1 complete with CLOSE_LOOP support

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-680: Daily Outreach Nudge cron: pick ONE action + post to Discord with copy-ready draft

Daily outreach nudge created - LinkedIn connect to Erin Piazza

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-681: Discord commands/buttons for logging: sent / snooze / skip / mark lost

Logging updates activity + timestamps + stage + next action.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-682: Activity-driven stage auto-advancement rules

Activity-driven stage advancement to CONVERSATION implemented

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-683: Follow-up scheduler: due detection (5–7d), max follow-ups, stop conditions

Follow-up scheduler implemented with 5-7 day window

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-684: Reply Handling flow: paste inbound → draft consultative reply + next step

Reply handling flow implemented with CRM integration

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-685: White Paper Engine: create resource library + tagging + send snippets

Closed 2026-02-08

- **Priority:** 50
- **Owner:** Nick + Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-686: Weekly analytics report: reply rates, stage conversion, stale pipeline, angle learnings

Weekly analytics report generated

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

