# CC Roadmap Overhaul

**Project ID:** MST-138  
**Status:** 🟢 active  
**Category:** infrastructure  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/command-center

_No description_

---

## Tasks (18 total)


### ✅ DONE (17)

#### T-657643: DB migration: rename projects table to roadmap_sprints

workflow complete (validated)

PR: #143

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=143 branch=main head_sha=a522883b7d04

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Completed:** 2026-02-22

---

#### T-657644: Update all code references from projects to roadmap_sprints

workflow complete (validated)

PR: #149

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=149 branch=main head_sha=3df27898cde3

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Completed:** 2026-02-22

---

#### T-657645: Add 'paused' sprint status

[VALIDATION OVERRIDE] Error detected in notes: Critical error detected: 2026-02-22T01:07:14.182264Z ERROR codex_core::models_manager::manager: failed to renew cache TTL: EOF while parsing a string at line 300 column

2026-02-22T01:07:14.182264Z ERROR codex_core::models_manager::manager: failed to renew cache TTL: EOF while parsing a string at line 300 column 21933

PR: #136

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=136 branch=T-657645-paused-sprint-status head_sha=5bb7cf31dc06

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-22

---

#### T-657646: Task pipeline: ignore paused sprints

name 'logger' is not defined

---
AUDIT: completed_by=processor-2646849 reason=worker_exit validation=not_run

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-23

---

#### T-657647: Fix double icons on archived/icebox sprints

codex run finished

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-22

---

#### T-657648: Owner dropdown (Fox/Nick only)

codex run finished

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-22

---

#### T-657649: Per-sprint history section

codex run finished

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-22

---

#### T-657650: Remove or improve roadmap stats

codex run finished

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-22

---

#### T-657651: Add text search for sprints

False failure resolved by resolve-T-657651 worker. Text search for sprints already implemented via PR #147 (commit fe182d8). Searches sprint titles, slot content (hook/body/cta/notes/voiceover), and linked content ideas. UI at /sprints with ?q= parameter, backend _search_sprints() function with multi-token AND logic. Full test coverage in test_sprints_search.py.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-22

---

#### T-657652: Filter by sprint status (dropdown)

codex run finished

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-22

---

#### T-657653: Filter by project

codex run finished

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-22

---

#### T-657654: Add ability to create roadmap sprint

False failure resolved by resolve-T-657654 worker. Roadmap sprint creation feature already implemented via PR #151 (commit 25bdb8b, Feb 24). Includes add_roadmap_sprint() function, POST /api/roadmap and /api/roadmap-sprints endpoints, test suite, frontend UI. Worker repo path discovery issue caused false error.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-22

---

#### T-657655: Add ability to create task in sprint

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-23

---

#### T-657656: Associate sprints with Projects (not repo URLs)

Projects have repo URLs. Update task pipeline to use project repo URLs.

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Completed:** 2026-02-23

---

#### T-657657: Task pipeline: use project repo URLs

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-22

---

#### T-657658: Inline task editing

Edit task: name, state, priority, dependencies, owner inline

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-24

---

#### T-657659: Websocket: real-time sprint/task updates

Live updates across sessions

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-24

---


### 🚫 CANCELLED (1)

#### T-001602: Fix test_npm_install failures affecting pipeline

Detected failure pattern requiring infrastructure fix.

Pattern: test_npm_install
Occurrences: 5 failures in last 2 hours
Severity: high

Affected tasks: T-000001, T-000002, T-000003

Investigation steps:
1. Review error logs from affected tasks
2. Identify root cause (common dependency, config issue, etc.)
3. Implement fix
4. Verify with test task
5. Document resolution

Success criteria:
- Root cause identified and documented
- Fix deployed and tested
- No recurrence of this pattern for 24 hours


- **Priority:** 2
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min

---

