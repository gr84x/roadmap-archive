# OpenClaw for Wife

**Project ID:** MST-035  
**Status:** 🧊 icebox  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Set up an OpenClaw instance for Nick's wife. Separate agent, own personality/workspace. **Recommendation: Option A (Separate Discord bot + separate workspace on same droplet)**. Design doc at `knowledge/projects/openclaw-for-wife/DESIGN.md`. Implementation guide at `knowledge/projects/openclaw-for-wife/IMPLEMENTATION.md`. Workspace provisioned 2026-02-03. **Next: Nick creates Discord bot, configures, and onboards wife (40 min).**

---

## Tasks (5 total)


### ✅ DONE (3)

#### T-657344: [SYSADMIN] Repo setup: OpenClaw for Wife

Post-restart notification test

- **Priority:** 1000
- **Owner:** Sysadmin
- **Category:** infrastructure
- **Completed:** 2026-02-18

---

#### T-450: Design approach — shared infra vs separate, channel setup

Design complete at knowledge/projects/openclaw-for-wife/DESIGN.md — Recommendation: Option A (separate Discord bot + workspace, same droplet, $0/mo)

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-451: Provision + configure instance

Workspace created at /home/node/.openclaw/workspace-wife/, config file at openclaw-wife.json, systemd service created, Luna personality (SOUL.md) configured. Implementation guide: knowledge/projects/openclaw-for-wife/IMPLEMENTATION.md. Quick start: QUICKSTART.md. **Manual steps remaining:** Discord bot creation (Nick, 5 min), config update (Nick/Fox, 5 min), service start (Fox, 2 min), testing (Nick, 5 min), wife onboarding (Nick, 15 min).

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

