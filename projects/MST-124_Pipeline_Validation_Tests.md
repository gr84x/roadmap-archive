# Pipeline Validation Tests

**Project ID:** MST-124  
**Status:** 📦 archived  
**Category:** engineering  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/fox-tools

Minimal test suite to verify pipeline safety mechanisms

---

## Tasks (19 total)


### ⏳ QUEUED (1)

#### T-657493: Add GitHub Actions deploy workflow for fox-tools

[WORKER STATUS] pr_workflow_failed: unexpected branch for PR creation: master

[WORKFLOW INCOMPLETE] pr_workflow_failed: unexpected branch for PR creation: master

codex run finished

---
AUDIT: completed_by=processor-2020702 reason=worker_status_file validation=worker_reported_failure

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-20

---


### ✅ DONE (18)

#### T-657468: SUCCESS TEST: Create simple hello.py and commit

[VALIDATION] Task marked done in 2min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1582271 reason=worker_exit validation=not_run

AUDIT: manually corrected by Fox - PR #76 merged successfully at 00:28:19 UTC. Validation false negative.

RESULT: ✅ SUCCESS - Worker received task instructions correctly, created hello.py with CLI args, committed, opened PR, auto-merged. Instruction delivery bug FIXED by T-657470.

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

#### T-657471: Pass task instructions via CLI args instead of DB reads

[VALIDATION] Task marked done in 3min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1582271 reason=worker_exit validation=not_run

MANUAL CORRECTION: PR #75 merged successfully at 2026-02-20T14:25:58Z.

Changes: Pass task notes via CLI args (+12/-1 lines)
Impact: Reduces DB coupling in workers, improves instruction delivery reliability

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-20

---

#### T-657485: Improve validation to detect open PRs

False failure: PR detection already implemented in commit ef6bb52 (T-657482, PR #91). Feature includes _lookup_github_pr_evidence() function that checks for open/merged PRs via GitHub API.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-20

---

#### T-657486: Improve worker completion contract and error reporting

[VALIDATION] Task marked done in 2min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=not_run

MANUAL CORRECTION: PR #88 merged successfully at 2026-02-20T13:38:48Z. Validation false negative.

Changes:
- Enhanced worker.py with structured status.json contract (261 insertions)
- Updated processor.py to consume structured status (67 insertions)
- Added test coverage (54 insertions)
- Total: +372/-10 lines across 3 files

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-20

---

#### T-657489: Complete T-657485 - push PR detection enhancement

False failure: Parent task T-657485 already complete. PR detection feature implemented via commit ef6bb52 (T-657482, PR #91, merged 2026-02-20). Validation error was due to missing git repo in worker workspace, not missing feature.

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

#### T-657470: Fix worker.py to use ROADMAP_DB_PATH env var

[VALIDATION] Task marked done in 3min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1582271 reason=worker_exit validation=not_run

AUDIT: manually corrected by Fox - PR #74 merged successfully, validation false negative

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 15min
- **Completed:** 2026-02-20

---

#### T-657478: PIPELINE TEST: Success - Multi-file commit

[VALIDATION] Task marked done in 2min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=not_run

--- MANUAL CORRECTION (2026-02-20) ---
PR #84 merged at 2026-02-20T13:09:31Z (math helpers). Validation false negative.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

#### T-657479: PIPELINE TEST: Failure - No commits

MANUAL CORRECTION (2026-02-25)

This was a NEGATIVE TEST CASE to verify pipeline validation correctly flags engineering tasks with no commits.

TEST RESULT: ✅ SUCCESS
The validation system correctly detected and flagged the absence of commits with error:
'[VALIDATION] Task marked done in 2min but no PR/commit found'

This proves the validation logic in tools/dispatch/error_detection.py is working as designed. The task appearing as 'failed' in the database was the EXPECTED outcome of the test.

Original error notes preserved for audit trail:
[VALIDATION] Task marked done in 2min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=not_run

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

#### T-657480: PIPELINE TEST: Research task skips validation

codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=validation_passed

- **Priority:** 1
- **Owner:** Fox
- **Category:** research
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

#### T-657481: PIPELINE TEST: Design task skips validation

[VALIDATION] Task marked done in 3min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=not_run

--- MANUAL CORRECTION (2026-02-20) ---
Design task incorrectly failed by old validation code (design in needs_pr check). Should have skipped validation.

- **Priority:** 1
- **Owner:** Fox
- **Category:** design
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

#### T-657482: PIPELINE TEST: Success - PR with tests

[VALIDATION] Task marked done in 4min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=not_run

--- MANUAL CORRECTION (2026-02-20) ---
PR #85 merged at 2026-02-20T13:14:23Z (json helpers). Validation false negative.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

#### T-657483: Fix: Remove design from validation categories

[VALIDATION FAILED] No git repository found in workspace

codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=validation_failed

MANUAL CORRECTION: PR #87 merged successfully. Validation false negative (git repo not detected).

Changes:
- Removed "design" from needs_pr check in error_detection.py:124
- Added test coverage for design category validation skip
- Design tasks will now correctly skip workspace validation

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 5min
- **Completed:** 2026-02-20

---

#### T-657484: Investigate: Why workers fail to push/create PRs

codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=validation_passed

- **Priority:** 1
- **Owner:** Fox
- **Category:** research
- **Estimated:** 15min
- **Completed:** 2026-02-20

---

#### T-657487: Fix validation false negatives - improve git repo detection

[VALIDATION] Task marked done in 4min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=not_run

MANUAL CORRECTION: PR #89 merged successfully at 2026-02-20T14:26:10Z.

Changes: Robust git repo detection in validation (+181/-16 lines)
Impact: Fixes validation false negatives (git repo not detected)

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-20

---

#### T-657488: Fix worker PR creation - implement T-657484 recommendations

[VALIDATION] Task marked done in 3min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=not_run

MANUAL CORRECTION: PR #90 merged successfully at 2026-02-20T14:24:56Z. Validation false negative.

Changes: +433/-37 lines
File: T-657488 automate PR workflow
Impact: Implements T-657484 recommendations - workers now use --body-file, check for existing PRs, validate PR creation before marking done


- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 45min
- **Completed:** 2026-02-20

---

#### T-657490: V2 TEST: Design task validation skip

[VALIDATION] Task marked done in 1min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=not_run

--- MANUAL CORRECTION (2026-02-20) ---
Design validation test. Failed due to old code running (before processor restart). Would pass with current code.

- **Priority:** 1
- **Owner:** Fox
- **Category:** design
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

#### T-657491: V2 TEST: Worker completes full PR workflow

[VALIDATION] Task marked done in 2min but no PR/commit found. Engineering tasks require code changes.

Original notes:
codex run finished

---
AUDIT: completed_by=processor-1932085 reason=worker_exit validation=not_run

MANUAL CORRECTION: PR #93 merged successfully at 2026-02-20T14:36:13Z. Validation false negative.

Changes: String helper utilities (+73 lines)
Impact: Test confirmed worker completed full PR workflow (push, PR, auto-merge)

ROOT CAUSE: Processor was running OLD CODE. Workspace tools/ not pulled after PRs merged. Restarted processor with updated code.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

#### T-657492: V2 TEST: Validation detects git repos correctly

Implemented comprehensive validation tests for git repo detection. Tests cover workspace root, repo/ subdirectory, worktrees, and error cases. Commit 2a6ea0f pushed to branch T-657492-validation-git-repo-detection

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-20

---

