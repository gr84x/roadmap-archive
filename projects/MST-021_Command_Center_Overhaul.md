# Command Center Overhaul

**Project ID:** MST-021  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Transform CC from read-only dashboard into a true command center. All features build on the FastAPI + Jinja2 stack already running on great-fox at cc.gr84x.com.
Built task detail view system — `/task/T-XXX` pages showing task info, activity timeline, sub-agent sessions. Cross-linked roadmap → task detail, activity log ↔ task detail. Deployed to production. **T-205 Unified search complete** — single search bar across roadmap, KB, memory files, and activity logs with TF/IDF-based ranking. Fully deployed and tested.

---

## Tasks (18 total)


### ✅ DONE (17)

#### T-200: Chat interface — SSE streaming via OpenResponses API

Live at cc.gr84x.com/chat — SSE streaming, markdown rendering, OAuth

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-201: Infrastructure dashboard — DO API integration

Live at cc.gr84x.com/infra — droplet status, CPU/RAM/disk metrics, costs, auto-refresh

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min

---

#### T-202: Health monitor — ping all services

Integrated into infra dashboard — monitors CC, OpenClaw gateway, fox-ollama; displays status, latency, alerts; auto-refreshes every 60s

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-203: Activity log — Fox action timeline

CC dashboard page reading logs/activity.jsonl. Shows: all agent activity (main + sub-agents), trigger source (cron/heartbeat/user), model used, token count, cost estimate, task status. Timeline UI with filters (event/trigger/agent/status/search).

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-204: KB editor — create/edit markdown articles

Deployed to cc.gr84x.com/kb/edit. Features: file browser, raw markdown editor with live preview, create/edit/save, security (path traversal protection, file type filtering, size limits). Mobile responsive.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min

---

#### T-205: Unified search — roadmap + KB + memory + summaries

Single search bar, ranked results across all sources. Deployed at cc.gr84x.com/search

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-211: Daily Summary view in CC

Show daily briefing, interactive task checkboxes for Nick to mark completed

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min

---

#### T-215: Activity log — agent runtime tracking

Backend: event pairing (dispatch→complete/error) by taskId+label, runtime computation (_runtime field with startTime/endTime/durationSec/status). Frontend: live timer updates (1s refresh) for running tasks, color-coded durations (blue=running, green=complete, red=error), pulsing animation. Handles ts/timestamp field variations. Deployed to production.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-206: Mobile responsive redesign

Implemented: hamburger nav menu (collapsible on mobile), mobile-first CSS (better touch targets 44px+, larger fonts, improved spacing), table→card conversion on mobile (.mobile-cards class), responsive breakpoints (768px/480px). Updated base.html + style.css + credentials/tasks/activity templates. Deployed to cc.gr84x.com.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-207: Task board — Kanban view of roadmap

Live at cc.gr84x.com/kanban — drag-and-drop status updates, filter by owner/project/search, mobile-responsive

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-208: Improve project readability — better status indicators

Added status badges (Complete/In Progress/Blocked/Queued), completion % display, ongoing task markers (purple ♾️ badge), excludes ongoing tasks from completion %. Live on cc.gr84x.com

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min

---

#### T-212: Credential manager page in CC

View/add/rotate credentials, expiry alerts. See PRJ-025 design

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-213: Usage/cost dashboard

API token spend, model usage breakdown, daily/monthly trends. Live at cc.gr84x.com/usage

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min

---

#### T-214: Main menu redesign

Implemented: left sidebar nav (desktop), hamburger menu (mobile), Quick Actions section (Search/New KB/Roadmap/Chat), improved accessibility (aria labels, keyboard nav, focus styles), section-based navigation (Overview/Knowledge/System/Monitoring). Deployed to cc.gr84x.com

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-209: Cost tracker — API + infra spend

Complete cost tracking page at cc.gr84x.com/costs — monthly totals (current + previous month), daily trend (30d) and monthly trend (6mo) charts, model breakdown, resilient to missing cost data. Mobile-friendly CSS bar charts (no Chart.js). Parses logs/activity.jsonl for API costs + integrates DO infra costs.

- **Priority:** 40
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-210: Cron job manager UI

View/create/edit/disable crons, run history. Live at cc.gr84x.com/cron

- **Priority:** 40
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min

---

#### T-1563: Restore deleted CC features: sidebar, CI/CD, pipeline control

Restored collapsible sidebar, CI workflow, pipeline control routes+page

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-18

---


### 🚫 CANCELLED (1)

#### T-1579: Discord typing tracker - track who is typing where

Parent project frozen

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min

---

