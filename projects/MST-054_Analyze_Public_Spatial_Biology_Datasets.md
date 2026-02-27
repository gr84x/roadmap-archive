# Analyze Public Spatial Biology Datasets

**Project ID:** MST-054  
**Status:** 🔵 in_progress  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/fox-tools.git

Download and analyze real public spatial transcriptomics datasets (10x Xenium, NanoString CosMx, MERFISH) to build domain expertise and test Spatial Explorer against real data.

---

## Tasks (51 total)


### ⏳ QUEUED (1)

#### T-999101: Fix failing integration test: test_automerge_race_condition_merged_pr_on_main (detached HEAD)

- **Priority:** 90
- **Owner:** Fox
- **Category:** content
- **Estimated:** 45min

---


### ✅ DONE (42)

#### T-999095: Fix broken content test suite - update test fixtures for foxtools namespace migration

Content pipeline test suite is completely broken with ModuleNotFoundError: No module named 'tools.roadmap'. Test fixtures in tests/fixtures/database.py and tests/utils/db_builder.py need to be updated to use foxtools namespace instead of tools namespace. This is blocking all content pipeline validation.

- **Priority:** 90
- **Owner:** Fox
- **Category:** content
- **Estimated:** 30min
- **Completed:** 2026-02-26

---

#### T-999099: Fix test_automerge_timing.py - add missing logger parameter

Fixed missing logger parameter in test_automerge_timing.py. Added logging import and test logger, updated all 4 calls to _ensure_pr_created_and_automerge() to include logger parameter. All 5 tests now passing. PR #335 merged.

- **Priority:** 90
- **Owner:** Fox
- **Category:** content
- **Completed:** 2026-02-26

---

#### T-999096: Fix failing integration test: test_stuck_task_auto_requeues spawn_state assertion

Fixed test_stuck_task_auto_requeues by updating integration test helper functions to use new schema (applications/milestone_id instead of projects/project_id).

The requeue_stuck_tasks() function was already correctly resetting spawn_state='queued' - the issue was purely in the test code using outdated schema references.

All 22 integration tests now pass.

PR: https://github.com/gr84x/fox-tools/pull/333

- **Priority:** 85
- **Owner:** Fox
- **Category:** content
- **Estimated:** 30min
- **Completed:** 2026-02-26

---

#### T-999102: Fix error_classifier: 'unexpected syntax in parser' should be non-transient

✅ Fixed error_classifier pattern matching bug. Added r'syntax.*parser' pattern to non_transient_patterns list to catch 'unexpected syntax in parser' errors. All tests pass (49/49). PR #339 created: https://github.com/gr84x/fox-tools/pull/339

- **Priority:** 85
- **Owner:** Fox
- **Category:** content
- **Estimated:** 20min
- **Completed:** 2026-02-26

---

#### T-1467: Update SWE-WORKFLOW.md with CI requirements

Add Step 6: Repository Setup - create repo with CI workflow, README badge. Make CI part of done criteria for new projects.

- **Priority:** 55
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 15min
- **Completed:** 2026-02-12

---

#### T-1468: Update SYSADMIN-WORKFLOW.md with CD requirements

Added mandatory CD section, deploy.yml template, CC pattern reference, deployment checklist

[auto-block] missing repo_url

- **Priority:** 55
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 15min
- **Completed:** 2026-02-13

---

#### T-1469: Project health checks enforce CI/CD

Health checks now verify deploy/CD workflow exists, flags projects without CD as unhealthy

[auto-block] missing repo_url

- **Priority:** 55
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-13

---

#### T-1449: Project registry schema + data model

Projects table schema + seed data for 7 projects created

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1450: Project health check script

Hardened project_health.py with better test discovery, UTC-based activity checks, improved deploy reachability. Added 4 passing tests.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1451: CC Projects page - backend API

Projects health API endpoints created with tests

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1452: CC Projects page - frontend UI

Projects page at /projects with health badges, repo/deploy/CI links, filtering. 13 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1453: Add CI/CD workflows for RedBoil service

RedBoil CI/CD workflows created - needs secrets configured

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1454: Add CI/CD workflows for RedReef service

RedReef CI/CD workflows created - needs secrets + systemd service on droplet

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1455: Add CI/CD workflows for Sizzle games

Sizzle CI workflow created - HTML/CSS linting + tests for all 4 prototypes

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1456: Rename roadmap "projects" to "initiatives" in CC UI

Renamed projects to initiatives in CC roadmap UI

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1457: Heartbeat integration for project health

Project health script created, integrated into heartbeat

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 3min
- **Completed:** 2026-02-12

---

#### T-620: Find and catalog public spatial datasets (10x, NanoString, GEO, Zenodo)

Catalog complete: 13 high-quality datasets documented at knowledge/projects/spatial-transcriptomics/datasets-catalog.md covering 10x Visium, GEO submissions, and multi-platform resources. Includes beginner-friendly recommendations.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-06

---

#### T-621: Download and analyze a Xenium dataset — document file formats, quirks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-622: Download and analyze a CosMx dataset — document file formats, quirks

CosMx format analysis completed - documentation files created in knowledge/cancer-research/

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 45min
- **Completed:** 2026-02-08

---

#### T-623: Write up findings in KB (knowledge/cancer-research/spatial-data-formats/)

[2026-02-06] KB write-up completed. See knowledge/cancer-research/spatial-data-formats/.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-999052: Delete sprint functionality

Add ability to delete sprints from sprints screen

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999053: Rename sprint functionality

Add ability to rename sprints

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999054: Rearrange/reschedule sprints

Move sprint before another and auto-fill calendar

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999055: Generate sprint codenames via Ollama

Replace date-based names with generated codenames (e.g., Raging Penguin, Cool Tornado)

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999056: Calendar color key

Add color key to calendar (Blue: short, etc)

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999057: Per-week calendar view

Add per-week view, default to per-week view on mobile

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999058: Draft content from promoted idea

When promoting idea to sprint, build scripts and posts from the idea

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999059: Idea at sprint level

Content pieces not 1:1 with ideas. Idea is at sprint level and influences initial content

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999060: Configurable sprint start day

Change start day of sprint. Content flows from start day onward (may not start Sunday but will be 7 days)

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999061: Mobile-first content item list UX

Improve content item list UX, mobile-first design

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999062: Clarify stage vs status

Clarify difference between stage and status, allow updating stage from sprint management screen

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999063: Shuffle content pieces in schedule

Add ability to reorder content pieces within sprint schedule

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999064: Specify day of content piece

Add ability to specify day (0-6 internally, translate to day of week on screen)

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999065: Friendly format names

Use friendly names for format, add ability to change content piece format

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999066: Add slot on mobile

Add ability to add slot to sprint even on mobile

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-26

---

#### T-999083: Resolve duplicate script modal PRs and merge conflicts (PR #360, #359)

- **Priority:** 50
- **Owner:** Fox
- **Category:** content
- **Completed:** 2026-02-26

---

#### T-999085: Investigate and merge blocked publish modal fix (PR #361)

RESOLVED: PR #361 does not exist. The publish modal fix was actually completed in PR #294 (T-999069) and merged on 2026-02-26. Publish modal functionality is working correctly. Marking as complete to unblock workflow.

- **Priority:** 50
- **Owner:** Fox
- **Category:** content
- **Completed:** 2026-02-26

---

#### T-999086: Resolve publish modal PR conflicts - merge or close duplicates #361, #375, #376

RESOLVED: PRs #361, #375, #376 do not exist in the fox-tools repo. The publish modal was successfully fixed in PR #294 (T-999069, merged 2026-02-26). No duplicate PRs to resolve. Publish modal functionality verified working. Marking as complete.

- **Priority:** 50
- **Owner:** Fox
- **Category:** content
- **Completed:** 2026-02-26

---

#### T-999093: Clean up orphaned publish modal duplicate tasks (T-999088/89/91)

- **Priority:** 50
- **Owner:** Fox
- **Category:** content
- **Completed:** 2026-02-26

---

#### T-1507: Fix task processor daemon duplicate queueing

Added task_id deduplication in queue_for_heartbeat_spawn - prevents same task from being queued multiple times

- **Priority:** 10
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-13

---

#### T-1513: Clean up task processor logging - only meaningful events

Added pending_spawn status, removed spawn_request_queued noise, only log meaningful events (started/completed/failed/retry), show last_checked_at on UI

- **Priority:** 10
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-13

---

#### T-1509: Comprehensive task processor documentation (inline + KB)

Added 1600+ lines of docs: inline docstrings in task_processor.py + knowledge/engineering/TASK-PROCESSOR.md KB article

- **Priority:** 9
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-13

---


### 🚫 CANCELLED (7)

#### T-1470: Task processor auto-adds CI/CD tasks for new projects

When creating project tasks, auto-generate CI setup (SWE) and CD+DNS setup (SysAdmin) tasks.

[auto-block] missing repo_url

- **Priority:** 55
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min

---

#### T-999088: Resolve orphaned publish modal task references - locate or recreate missing PRs

- **Priority:** 50
- **Owner:** Fox
- **Category:** content
- **Completed:** 2026-02-26

---

#### T-999089: Investigate orphaned publish modal PRs and resolve T-999088

- **Priority:** 50
- **Owner:** Fox
- **Category:** content
- **Completed:** 2026-02-26

---

#### T-999091: Resolve orphaned publish modal PRs and task references

- **Priority:** 50
- **Owner:** Fox
- **Category:** content
- **Completed:** 2026-02-26

---

#### T-999092: Consolidate duplicate publish modal tasks (T-999088/89/91) into single actionable task

Duplicate - T-999091 already resolved by prior worker

- **Priority:** 50
- **Owner:** Fox
- **Category:** content

---

#### T-1516: Task processor: direct spawn to worker agent, limit to max_workers

Processor now spawns directly via cron.add agentTurn; removed spawn-queue flow; logs task_started/completed/failed/retry only

[auto-block] missing repo_url

- **Priority:** 10
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

#### T-1517: Require session_key when setting status=running

task update --status running now blocked, must use spawn command with session_key

[auto-block] missing repo_url

- **Priority:** 10
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

