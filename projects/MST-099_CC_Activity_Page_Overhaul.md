# CC Activity Page Overhaul

**Project ID:** MST-099  
**Status:** 🟢 active  
**Category:** engineering  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/command-center.git

Complete redesign of the CC activity page to show task processor status, daemon control, Fox/worker activity, upcoming tasks, and full activity log with proper columns.

---

## Tasks (18 total)


### ✅ DONE (17)

#### T-1502: Update activity logging to capture all required fields

Ensure all activity logging includes: timestamp, event, task ID/name, agent, worker name/label, details. Update all places that write to activity.jsonl.

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 3min
- **Completed:** 2026-02-12

---

#### T-1495: Show task processor gate status with link to daily

GET /api/v1/task-processor/gate endpoint, agents widget status block, shows locked/unlocked with /daily link, 1 test

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-12

---

#### T-1496: Show daemon running/stopped status with start/stop button

Display whether task processor daemon is running. Add button to start/stop the daemon. Requires backend endpoint to control daemon.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 3min
- **Completed:** 2026-02-12

---

#### T-1501: Full activity log with proper columns

Show complete activity list with columns: timestamp, relative time (x min ago), event type, task, agent, worker name, details. Sortable and filterable.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 3min
- **Completed:** 2026-02-12

---

#### T-1498: Show Fox active work and spawned workers

Status report completed. Found worker tracking split between sessions.json (3 stale) and roadmap.db (4 running). Read-only diagnostic.

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1499: Show worker agent and its spawned workers

Enumerated worker agent session, checked for child sessions (none), listed other active worker subagents and cron workers with their tasks

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1500: Show next 5 tasks for task processor with RICE scores

Determined task processor's exact selection order (RICE-like formula with COALESCE defaults), queried next 5 claimable tasks

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1503: Add tests for activity logging completeness

Add tests to ensure all activity log entries have required columns: timestamp, event, task, agent, worker, details. Fail CI if any field is missing.

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1497: Remove activity search, active agents, cron jobs sections

Verified activity search, active agents panel, and cron jobs panel already removed from activity page. No changes needed.

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-12

---

#### T-1504: Event type glossary/definitions

Add hover tooltips or sidebar glossary explaining what each event type means (e.g., task_requeued_dead_session, spawn_complete, etc.). Find convenient place in UI.

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1526: Remove Kanban screen from CC

Nick requested: nix the Kanban CC screen.

## What to Remove

### Backend (main.py)
- Remove route: `@app.get('/kanban')` (lines ~679-682)
- Keep task PATCH endpoint (used elsewhere)

### Frontend
- Delete: `frontend/templates/kanban.html`
- Update `base.html`: remove Kanban nav link (~line 95-97)
- Update `base.html`: remove from breadcrumbs dict (~line 211)
- Update `dashboard.html`: remove Kanban quick link (~line 75)

### Content Pipeline (KEEP - different feature)
The content_pipeline.html has a Kanban VIEW toggle - this is a different feature (content stages board). Keep it unless Nick says otherwise.

## Test
- Verify /kanban returns 404
- Verify nav bar no longer shows Kanban link
- Verify other pages still work
- Verify content pipeline Kanban view still works

## Deploy
Push to gr84x/command-center, deploy will auto-trigger.

- **Priority:** 9
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

#### T-1529: CC Activity: Show running tasks section

Activity page shows Queued but not Running tasks. Add Running section showing task ID, name, model, duration.

- **Priority:** 9
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

#### T-1527: CC: Graceful failure during deploy/reload

When CC backend is restarting during deploy, frontend should handle gracefully.

## Current Behavior
- API calls fail with connection errors
- User sees error messages or broken UI

## Desired Behavior
- Detect backend unavailable (503, connection refused, timeout)
- Show friendly 'Deploying...' or 'Reconnecting...' overlay
- Auto-retry with exponential backoff
- Resume normal operation when backend returns

## Implementation

### Frontend (base.html or separate JS)
1. Wrap fetch calls with error handler
2. On connection error / 503:
   - Show deployment overlay (toast or modal)
   - Start polling /health every 2s
   - Hide overlay when healthy
3. Queue failed requests, replay on reconnect (optional)

### Backend
- Ensure /health returns quickly even during startup
- Consider /health/ready vs /health/live distinction

### Deploy Script
- Optional: touch a .deploying file that /health can check

## Test
- Kill backend, verify overlay appears
- Restart backend, verify auto-reconnect
- Verify no data loss for in-flight requests

- **Priority:** 8
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

#### T-1530: Activity: Don't log successful heartbeats

Only log heartbeats with alerts. Skip status=ok entries to reduce noise.

- **Priority:** 8
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

#### T-1528: Gateway: Graceful client handling during restart

2026-02-19T03:15:48.674931Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T03:15:48.700378Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T03:15:48.715061Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T03:15:48.737467Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T03:15:48.759696Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T03:15:48.782092Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 7
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-1532: Daily Summary: Include tarot card image in overview

Add the tarot card image to the daily summary overview section.

## Current
- Daily summary has a tarot reading section with text interpretation
- No visual of the actual card

## Desired
- Show the tarot card image in the overview
- Image should be generated or fetched based on the card drawn

## Implementation
- Check how tarot cards are currently generated/selected
- Either generate card image or use existing tarot deck assets
- Include in summary output

- **Priority:** 7
- **Owner:** Fox
- **Category:** content
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

#### T-1531: CC Activity: Last checked ticks every second

Client-side timer should update 'Xs ago' display every second, independent of data fetches.

- **Priority:** 6
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

