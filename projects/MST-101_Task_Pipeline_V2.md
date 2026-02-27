# Task Pipeline V2

**Project ID:** MST-101  
**Status:** 🟢 active  
**Category:** infrastructure  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/fox-tools.git

Standalone Python workers with direct LLM API calls - eliminates gateway contention

---

## Tasks (35 total)


### ✅ DONE (35)

#### T-657326: Infra: Setup techdebt + oncall subdomains on gr84x.com

2026-02-18T16:31:39.475705Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T16:31:39.500264Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T16:31:39.529244Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T16:31:39.551171Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 100
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 20min
- **Completed:** 2026-02-18

---

#### T-657372: Fix: Infrastructure tasks should not require repo_url

2026-02-19T02:26:46.202883Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T02:26:46.225639Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T02:26:46.247583Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T02:26:46.269843Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T02:26:46.292335Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T02:26:46.314307Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-19

---

#### T-657393: Fix: Replace #dev-alerts with channel ID 1473229013224001556

PR #34: Replaced #dev-alerts with channel ID 1473229013224001556

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-19

---

#### T-657395: Bug: db.py complete --session-key silently fails to update task

Problem: `db.py complete --session-key <KEY> --status done` returns no error but task remains in running state.

Symptoms:
- Task status stays "running"
- spawn_state stays "session_started"
- worker_session_key not cleared
- completed_at not set

Likely causes:
1. Session key lookup query not matching (string format issue?)
2. Transaction not committing
3. Query returning no rows but not raising error

Fix:
1. Add debug logging to complete command
2. Ensure query matches session_key correctly
3. Raise error if no task found for session key
4. Add test coverage for complete --session-key path

PR #36: Added rowcount verification + debug logging + test suite

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-657392: Processor: Fail-out after repeated non-transient errors

PR pending: error_classifier.py + consecutive error tracking + Discord fail-out notifications

- **Priority:** 92
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-657403: Pipeline/Processor: Exclude iceboxed projects from claimable queue

2026-02-19T13:47:11.197467Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T13:47:11.213311Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T13:47:11.242709Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f41d-7b13-b9fe-16450f672c5b
2026-02-19T13:47:11.276827Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f518-7f61-8ccc-b8fd80e0dd48
2026-02-19T13:47:11.305784Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25a0-7f20-96bd-a6c27340a8b7
2026-02-19T13:47:11.329754Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f40b-7ee0-91bb-e204a8ca0bfb
2026-02-19T13:47:11.360871Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T13:47:11.385307Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-2695-7f53-b48f-14a242423efd
2026-02-19T13:47:11.410697Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f5d2-7c93-8531-1dd5c8fc08a4
2026-02-19T13:47:11.423846Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3f3-71e3-85c8-25a309506550
2026-02-19T13:47:11.449878Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7627-92ed-7d40-a043-86a0971b5d4f
2026-02-19T13:47:11.462729Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3c7-75d0-aaab-61a9f1737063
2026-02-19T13:47:11.488165Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ea-8fe5-7203-9bb8-09bfa43a0f06
2026-02-19T13:47:11.517404Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ee-ad7c-79f3-8f09-a1e17583a5b3
2026-02-19T13:47:11.536847Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e9-2e77-7033-adb0-9ae9be3a2ad0
2026-02-19T13:47:11.550016Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f686-7962-b71d-0c765223f580
2026-02-19T13:47:11.581097Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T13:47:11.614692Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e6-e136-71e0-b126-4b1611216878
2026-02-19T13:47:11.639411Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T13:47:11.663121Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7
2026-02-19T13:47:11.687074Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25f7-7961-bc65-a65827c45078
2026-02-19T13:47:11.710057Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f3-5782-7ab0-8008-a6bfccf31d06

- **Priority:** 92
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 25min
- **Completed:** 2026-02-19

---

#### T-657399: Alert when task processor goes down

2026-02-19T12:19:26.101744Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T12:19:26.125454Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T12:19:26.149940Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d7-3b21-7720-93e7-7d4cbad061a2
2026-02-19T12:19:26.173193Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d4-9d96-7461-bb9a-9ddd44357aae
2026-02-19T12:19:26.195424Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d7-3b05-71e1-af72-5c0e94cef3dc
2026-02-19T12:19:26.217927Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d4-9e35-7200-8847-977a9371f682
2026-02-19T12:19:26.240488Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T12:19:26.263052Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d7-3c0c-7f20-a400-3fb57805cc1b
2026-02-19T12:19:26.285228Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T12:19:26.307419Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T12:19:26.330056Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7
2026-02-19T12:19:26.352433Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d4-9e01-7461-ab27-037c37fef60a
2026-02-19T12:19:26.374799Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d4-9cf5-7172-a5c9-c03d6ff68803

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-657402: db.py: Enforce valid owner values (Fox or Nick only)

2026-02-19T12:29:29.893355Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T12:29:29.917698Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T12:29:29.941321Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75db-d766-72e3-b470-191c6f28f0de
2026-02-19T12:29:29.963577Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T12:29:29.985944Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75df-1323-7a80-af0e-7b98994a6220
2026-02-19T12:29:30.007885Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75dd-3b00-7bc1-b098-9addcbc23a2f
2026-02-19T12:29:30.030262Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T12:29:30.052455Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T12:29:30.064685Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-19

---

#### T-657404: db.py: Enforce valid project status values

2026-02-19T13:47:10.992820Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T13:47:11.004897Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T13:47:11.034296Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f41d-7b13-b9fe-16450f672c5b
2026-02-19T13:47:11.071753Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f518-7f61-8ccc-b8fd80e0dd48
2026-02-19T13:47:11.091240Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25a0-7f20-96bd-a6c27340a8b7
2026-02-19T13:47:11.124703Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f40b-7ee0-91bb-e204a8ca0bfb
2026-02-19T13:47:11.157901Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T13:47:11.184566Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-2695-7f53-b48f-14a242423efd
2026-02-19T13:47:11.202224Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f5d2-7c93-8531-1dd5c8fc08a4
2026-02-19T13:47:11.227033Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3f3-71e3-85c8-25a309506550
2026-02-19T13:47:11.242063Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3c7-75d0-aaab-61a9f1737063
2026-02-19T13:47:11.279720Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ea-8fe5-7203-9bb8-09bfa43a0f06
2026-02-19T13:47:11.310141Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ee-ad7c-79f3-8f09-a1e17583a5b3
2026-02-19T13:47:11.323888Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e9-2e77-7033-adb0-9ae9be3a2ad0
2026-02-19T13:47:11.350349Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f686-7962-b71d-0c765223f580
2026-02-19T13:47:11.377446Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T13:47:11.405740Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e6-e136-71e0-b126-4b1611216878
2026-02-19T13:47:11.420167Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T13:47:11.449707Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7
2026-02-19T13:47:11.480550Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25f7-7961-bc65-a65827c45078
2026-02-19T13:47:11.496123Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f3-5782-7ab0-8008-a6bfccf31d06

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-19

---

#### T-657385: Add sprint_history table for tracking property changes

PR #33: sprint_history table + project update/history commands

- **Priority:** 88
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 25min
- **Completed:** 2026-02-19

---

#### T-657400: Processor: Reconcile orphaned completions on startup

2026-02-19T12:25:58.811854Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T12:25:58.834003Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75d7-3cf8-72b2-b898-3093af4dbc55
2026-02-19T12:25:58.856732Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T12:25:58.878751Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75db-d766-72e3-b470-191c6f28f0de
2026-02-19T12:25:58.900775Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T12:25:58.923098Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T12:25:58.945415Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T12:25:58.967712Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7
2026-02-19T12:25:58.989898Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75db-d537-7271-bf1c-52e7d27364ef

- **Priority:** 88
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-657391: db.py: Frozen sprint guards for task operations

In task add/update, check parent project status. If icebox/archived:
- Reject with error: 'Cannot modify tasks in frozen sprint PRJ-XXX (status: icebox)'
- Allow with --force flag
Same for project status changes.

- **Priority:** 87
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 25min
- **Completed:** 2026-02-19

---

#### T-657388: Add task_history tracking for status changes

Task history tracking: log_status_change() added to all status transition points

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-19

---

#### T-657360: Remove active_workers table and consolidate worker tracking to tasks table

2026-02-19T02:30:16.656311Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T02:30:16.682212Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T02:30:16.706644Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T02:30:16.729097Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T02:30:16.751178Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T02:30:16.773220Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-999001: Test GPT-5.3-Codex-Spark

False failure resolved by resolve-T-999001 worker. Test file /tmp/gpt53-test.txt exists with correct content: 'GPT-5.3-Codex-Spark working!'. Work completed Feb 24, completion tracking issue caused false failure. GPT-5.3-Codex-Spark verified working.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 5min
- **Completed:** 2026-02-24

---

#### T-1540: CC Integration: worker status API, activity page updates

2026-02-18T13:26:38.362466Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T13:26:38.375510Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 3
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-18

---

#### T-1541: Pipeline V2 Polish: error handling, retries, logging, documentation

2026-02-18T11:17:16.373004Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T11:17:16.388688Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 3
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-18

---

#### T-1534: Role-Specific Tools: github, web_search, web_fetch, browser

Extend tools/dispatch/tools/ with role-specific tools. github_tool.py (gh CLI wrapper), web_tools.py (Brave Search API, URL fetch with readability), browser_tool.py (Playwright wrapper). Each tool follows the same interface as core tools.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-13

---

#### T-1536: Worker Prompt Builder: workflow injection, role preambles, context

Create tools/dispatch/prompt_builder.py. Load workflow from knowledge/engineering/*.md, inject role preamble, add task context, format allowed skills. Ensure prompt structure matches what LLM expects for tool use.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-13

---

#### T-1537: Secrets Workflow: request protocol, role allowlist, audit logging

Create tools/dispatch/secrets.py. Secret request function with role-based allowlist check. Log all access attempts to secret_access_log table. GPG decryption integration for secrets/*.gpg files. ROLE_ALLOWED_SECRETS mapping.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-13

---

#### T-1539: DB Schema Updates: active_workers table, secret_access_log table

Add SQLite migrations for new tables. active_workers: id, task_id, pid, started_at, workspace_path, model, last_heartbeat_at. secret_access_log: id, task_id, worker_pid, secret_name, reason, status, timestamps. Update db.py CLI if needed.

[auto-block] missing repo_url

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 45min
- **Completed:** 2026-02-19

---

#### T-1546: Improve network traffic alerts: context and noise reduction

2026-02-18T10:40:28.688955Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T10:40:28.710983Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7056-2937-74a1-bed2-0e9e82b95627
2026-02-18T10:40:28.733634Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7054-dbe4-7e01-ad64-16814be7bda6
2026-02-18T10:40:28.755561Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7052-c898-7d71-b37f-75a76c31c1ae

- **Priority:** 2
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 45min
- **Completed:** 2026-02-18

---

#### T-1562: PR: Smarter exec error classification (stderr-aware)

2026-02-18T11:57:16.866016Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T11:57:16.887746Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1598: Add automatic cleanup of /tmp/worker-* after task completion

2026-02-18T19:06:23.245804Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T19:06:23.268962Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T19:06:23.291764Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T19:06:23.313974Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 2
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 20min
- **Completed:** 2026-02-18

---

#### T-1535: Worker Process: entry point, task loading, conversation loop

Create tools/dispatch/worker.py. CLI entry point receiving task file path + model. Load task context, setup workspace (clone repo), initialize LLM client, run conversation loop with tool execution, write completion.json on finish. Exit codes: 0=success, 1=failure, 2=retry.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-13

---

#### T-1538: Processor Refactor: subprocess spawning, worker tracking, completion detection

Refactor tools/dispatch/processor.py (new file, separate from task_processor.py). Spawn workers as subprocess (not cron jobs). Track PIDs, monitor completion files + exit codes. Overtime notification via Discord/activity log.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-13

---

#### T-1542: Enable auto-merge on fox-workspace and command-center repos

Configure GitHub repos for automatic PR merging:

1. fox-workspace (gr84x/fox-workspace)
2. command-center (gr84x/command-center)

For each repo:
- Enable 'Allow auto-merge' in repo settings
- Set up branch protection on master/main requiring CI to pass
- Ensure squash merge is the default
- Test with a dummy PR if needed

Workers already use 'gh pr merge --auto --squash --delete-branch' in SWE workflow.

- **Priority:** 1
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 15min
- **Completed:** 2026-02-13

---

#### T-1543: Enable auto-merge + branch auto-delete on all gr84x repos

For ALL existing gr84x repos:
1. Enable auto-merge (gh repo edit --enable-auto-merge)
2. Enable branch auto-delete after merge (gh repo edit --delete-branch-on-merge)
3. Set up basic branch protection if missing

Then update SWE-WORKFLOW.md and SYSADMIN guidance to include this for new repos.

- **Priority:** 1
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 20min
- **Completed:** 2026-02-13

---

#### T-1544: Fix fox-workspace CI: projects/ import errors

CI failing because tests import from projects.* but projects/ isn't a Python package.

Errors:
- ModuleNotFoundError: No module named 'projects.cinder_games'
- ModuleNotFoundError: No module named 'projects.ai_gaming_platform'
- ModuleNotFoundError: No module named 'projects.content_machine'

Options:
1. Add __init__.py files to make projects/ a package
2. Add projects/ to PYTHONPATH in CI
3. Skip these tests if projects are optional/external

Fix in .github/workflows/ci.yml or pytest.ini

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

#### T-1545: Secure all droplets: Tailscale-only SSH

2026-02-18T11:01:16.581867Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T11:01:16.608093Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T11:01:16.632787Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7063-a9bb-7f80-87e8-f43e8d428ea8

- **Priority:** 1
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min
- **Completed:** 2026-02-18

---

#### T-1547: Gateway file change ledger - intercept Write/Edit

2026-02-18T11:39:48.134989Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T11:39:48.149050Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-18

---

#### T-657394: Silence test notifications + show tokens on manual completions

Silenced test notifications, added tokens field to activity log

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-19

---

#### T-997: LLM Client: Unified interface for Anthropic/OpenAI/Google/Ollama

Create tools/dispatch/llm_client.py with unified interface. Handle tool call format conversion, streaming (optional), retry logic. Support: anthropic/claude-*, openai/gpt-*, google/gemini-*, ollama/*. Include unit tests.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-13

---

#### T-998: Core Tools: file_read, file_write, file_edit, exec, git

Create tools/dispatch/tools/ with core tool implementations. file_tools.py (read/write/edit with atomic writes), exec_tools.py (subprocess with timeout, PTY support), git_tools.py (clone, commit, push). Return structured responses.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-13

---

#### T-999: Tool Execution Framework: timeout, error handling, result formatting

Create tools/dispatch/tool_executor.py. Handle tool calls from LLM response, execute appropriate tool, format results. Support timeout per tool, structured error responses, sandboxing considerations.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-13

---

