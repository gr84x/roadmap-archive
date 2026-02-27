# CC WebSocket Live Updates

**Project ID:** MST-050  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Replace polling with WebSocket for live updates across CC.
Activity feed, notifications, task status changes, health checks — all push in real-time.
FastAPI supports WebSocket natively. Broadcast to all connected clients.
Foundation for collaborative multi-user CC in the future.

---

## Tasks (5 total)


### ✅ DONE (5)

#### T-561: Design WebSocket architecture (channels, message types, auth)

Channels: activity, notifications, health, tasks. Auth via session cookie. Reconnect logic.
✅ Done — design doc at knowledge/projects/command-center/websocket-architecture.md

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-562: Build WebSocket server (FastAPI endpoint + connection manager)

Connection pool, broadcast helper, per-channel subscriptions. Caddy already proxies WS.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-563: Build client-side WebSocket manager (JS module, auto-reconnect)

Shared JS module all pages import. Exponential backoff reconnect. Event dispatch to page-specific handlers.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-564: Wire activity log + notifications to WebSocket push

When activity.jsonl gets a new entry, push to WS subscribers. Same for notifications. Completed: wire activity.jsonl tail -> WS channel 'activity' + alert toasts (T-564).

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-04

---

#### T-565: Migrate existing polling pages to WebSocket (activity, infra, dashboard)

Remove setInterval polling, replace with WS event handlers. Graceful fallback if WS unavailable.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

