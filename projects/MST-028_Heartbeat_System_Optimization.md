# Heartbeat System Optimization

**Project ID:** MST-028  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Optimize heartbeat for monitoring + maintenance. System health checks, activity log enrichment via local LLM, activeHours config. Heartbeat no longer processes tasks (dispatcher handles that).

---

## Tasks (5 total)


### ✅ DONE (5)

#### T-310: Add system health checks to heartbeat

Automated health check script at tools/health/health_check.sh, integrated into HEARTBEAT.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-311: Build activity log enrichment script (Ollama)

Script at tools/activity/enrich_activity_log.py — enriches logs with categories+summaries via Ollama (fallback: heuristics). Integrated into HEARTBEAT.md Step 3

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-312: Configure heartbeat activeHours + interval

1h interval, 24/7 (no activeHours per Nick)

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 48min

---

#### T-313: Sub-agent health monitor

Script at tools/dispatch/monitor_subagents.py — detects stuck (>20min) or missing sessions, logs to activity.jsonl

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-314: Calendar + inbox integration in heartbeat

Gmail helper at tools/google/gmail_check.sh, calendar at tools/google/calendar_events.sh. Both OAuth scopes active.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

