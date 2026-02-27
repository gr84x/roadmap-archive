# CRM — Lead & Proposal Tracking

**Project ID:** MST-048  
**Status:** 🔵 in_progress  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Lightweight CRM built into CC. No Salesforce/HubSpot — just what Nick needs.
Track: leads (source, status, value), proposals (sent, accepted, rejected), close rate.
Pipeline view: prospect → contacted → proposal → negotiation → won/lost.
Revenue forecasting from pipeline data.

---

## Tasks (5 total)


### ✅ DONE (5)

#### T-552: Design CRM data model (leads, proposals, pipeline stages, metrics)

Comprehensive CRM data model complete at knowledge/projects/crm/CRM-DATA-MODEL.md (29KB). Full entity definitions (Lead, Contact, Company, Opportunity, Proposal, Activity, Note), relationships, stage enums, metrics (conversion rate, win rate, time-in-stage, pipeline value, forecast), v1/v2 scope, JSON schema examples, storage recommendation (SQLite for CC). Ready to implement. Completed 2026-02-04.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-553: Build CRM backend (CRUD API + storage)

✅ Done — Implemented SQLite-backed CRM DB (data/crm.db) with tables stages/leads/proposals + seed stages. Added OAuth-protected (or X-Internal-Key) CRUD API endpoints for leads and proposals with basic filters (stage/status/search). Deployed to production and verified via curl.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-554: Build CRM frontend (pipeline view, lead list, proposal tracker)

Kanban-style pipeline view. List view with filters. Stats: close rate, avg deal size, pipeline value.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-555: Build metrics dashboard (close rate, pipeline value, conversion funnel)

Charts: pipeline by stage, win rate over time, revenue forecast. Integrate into main dashboard.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-556: Seed with existing client data + cancer research targets

CRM seeded - 3 current clients + 11 cancer research targets added to prospect queue

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min
- **Completed:** 2026-02-08

---

