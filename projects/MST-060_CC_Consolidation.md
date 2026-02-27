# CC Consolidation

**Project ID:** MST-060  
**Status:** ⚪ queued  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Driven by Nick feedback: reduce noise/overload, unify navigation, improve search, make task mgmt map to worker queues, and harden with regression tests + git-tracked changes.

---

## Tasks (15 total)


### ✅ DONE (15)

#### T-687: Define new CC information architecture + navigation model (spec → routes → nav)

Create top-level IA (Home, Work, Workers, Knowledge, CRM, Activity, System). Fix nav inconsistencies and reduce duplicated "Dashboard" labeling.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-688: Header cleanup: move Search to header; remove dark mode toggle + keyboard shortcut; add Settings drawer

Header cleanup complete - search in header, keyboard shortcuts removed, settings drawer pattern confirmed

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-689: Notification center declutter: header shows only critical alerts; move everything else into drawer

Critical=broken things needing attention + suspicious events. Everything else accessible but not interruptive.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-691: Unified search: index roadmap/tasks, KB, CRM, activity; implement result types + keyboard UX

Unified search complete - indexes tasks/KB/CRM/workers, keyboard nav, 'next task' shortcut

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-692: Roadmap/task management reimagining: tasks as native worker queues + recurring/ongoing work model

Completed via SQLite migration (PRJ-066)

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 720min
- **Completed:** 2026-02-08

---

#### T-695: Daily Summary: fix functionality + add per-page smoke/regression test suite

Daily wizard v2 implemented 2026-02-08

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-696: Git tracking workflow: ensure CC changes are committed and pushed (preflight checks)

Git tracking workflow complete - test_and_push.sh script created, spec updated

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-999098: Fix test suite import statements - migrate remaining tools.* to foxtools.*

Successfully migrated all remaining tools.* imports to foxtools.* namespace in test suite. Fixed test_heartbeat.py, test_repo_map_generate.py, and test_import_resolution.py. PR #334 merged. Zero tools.* imports remaining in test files. Test suite now 529/585 passing.

- **Priority:** 95
- **Owner:** Fox
- **Category:** content
- **Estimated:** 30min
- **Completed:** 2026-02-26

---

#### T-999104: Fix stable_diffusion_service_api import errors - complete foxtools namespace migration

Fixed by migrating stable_diffusion_service_api to foxtools namespace. PR: https://github.com/gr84x/fox-tools/pull/340

- **Priority:** 90
- **Owner:** Fox
- **Category:** content
- **Estimated:** 30min

---

#### T-690: Dashboard simplification: convert to "Home" focused on next actions + worker health (reduce visual overload)

Replace multi-dashboard repetition with a single Home and progressive disclosure sections.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 360min

---

#### T-693: Workers status page: what they are working on, stuck detection, queue visibility

Workers status page complete - shows active tasks, stuck detection, queue preview, pause/stop controls

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-08

---

#### T-694: Self-improvement pipeline: suggestions-only with approval gate + trend monitoring intake

Self-improvement pipeline complete - suggestions queue with approval gate, trend intake, no auto-execute

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 360min
- **Completed:** 2026-02-08

---

#### T-697: CRM mobile-first cleanup: de-cramp header, standardize search field styling, preserve Kanban

CRM mobile cleanup complete - standardized form controls, responsive header/filters, Kanban preserved

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 360min
- **Completed:** 2026-02-08

---

#### T-698: KB consolidation: remove "New KB" entry points; improve discovery/organization; ensure clickable links for KB paths

Nick supplies content. CC should browse/search KB well and render file paths as clickable links.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-06

---

#### T-1479: Rename 'Initiatives' to 'Sprints' in CC UI

Update roadmap.html, roadmap.js, any backend references

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-12

---

