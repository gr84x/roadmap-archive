# CC Real Dashboard & Notifications

**Project ID:** MST-047  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Replace current roadmap-as-homepage with a real operational dashboard.
Notifications center integrated into dashboard (alerts, reminders, system events).
Today's calendar events prominent on dashboard.
Quick-glance: system health, active workers, recent activity, priorities.

---

## Tasks (6 total)


### ✅ DONE (6)

#### T-546: Design dashboard layout (wireframes, data sources, widgets)

Comprehensive dashboard design spec complete at knowledge/projects/command-center/dashboard/DESIGN.md. Includes wireframes, widget specs, data sources, implementation plan.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-547: Build notification system (backend model + API + storage)

Types: alerts, reminders, task completions, system warnings. Read/unread state. Persistence in JSON or SQLite.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-548: Build dashboard frontend (widget grid, responsive, auto-refresh)

Card-based grid. Calendar widget pulls from Google Calendar API. Notification bell with unread count. | ✅ Done — dashboard UI (grid/auto-refresh), calendar + notifications widgets + APIs (2026-02-04)

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-549: Integrate calendar events widget (Google Calendar API)

Show today + tomorrow events. Pull from tools/google/calendar_events.sh or direct API.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-550: Wire notification sources (dispatcher, heartbeat, cron, system alerts)

Dispatcher completions, health check failures, maintenance reminders, cron results all feed notifications.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-551: Replace / as dashboard instead of roadmap list

Move roadmap list to /roadmap. Dashboard becomes the landing page.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

