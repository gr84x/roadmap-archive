# Agent Versioning & Updates

**Project ID:** MST-045  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Establish version pinning + safe upgrade workflow (preview/diff/rollback).

---

## Tasks (5 total)


### ✅ DONE (5)

#### T-530: Define agent versioning policy (semantic-ish, pinned vs floating, environments)

Comprehensive versioning policy doc complete at knowledge/infrastructure/agent-versioning-policy.md (11.8 KB)

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-531: Add version fields to agents registry (agents.json) and surface in CC Agents page

Schema updated: added desiredVersion, currentVersion (runtime-only), lastVersionCheck. CC Agents page shows desired/current/drift badge. Docs at knowledge/infrastructure/AGENT-VERSIONING.md. Completed 2026-02-04.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-532: Build update checker (diff + changelog) for OpenClaw + CC

Update checker script complete at tools/updates/check-updates.py. Docs at knowledge/infrastructure/UPDATE-CHECKER.md. Checks OpenClaw (npm) + CC (git/VERSION). Produces human-readable + JSON reports. Read-only, no auto-update.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-533: Implement safe update workflow (dry-run, backup, apply, health verify, rollback plan)

Integrate with CC Cron manager / Admin actions

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-534: Document runbook: upgrade/rollback per agent + staging flow

Comprehensive upgrade/rollback runbook added to knowledge/infrastructure/OPERATIONS.md — covers definitions, pre-flight, dry-run, step-by-step upgrades (OpenClaw + CC), rollback plans, staging flow, known gotchas. Complete 2026-02-04.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

