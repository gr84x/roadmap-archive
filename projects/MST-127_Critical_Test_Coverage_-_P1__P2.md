# Critical Test Coverage - P1 & P2

**Project ID:** MST-127  
**Status:** 🟢 active  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/fox-tools.git

_No description_

---

## Tasks (16 total)


### ✅ DONE (16)

#### T-657540: [SYSADMIN] Repo setup: Critical Test Coverage - P1 & P2

workflow complete (validated)

PR: #141

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=141 branch=main head_sha=a028e16ff682

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 1000
- **Owner:** Sysadmin
- **Category:** infrastructure
- **Completed:** 2026-02-21

---

#### T-657534: Implement notification system tests (8 tests)

PR #139 merged successfully. All 8 notification system tests implemented and passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-21

---

#### T-657535: Implement morning gate tests (6 tests)

workflow complete (validated)

PR: #140

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=140 branch=T-657535-auto head_sha=307d1d7a1080

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 45min
- **Completed:** 2026-02-21

---

#### T-657536: Implement heartbeat orchestration tests (10 tests)

PR #142 merged successfully. All 10 heartbeat orchestration tests implemented and passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 75min
- **Completed:** 2026-02-21

---

#### T-657537: Implement database schema tests (8 tests)

PR #143 merged successfully. All 8 database schema tests implemented and passing. False negative (automerge timing).

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-21

---

#### T-657538: Implement automerge timing tests (5 tests)

PR #138 merged successfully. All 5 automerge timing regression tests implemented and passing. False negative due to git sha mismatch (the exact stale code issue T-657541 will test).

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 45min
- **Completed:** 2026-02-21

---

#### T-657539: Implement import resolution tests (4 tests)

PR #145 merged successfully. All 4 import resolution tests implemented and passing. False negative: worker.py line 1529 still has --no-draft flag (T-657522 only removed from docs, not code).

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-21

---

#### T-657541: Implement deployment sync tests (6 tests)

PR #144 merged successfully. All 6 deployment sync tests implemented and passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-21

---

#### T-657542: Remove all unsupported --no-draft flags from worker.py

workflow complete (validated)

PR: #146

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=146 branch=main head_sha=314aefdc0987

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-21

---

#### T-657545: Implement automerge timing tests

workflow complete (validated)

PR: #148

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=148 branch=main head_sha=e4909b389f75

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-21

---

#### T-657546: Implement import resolution tests

False failure resolved by resolve-T-657546 worker. Import resolution tests already implemented and merged via PR #149 (commit 8aaa651, Feb 21) and PR #191 (commit b846f2e, Feb 23). File tests/test_import_resolution.py exists with comprehensive coverage. Git push rejection was expected post-merge behavior.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-23

---

#### T-657547: Implement deployment sync tests

False failure resolved by resolve-T-657547 worker. Deployment sync tests already completed via PR #228 (commit 37957ad) and PR #152 (commit 58bd778). File tests/test_deployment_sync.py exists with deployment sync regression tests. Both PRs merged to main.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min
- **Completed:** 2026-02-24

---

#### T-657543: Implement heartbeat orchestration tests

False failure resolved by resolve-T-657543 worker. Heartbeat orchestration tests already implemented in tests/test_heartbeat.py via PR #229 (commit 0b37241a77), merged Feb 24. Task failed when trying to re-create already-merged work.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 300min
- **Completed:** 2026-02-24

---

#### T-657544: Implement database schema tests

[WORKER STATUS] origin/main sha does not match local HEAD (remote=774f230a40 local=d2de0ed344)

[WORKFLOW INCOMPLETE] origin/main sha does not match local HEAD (remote=774f230a40 local=d2de0ed344)

codex run finished

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min
- **Completed:** 2026-02-24

---

#### T-657550: Fix validation race condition: accept merged PRs on main branch

workflow complete (validated)

PR: #153

WORKER_EVIDENCE: steps_completed=auto_merge,branch,commits,pr_created,push pr_number=153 branch=main head_sha=2ba2e31bbbcd

---
AUDIT: completed_by=processor-2646849 reason=worker_status_file validation=worker_reported_success

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 45min
- **Completed:** 2026-02-21

---

#### T-657642: Fix automerge false failures on 'unstable status' errors

Workers mark tasks as failed when gh pr merge --auto returns 'Pull request is in unstable/clean status'. This is a timing issue - CI hasn't registered yet. PR actually merges successfully after CI passes. Fix: Treat these GitHub-specific errors as non-fatal, verify PR exists, mark success if PR is created.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-22

---

