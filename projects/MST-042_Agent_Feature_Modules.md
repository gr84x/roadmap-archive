# Agent Feature Modules

**Project ID:** MST-042  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Modularize Fox's capabilities into enable/disable features per agent. New agents ship with Ollama (free) and CC by default. Premium models (Anthropic/OpenAI), Discord, heartbeat, dispatcher, morning brief, calendar, gmail, health checks, market research, autonomous engineering — all opt-in modules. Foundation for scaling agent fleet without duplicating complexity.

---

## Tasks (9 total)


### ✅ DONE (9)

#### T-500: Design feature module architecture

Feature registry, enable/disable per agent, config schema, dependency graph

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-501: Build feature registry + config system

JSON-based feature flags in agents.json, validation, defaults — Implementation complete 2026-02-03

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-502: Modularize Discord channel

Discord as opt-in module, setup wizard — Complete 2026-02-03

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-503: Modularize heartbeat + health monitoring

Setup wizard at tools/agents/enable_heartbeat_feature.py, docs updated, Complete 2026-02-03

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-504: Modularize premium model providers

Anthropic/OpenAI fully modular. Setup wizard at tools/agents/enable_premium_models_feature.py, features.json enhanced, docs complete. New agents default to Ollama (free). Complete 2026-02-03.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-505: Modularize dispatcher + autonomous cycles

Dispatcher + autonomous-eng fully modular. Setup wizard at tools/agents/enable_dispatcher_feature.py, features.json enhanced with cost/security details, comprehensive docs. Agents reactive by default - dispatcher/autonomous opt-in only. Complete 2026-02-03.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-506: Modularize calendar + gmail integration

Google OAuth integrations fully modular. Setup wizard at tools/agents/enable_google_integration_feature.py, features.json enhanced with security/cost details, comprehensive docs in DESIGN.md + README.md. Calendar & Gmail opt-in with encrypted OAuth tokens. Complete 2026-02-03.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-507: Build CC feature management UI

Full-featured feature management system deployed to Command Center. Backend: GET /api/agents/features (fetch registry + agent configs), POST /api/agents/{id}/features (update with validation). Frontend: Feature pills showing explicit + auto-added dependencies, modal UI with category-grouped toggles, dependency/conflict warnings, cost badges. Validates server-side before persisting. Complete 2026-02-03.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-508: Agent provisioning CLI/script

Comprehensive provisioning CLI at tools/agents/provision_agent.py — interactive/non-interactive modes, feature validation, dependency resolution, workspace scaffolding. Docs updated. Complete 2026-02-03.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

