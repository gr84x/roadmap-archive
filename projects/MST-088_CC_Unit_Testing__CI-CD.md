# CC Unit Testing & CI/CD

**Project ID:** MST-088  
**Status:** 🟢 active  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/command-center.git

Comprehensive unit testing for Command Center. Enforce test-passing before deployment. Prevent manual deploys — all changes go through CI pipeline.

---

## Tasks (25 total)


### ✅ DONE (25)

#### T-657406: CC Pipeline: Sync max_workers control with pipeline_config table

2026-02-19T14:02:07.674584Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T14:02:07.713584Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-13f4-7580-b9be-1fdafc7d1b38
2026-02-19T14:02:07.732732Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1618-77a1-92f5-df1de9ccd739
2026-02-19T14:02:07.761291Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1501-7182-b207-9bc9189085f6
2026-02-19T14:02:07.783720Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T14:02:07.805772Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f41d-7b13-b9fe-16450f672c5b
2026-02-19T14:02:07.840830Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7630-e808-7142-bfa5-68b3e256a07c
2026-02-19T14:02:07.884766Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7631-dee9-78a2-aba4-548762603de4
2026-02-19T14:02:07.950027Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f518-7f61-8ccc-b8fd80e0dd48
2026-02-19T14:02:07.982637Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25a0-7f20-96bd-a6c27340a8b7
2026-02-19T14:02:08.003170Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f40b-7ee0-91bb-e204a8ca0bfb
2026-02-19T14:02:08.038730Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T14:02:08.074262Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-2695-7f53-b48f-14a242423efd
2026-02-19T14:02:08.100288Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f5d2-7c93-8531-1dd5c8fc08a4
2026-02-19T14:02:08.128132Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3f3-71e3-85c8-25a309506550
2026-02-19T14:02:08.159161Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3c7-75d0-aaab-61a9f1737063
2026-02-19T14:02:08.179529Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ea-8fe5-7203-9bb8-09bfa43a0f06
2026-02-19T14:02:08.210834Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c762f-6ffb-7060-859d-51a9a2e654d9
2026-02-19T14:02:08.233457Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7630-64d1-7381-86ab-789e8e384056
2026-02-19T14:02:08.264750Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ee-ad7c-79f3-8f09-a1e17583a5b3
2026-02-19T14:02:08.286948Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e9-2e77-7033-adb0-9ae9be3a2ad0
2026-02-19T14:02:08.324149Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f686-7962-b71d-0c765223f580
2026-02-19T14:02:08.343030Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T14:02:08.362395Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e6-e136-71e0-b126-4b1611216878
2026-02-19T14:02:08.386861Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-15b4-7172-af1a-b4113d0a6650
2026-02-19T14:02:08.403206Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T14:02:08.434078Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7
2026-02-19T14:02:08.456304Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25f7-7961-bc65-a65827c45078
2026-02-19T14:02:08.479436Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75

- **Priority:** 900
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-19

---

#### T-657405: CC: Replace active_workers reads with tasks table queries

2026-02-19T13:47:11.475815Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T13:47:11.511583Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T13:47:11.529165Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f41d-7b13-b9fe-16450f672c5b
2026-02-19T13:47:11.563801Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f518-7f61-8ccc-b8fd80e0dd48
2026-02-19T13:47:11.598950Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25a0-7f20-96bd-a6c27340a8b7
2026-02-19T13:47:11.631930Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f40b-7ee0-91bb-e204a8ca0bfb
2026-02-19T13:47:11.655739Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T13:47:11.681454Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-2695-7f53-b48f-14a242423efd
2026-02-19T13:47:11.707763Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f5d2-7c93-8531-1dd5c8fc08a4
2026-02-19T13:47:11.720705Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3f3-71e3-85c8-25a309506550
2026-02-19T13:47:11.736920Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7627-92ed-7d40-a043-86a0971b5d4f
2026-02-19T13:47:11.762062Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3c7-75d0-aaab-61a9f1737063
2026-02-19T13:47:11.785782Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ea-8fe5-7203-9bb8-09bfa43a0f06
2026-02-19T13:47:11.810471Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ee-ad7c-79f3-8f09-a1e17583a5b3
2026-02-19T13:47:11.836123Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e9-2e77-7033-adb0-9ae9be3a2ad0
2026-02-19T13:47:11.859102Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f686-7962-b71d-0c765223f580
2026-02-19T13:47:11.883871Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T13:47:11.906450Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e6-e136-71e0-b126-4b1611216878
2026-02-19T13:47:11.929035Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T13:47:11.951403Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7
2026-02-19T13:47:11.974589Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25f7-7961-bc65-a65827c45078
2026-02-19T13:47:11.997265Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7627-93b5-7260-b618-83c905dc07f7
2026-02-19T13:47:12.019320Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f3-5782-7ab0-8008-a6bfccf31d06

- **Priority:** 98
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-657398: Pipeline status API: Actually check if processor is running

Bug: /api/v1/pipeline/status hard-codes "running": True without checking.

Fix in routes/pipeline.py pipeline_status():
1. Check if task-processor.service is active: `systemctl is-active task-processor`
2. Or check for running processor process: `pgrep -f processor.py`
3. Return actual state: running/stopped/masked

Also update Pipeline UI to show red/stopped state when processor is down.

PR #82 - Pipeline status fix

- **Priority:** 92
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 25min
- **Completed:** 2026-02-19

---

#### T-1257: Set up GitHub Actions CI — run tests on every PR

Added .github/workflows/ci.yml for PR testing. Fixed blocking syntax errors in CosMx parser and added missing backfill module so pytest can actually run.

- **Priority:** 90
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min
- **Completed:** 2026-02-11

---

#### T-657384: Rename 'Roadmap Projects' to 'Roadmap Sprints' throughout CC

Update all UI text, component names, and API references. Ensure distinct from 'Content Sprints' (different feature).

PR #77 merged - Renamed to Roadmap Sprints

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-1259: Create CD pipeline — auto-deploy to great-fox on main merge (tests must pass)

CD pipeline added: auto-deploys to great-fox on main merge after CI passes. Needs GitHub secrets: GREAT_FOX_HOST, GREAT_FOX_USER, GREAT_FOX_SSH_KEY

- **Priority:** 85
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 90min
- **Completed:** 2026-02-11

---

#### T-657386: Roadmap: Inline sprint controls in collapsible header

2026-02-19T12:32:00.468417Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T12:32:00.480563Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T12:32:00.505235Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T12:32:00.527229Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75df-1323-7a80-af0e-7b98994a6220
2026-02-19T12:32:00.549699Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75dd-3b00-7bc1-b098-9addcbc23a2f
2026-02-19T12:32:00.572439Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T12:32:00.594717Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T12:32:00.616689Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7
2026-02-19T12:32:00.638762Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e0-7387-7902-bf72-c56c16fc830b

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 45min
- **Completed:** 2026-02-19

---

#### T-657401: CC startup: Validate DB schema matches expected columns

2026-02-19T12:27:59.680391Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T12:27:59.692684Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d7-3cf8-72b2-b898-3093af4dbc55
2026-02-19T12:27:59.715060Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T12:27:59.737150Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75db-d766-72e3-b470-191c6f28f0de
2026-02-19T12:27:59.759159Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T12:27:59.781224Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75dd-3b00-7bc1-b098-9addcbc23a2f
2026-02-19T12:27:59.803387Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T12:27:59.825507Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T12:27:59.847707Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-999048: Add PR merge validation modes: 'pr_created' vs 'pr_merged'

Add two validation modes for task completion:

1. **pr_created** (current default): Task completes when PR is created, merge happens async
2. **pr_merged** (new): Task only completes when PR is merged into default branch

Implementation:
- Add 'merge_mode' column to tasks table (values: 'pr_created', 'pr_merged', default 'pr_created')
- Update error_detection.py validate_completion() to check merge_mode
- If merge_mode='pr_merged' and PR not merged → keep task in 'running' status, poll for merge
- Add polling logic to processor for tasks waiting on merge
- Update task creation to allow setting merge_mode
- Preserve backward compat: existing tasks default to 'pr_created'

Use cases:
- pr_created: Fast iteration, auto-merge handles CI
- pr_merged: Critical changes needing verified merge (e.g., deploy scripts, schema migrations)

Files to modify:
- tools/roadmap/db.py (schema, add column, CLI flag)
- tools/dispatch/error_detection.py (validation logic)
- tools/dispatch/processor.py (polling for merge status)
- tools/dispatch/build_prompt_cli.py (document merge_mode in prompts)

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-25

---

#### T-657390: Roadmap: Sprint status visual indicators

2026-02-19T11:06:34.848737Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T11:06:34.866810Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T11:06:34.893162Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T11:06:34.923806Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7594-8867-7d73-9765-f7fb66876012
2026-02-19T11:06:34.942008Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T11:06:34.967735Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T11:06:34.995695Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 82
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-19

---

#### T-1251: Set up pytest infrastructure — fixtures, conftest, test DB isolation

pytest infrastructure with DB isolation fixtures added, tests passing

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-11

---

#### T-657387: Roadmap: Sprint history timeline in collapsible section

2026-02-19T12:24:27.780374Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T12:24:27.804059Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d7-3cf8-72b2-b898-3093af4dbc55
2026-02-19T12:24:27.826966Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T12:24:27.849140Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d7-3b05-71e1-af72-5c0e94cef3dc
2026-02-19T12:24:27.871630Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T12:24:27.893739Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T12:24:27.915679Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T12:24:27.937933Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7
2026-02-19T12:24:27.959823Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75db-d537-7271-bf1c-52e7d27364ef

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 40min
- **Completed:** 2026-02-19

---

#### T-657397: Pipeline Workers widget: Add spawned-by, condense layout

Worker Pool widget improvements:

1. Add "Spawned by" field (processor vs manual/Fox)
   - Read from worker_session_key: subprocess:XXX = processor, agent:main:subagent:XXX = manual

2. Remove non-functional fields:
   - Runtime (not working)
   - Progress (not working)

3. Condense visual footprint - each worker card is too tall

Target: compact single-line or two-line per worker showing:
- Task ID + name (truncated)
- Status (idle/active)
- Spawned by (processor/manual)

[auto-completed] Found completion.json with status=done

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-999049: Investigate 14 missing completion.json failures (worker crashes)

14 tasks failed with 'missing completion.json' errors on Feb 24 (09:20-09:22 UTC). These are NOT from the hotfix restart (which was at 09:25). This indicates real worker crashes:
- 8 tasks: rc=0 (worker exited successfully but didn't write completion.json - logic bug)
- 6 tasks: rc=1 (worker crashed before writing file)

Need to:
1. Review worker.py completion.json writing logic
2. Check for race conditions or missing error handlers
3. Review transcript logs for these tasks
4. Determine if this is a systematic issue or one-time event

Sample failed tasks: T-657759, T-657755, T-657345, T-999001, T-657757

This is separate from the bulk PR merge issues.

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-25

---

#### T-657389: Task detail: Show status change history

In task detail view, add Activity section showing:
- Status: ready → running (processor) — 5m ago
- Status: running → done (worker) — 2m ago
Pull from task_history table.

PR #76/79 merged - Task status history

- **Priority:** 78
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-1260: Disable manual deploy script — require CI pipeline

Manual deploy scripts now blocked - require CI/CD pipeline. Updated 5 scripts and deployment docs.

- **Priority:** 75
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 30min
- **Completed:** 2026-02-11

---

#### T-999050: Triage 20 remaining task failures (PR workflow + validation)

After bulk PR merge (115 PRs on Feb 24) and hotfix events, 20 task failures remain that need individual triage:

**PR Workflow Failures (11 tasks):**
- Error: 'No commits between main and branch'
- Tasks: T-999046, T-999031, T-999027, T-657500, T-657502, T-657495, T-657543, etc.
- Possible causes:
  a) Work was already merged (false failure)
  b) Worker didn't actually make commits (real failure)
  c) Branch conflicts after bulk merge
- Action: Check each task - if work exists in repo, mark done; otherwise investigate

**Validation Failures (6 tasks):**
- Error: 'Task marked done but no PR/commit found'
- Fast completions (<3 min) with no git activity
- Need to verify: Was work actually done?

**Branch Recovery Failures (3 tasks):**
- Error: 'unable to restore expected feature branch'
- Likely: Branches were deleted/merged during bulk PR merge
- Check if work exists, mark done if so

**Process:**
1. For each task, check if commits exist in target repo
2. If work exists: mark done with explanation
3. If no work found: investigate why worker failed
4. Log patterns for future prevention

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-25

---

#### T-1250: Audit existing CC endpoints — catalog all API routes and pages

Created ENDPOINTS.md catalog with all CC routes. Found route collisions: GET /agents in two routers, GET /credentials has HTML/JSON overlap.

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-11

---

#### T-1252: Write unit tests for auth/credentials module

Credentials module tests added: mask_value, expiry_status, encrypt/decrypt roundtrip, full CRUD flow. 10 passed.

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-1253: Write unit tests for roadmap API (CRUD, RICE, MoSCoW)

Roadmap API tests added: CRUD, RICE, MoSCoW coverage. 6 passed.

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-1254: Write unit tests for CRM module

CRM unit tests added: stage advancement edge cases, seeding edge cases, fixed outdated test. 21 passed.

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-11

---

#### T-1256: Write integration tests for critical user flows

Integration tests added for critical CC user flows: roadmap read, status mapping, tasks list, update status, quick-edit, read-only guard. 5 passed.

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-1255: Write unit tests for content calendar/suggestions

2026-02-18T21:41:26.430416Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T21:41:26.454412Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T21:41:26.479003Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T21:41:26.501579Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T21:41:26.523866Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T21:41:26.546095Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-18

---

#### T-1258: Add test coverage reporting (codecov or similar)

2026-02-19T03:51:50.628319Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T03:51:50.642294Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T03:51:50.664268Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T03:51:50.686043Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T03:51:50.708020Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T03:51:50.729857Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 45min
- **Completed:** 2026-02-19

---

#### T-1261: Add pre-commit hooks for linting + test subset

2026-02-18T21:35:56.176570Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T21:35:56.204728Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T21:35:56.231005Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T21:35:56.257284Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T21:35:56.282854Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T21:35:56.305063Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 40
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 45min
- **Completed:** 2026-02-18

---

