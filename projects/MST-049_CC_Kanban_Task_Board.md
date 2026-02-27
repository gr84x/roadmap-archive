# CC Kanban Task Board

**Project ID:** MST-049  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Visual task board — columns by status (Queued, In Progress, Blocked, Done).
Drag-and-drop status changes that write back to roadmap.json.
Filter by project, owner, priority. Color-code by project.
Now that roadmap is structured JSON, kanban writes are trivial.

---

## Tasks (4 total)


### ✅ DONE (4)

#### T-557: Build kanban board frontend (columns, cards, drag-and-drop)

Implemented kanban board with HTML5 drag-and-drop. Template at frontend/templates/kanban.html, JS at frontend/static/js/kanban.js. Mobile-friendly, cards show task ID/name/owner/project badge.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-558: Wire drag-and-drop to PUT /api/tasks/{id}/status

Drag-and-drop wired to PATCH /api/tasks/{id}/status. Optimistic UI with error rollback. Writes to roadmap.json via existing API.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-559: Add filters (project, owner, priority) and search

Added filters (project, owner, priority) and text search to Kanban board. Filters persist in URL params (projectId, owner, priority, q). Client-side filtering, drag-and-drop still works. Dropdowns auto-populate from task data.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-560: Add task quick-edit modal (inline editing from kanban)

Click card to edit name, notes, owner, effort, priority. Save via PATCH /api/tasks/{id}. Modal with toast notifications.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

