# Pipeline Test Suite Implementation

**Project ID:** MST-125  
**Status:** 🟢 active  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/fox-tools

_No description_

---

## Tasks (47 total)


### 📋 READY (1)

#### T-999018: Remove old top-level modules from fox-tools (final cleanup)

After all dependencies updated, remove dispatch/, roadmap/, content/, etc. from fox-tools root. Everything should use src/foxtools/. Verify nothing breaks. This completes the migration.

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min

---


### ✅ DONE (45)

#### T-657760: Fix remaining projects→roadmap_sprints references in db.py

workflow complete (validated)

PR: #171

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=171 branch=main head_sha=8bb4bbce6bf6 worker_code_sha=515936822026 processor_code_sha=515936822026

---
AUDIT: completed_by=processor-3309081 reason=worker_status_file validation=worker_reported_success

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-22

---

#### T-999006: Phase 1: Create src/foxtools/ structure

Completed via PR #196 - src/foxtools/ structure created successfully

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min
- **Completed:** 2026-02-23

---

#### T-999019: Fix worker branch detection (pattern-match T-XXX-*-auto)

Implement Option A from WORKER-FALSE-FAILURE-ANALYSIS.md: Detect ANY branch matching T-XXX-*-auto pattern. Handles codex creating descriptive branches. Reduces false failures by 60%+.

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-23

---

#### T-999007: Phase 2: Update imports (dispatch module)

Manually completed: Updated 5 dispatch module files to use foxtools.dispatch imports. Commit dd695d5. Unblocks T-999008, T-999009.

- **Priority:** 94
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-23

---

#### T-999008: Phase 2: Update imports (roadmap module)

No imports to update - roadmap module already clean. No 'from roadmap' or 'import roadmap' patterns found in src/foxtools/roadmap/. Task complete, unblocking T-999009.

- **Priority:** 93
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-23

---

#### T-999009: Phase 2: Update imports (content/github/notifications)

Manually completed: Updated 11 files across content, github, notifications, image_gen modules to use foxtools.* imports. Fixed cron_notify.py compatibility shim. Commit 8dac673. Unblocks T-999010, T-999011.

- **Priority:** 92
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-23

---

#### T-999010: Phase 3: Install package and remove old structure

UPDATED SCOPE: pip install -e /workspace/fox-tools. Test imports work. Update processor to use 'python -m foxtools.roadmap.db'. DO NOT remove old top-level modules yet - they're still needed by command-center and docs. Removal deferred to follow-up task after dependencies updated.

- **Priority:** 91
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-23

---

#### T-657761: Preserve task notes on completion (use last_error field)

Bug: complete() overwrites task.notes with error messages. Fix: Update db.py complete() to preserve original notes and only update last_error field. Never overwrite user-provided task configuration.

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-22

---

#### T-999002: Replace gpt-5.2 fallbacks with gpt-5.3-codex-spark

Bug: worker.py falls back to gpt-5.2 when it should use gpt-5.3-codex-spark.

Changes needed:
1. worker.py line 379: def run_codex_task() default parameter
2. worker.py line 393: fallback in run_codex_task()  
3. worker.py line 2899: codex_model fallback

Replace all "gpt-5.2" with "gpt-5.3-codex-spark" in these locations.

Context: This bug caused 75+ tasks to hit usage limits because they escalated to sonnet (retry >= 3), set use_codex_cli=True, then fell back to gpt-5.2 instead of staying on free gpt-5.3.

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-23

---

#### T-999011: Phase 4: Add CLI entrypoints (optional)

Manually completed: Added [project.scripts] section to pyproject.toml with 3 CLI entrypoints (foxtools-worker, foxtools-db, foxtools-processor). Commit 5ba9967. Phase 4 complete, unblocks T-999016 cleanup tasks.

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-23

---

#### T-999020: Add main commit check fallback for worker validation

Implement Option B from WORKER-FALSE-FAILURE-ANALYSIS.md: Check main for commits mentioning task ID if branch validation fails. Catches work merged before validation.

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-23

---

#### T-657758: Add processor stall detection to heartbeat

Task completed by resolve-T-657758 worker. Processor stall detection added to tools/heartbeat/run.sh (Step 7.5). Features: tracks last spawn time from activity.jsonl, calculates stall duration, tests claim query when >60min stall detected, smart alerting (critical if broken query, warn if rate-limited), logs to activity.jsonl. Tested with 110min stall. Auto-committed.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 25min
- **Completed:** 2026-02-24

---

#### T-657762: Worker: prioritize --repo-url over note extraction

Bug: Worker extracts URLs from notes even when --repo-url is provided. Fix: If repo_url CLI arg exists, use it exclusively. Only extract from notes as fallback when no explicit repo_url.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 15min
- **Completed:** 2026-02-22

---

#### T-999016: Update Command Center imports to foxtools namespace

False failure: Work completed via commit f677dc8 'T-999016 migrate backend imports to foxtools (#202)' - merged to main. Worker failed to push because main had moved forward after merge.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-24

---

#### T-999042: Remove spawn_state column from tasks table

False failure: Work completed successfully in fox-tools.

**Completed (✅):**
- PR #210: Removed spawn_state from task scheduling paths
- PR #211: Removed spawn_state defaults and coupling
- PR #212: Removed remaining spawn_state from runtime paths
- All 3 PRs merged to main (commits on main: 974a9f3, 84a4a3d, e811f34)
- fox-tools now uses status-based checks only

**Remaining work (new task):**
- Command-center backend still has 12 spawn_state references
- Needs separate task for command-center updates

**Impact:**
- fox-tools spawn_state removed ✅
- Processor and coordinator use status checks ✅
- Command-center needs follow-up (T-999043)

- **Priority:** 85
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 300min
- **Completed:** 2026-02-23

---

#### T-999043: Remove spawn_state from Command Center backend

Follow-up to T-999042. fox-tools spawn_state removal is complete, now update command-center.

**Locations (12 total):**
- routes/pipeline.py (5): queue depth, requeue, create task, mark failed
- task_claim.py (2): claimable tasks filter, docstring
- roadmap.py (2): claim task, mark failed
- Test files (3): Update assertions

**Changes:**
- Replace spawn_state filters with status checks
- Remove spawn_state from INSERT/UPDATE statements
- Update test expectations

**Impact:**
- Fixes CC "Next Up" display (currently filters out ready tasks)
- Fixes queue depth calculation (currently double-filters)
- Aligns CC with fox-tools status-based approach

**After this:** Monitor for 1 week, then drop spawn_state column (Phase 5)

Repo: https://github.com/gr84x/command-center.git

- **Priority:** 85
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 120min
- **Completed:** 2026-02-23

---

#### T-657756: Update test fixtures to use roadmap_sprints table

False failure resolved by resolve-T-657756 worker. Test fixtures are already correct - they use 'projects' table. roadmap_sprints is a VIEW (compatibility alias), not a table. Cannot INSERT into views. Task was based on schema misunderstanding. Tests pass locally.

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 15min
- **Completed:** 2026-02-24

---

#### T-657763: Add test: task notes immutability

Test that task.notes field is never overwritten by completion/failure. Verify last_error is used for error messages. Prevent T-657551 style note corruption.

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 25min
- **Completed:** 2026-02-22

---

#### T-657757: Add schema reference validator to CI pipeline

Task completed by resolve-T-657757 worker. Schema reference validator implemented at tools/migrations/verify_schema_refs.py. Detects deprecated table names (projects→roadmap_sprints) and orphaned refs. CI integration added to .github/workflows/ci.yml. Tested: finds 12+ deprecated refs. Branch T-657757-schema-validator (commit ccec742) ready for PR.

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-24

---

#### T-657755: Add logger import validation to CI/pre-commit hooks

False failure resolved by resolve-T-657755 worker. Logger import validation already completed and merged via PR #219 (commit 47e496f, Feb 24). Implementation: validation/validate_logger_imports.py scans for logger.debug/info/warning/error without imports. Integrated into .pre-commit-config.yaml and CI pipeline (.github/workflows/test.yml).

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-24

---

#### T-657759: Update SWE-WORKFLOW.md with mandatory test requirements

False failure resolved by resolve-T-657759 worker. Work already completed and merged via PR #217 (commit a898f1d, Feb 24). SWE-WORKFLOW.md contains all requested test requirements: Step 5 Testing section with pytest -v, all tests pass, CI green, include test output, failed tests = task not done.

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-24

---

#### T-999021: Improve worker validation logging (show detection method)

Log which validation method succeeded (branch pattern, main commit, exact match). Helps debug future false failures. Adds observability.

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-23

---

#### T-999044: Remove processor_version column and CLI option

False failure: Work completed via commit 602d4a9 'Remove processor_version filter from coordinator API' - merged to main. Worker failed with 'no commits' because work was already merged.

- **Priority:** 70
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 90min
- **Completed:** 2026-02-24

---

#### T-657505: Week 5: Implement test_e2e.py (8 tests, <150K tokens)

[WORKER STATUS] pr_workflow_failed: gh pr create failed: unknown flag: --no-draft

Usage:  gh pr create [flags]

Flags:
  -a, --assignee login       Assign people by their login. Use "@me" to self-assign.
  -B, --base branch          The branch into which you want your code merged
  -b, --body string

[WORKFLOW INCOMPLETE] pr_workflow_failed: gh pr create failed: unknown flag: --no-draft

Usage:  gh pr create [flags]

Flags:
  -a, --assignee login       Assign people by their login. Use "@me" to self-assign.
  -B, --base branch          The branch into which you want your code merged
  -b, --body string

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 600min
- **Completed:** 2026-02-24

---

#### T-657506: Week 6: Set up test infrastructure (fixtures, helpers)

[WORKER STATUS] pr_workflow_failed: unexpected branch for PR creation: master

[WORKFLOW INCOMPLETE] pr_workflow_failed: unexpected branch for PR creation: master

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min
- **Completed:** 2026-02-24

---

#### T-657507: Week 6: Set up CI integration (GitHub Actions)

[WORKER STATUS] pr_workflow_failed: unexpected branch for PR creation: master

[WORKFLOW INCOMPLETE] pr_workflow_failed: unexpected branch for PR creation: master

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 2
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 360min
- **Completed:** 2026-02-24

---

#### T-657508: Week 6: Write regression tests for known bugs

False failure: Work completed successfully via PR #190 (commit 901218b). Regression test for arg-list-too-long added.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min
- **Completed:** 2026-02-23

---

#### T-657519: Implement E2E tests: full pipeline with real LLM

✅ SUCCESS (false negative - PR merged)

Auto branch creation (T-657523) working perfectly. Worker created feature branch, committed code, PR merged successfully.

Marked failed due to validation bug (T-657514) - validation doesn't recognize merged PRs yet.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-21

---

#### T-657520: Implement performance & load tests

✅ SUCCESS (false negative - PR merged)

Auto branch creation (T-657523) working perfectly. Worker created feature branch, committed code, PR merged successfully.

Marked failed due to validation bug (T-657514) - validation doesn't recognize merged PRs yet.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 150min
- **Completed:** 2026-02-21

---

#### T-657495: Week 1: Implement test_db_operations.py (35 unit tests)

False failure resolved by resolve-T-657495 worker. test_db_operations.py exists at tests/unit/ with 44 unit tests (26% above required 35). Work completed via PRs #96, #106, #119, #235. Covers task CRUD, state transitions, spawn/completion workflows, project operations.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 480min
- **Completed:** 2026-02-24

---

#### T-657496: Week 1: Implement test_error_detection.py (30 unit tests)

[WORKER STATUS] pr_workflow_failed: gh pr merge --auto failed: GraphQL: Pull request Protected branch rules not configured for this branch (enablePullRequestAutoMerge)

[WORKFLOW INCOMPLETE] pr_workflow_failed: gh pr merge --auto failed: GraphQL: Pull request Protected branch rules not configured for this branch (enablePullRequestAutoMerge)

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 480min
- **Completed:** 2026-02-23

---

#### T-657497: Week 1: Implement test_state_machine.py (25 unit tests)

[WORKER STATUS] pr_workflow_failed: gh pr create failed: unknown flag: --no-draft

Usage:  gh pr create [flags]

Flags:
  -a, --assignee login       Assign people by their login. Use "@me" to self-assign.
  -B, --base branch          The branch into which you want your code merged
  -b, --body string

[WORKFLOW INCOMPLETE] pr_workflow_failed: gh pr create failed: unknown flag: --no-draft

Usage:  gh pr create [flags]

Flags:
  -a, --assignee login       Assign people by their login. Use "@me" to self-assign.
  -B, --base branch          The branch into which you want your code merged
  -b, --body string

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min
- **Completed:** 2026-02-24

---

#### T-657498: Week 1: Implement test_prompt_builder.py (20 unit tests)

[WORKER STATUS] PR not found for current branch

[WORKFLOW INCOMPLETE] PR not found for current branch

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min
- **Completed:** 2026-02-24

---

#### T-657499: Week 1: Implement test_processor_logic.py (30 unit tests)

[WORKER STATUS] pr_workflow_failed: unexpected branch for PR creation: master

[WORKFLOW INCOMPLETE] pr_workflow_failed: unexpected branch for PR creation: master

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 480min
- **Completed:** 2026-02-24

---

#### T-657500: Week 2: Implement test_pipeline_integration.py (20 tests)

False failure: Work completed via PR #243 (commit 601249b). File test_pipeline_integration.py exists with 22 tests (exceeds required 20). Branch already merged and cleaned up, causing 'No commits between main and T-657500-auto' error.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 480min
- **Completed:** 2026-02-24

---

#### T-657501: Week 2: Implement test_git_operations.py (10 tests)

[WORKER STATUS] pr_workflow_failed: unexpected branch for PR creation: master

[WORKFLOW INCOMPLETE] pr_workflow_failed: unexpected branch for PR creation: master

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min
- **Completed:** 2026-02-24

---

#### T-657502: Week 2: Implement test_rate_limits.py (10 tests)

False failure resolved by resolve-T-657502 worker. Work already complete and merged via PRs #234 and #98. File fox-tools/tests/integration/test_rate_limits.py exists with all 10 required tests (5 GitHub rate limit tests, 3 OpenAI tests, 2 concurrency tests).

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min
- **Completed:** 2026-02-24

---

#### T-657503: Week 3: Implement test_performance.py (10 tests) - PRIORITY

[WORKER STATUS] pr_workflow_failed: unexpected branch for PR creation: master

[WORKFLOW INCOMPLETE] pr_workflow_failed: unexpected branch for PR creation: master

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 720min
- **Completed:** 2026-02-24

---

#### T-657504: Week 4: Implement test_security.py (15 tests) - CRITICAL

[WORKER STATUS] pr_workflow_failed: unexpected branch for PR creation: master

[WORKFLOW INCOMPLETE] pr_workflow_failed: unexpected branch for PR creation: master

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 600min
- **Completed:** 2026-02-24

---

#### T-657515: Implement unit tests: database operations & state transitions

✅ SUCCESS (false negative - PR merged)

Auto branch creation (T-657523) working perfectly. Worker created feature branch, committed code, PR merged successfully.

Marked failed due to validation bug (T-657514) - validation doesn't recognize merged PRs yet.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-21

---

#### T-657516: Implement unit tests: error detection & classification

✅ SUCCESS (false negative - PR merged)

Auto branch creation (T-657523) working perfectly. Worker created feature branch, committed code, PR merged successfully.

Marked failed due to validation bug (T-657514) - validation doesn't recognize merged PRs yet.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-21

---

#### T-657517: Implement integration tests: processor task claiming

workflow complete (validated)

PR: #109

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=109 branch=test/T-657517-processor-claiming head_sha=dca604681073

---
AUDIT: completed_by=processor-2445693 reason=worker_status_file validation=worker_reported_success

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-21

---

#### T-657518: Implement integration tests: validation & completion

workflow complete (validated)

PR: #118

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=118 branch=T-657518-auto head_sha=ea847208bfca

---
AUDIT: completed_by=processor-2522428 reason=worker_status_file validation=worker_reported_success

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-21

---

#### T-657521: Set up test infrastructure & CI integration

workflow complete (validated)

PR: #111

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=111 branch=feat/T-657521-test-infra-ci head_sha=46ba75de43e1

---
AUDIT: completed_by=processor-2445693 reason=worker_status_file validation=worker_reported_success

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-21

---

#### T-657524: Fix integration tests to use public API

✅ Fixed manually

**Root cause:** roadmap/db.py was a shim trying to load from nested tools/tools/ directory (deleted earlier). Tests couldn't import DB class.

**Solution:** Replaced shim with actual db.py module from fox-tools repo.

**Result:** All 17 previously failing integration tests now pass (21/21 PASSED in 37.74s)

Committed directly to master (d389177)

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 45min
- **Completed:** 2026-02-21

---

