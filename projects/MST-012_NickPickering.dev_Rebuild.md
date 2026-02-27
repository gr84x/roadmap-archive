# NickPickering.dev Rebuild

**Project ID:** MST-012  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Superseded by PRJ-043 (gr84x.com). nickpickering.dev permanently redirects to gr84x.com.

---

## Tasks (6 total)


### ✅ DONE (6)

#### T-120: Design site structure + wireframes

Design doc: knowledge/projects/nickpickering-dev/DESIGN.md — 10 sections covering IA, wireframes (6 pages × desktop/mobile), content model (Profile/Role/Project/Skill objects), accessibility (WCAG AA, keyboard nav, semantic HTML), technical stack (vanilla static + FastAPI AI backend), AI-queryability (RAG architecture), deployment (Cloudflare), risks, metrics. Includes ASCII wireframes for Home, Experience, Projects, Skills Matrix, Honest Fit Assessment, Ask AI chat pages. Ready for T-121 (content build).

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-121: Build portfolio content (experience, skills, projects)

Nick provides career history, Fox structures Superseded — nickpickering.dev now redirects to gr84x.com

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-122: Implement AI chatbot ("Ask AI About Me")

TF/IDF-based RAG chatbot with FastAPI backend + vanilla JS frontend (2026-02-04)

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-123: Implement "Honest Fit Assessment" feature

Backend + frontend complete with streaming SSE, conservative mode, corpus loader

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-124: Deploy to DO or existing App Platform

Deployed via systemd + Caddy on great-fox (nickpickering.dev) — full deployment docs in projects/nickpickering-dev/DEPLOYMENT.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-125: Connect custom domain (nickpickering.dev)

Infrastructure ready: systemd service + Caddy config deployed. Needs: (1) Nick add ANTHROPIC_API_KEY to deploy/.env (2) Update Cloudflare DNS A record to 167.172.22.186. Full instructions: projects/nickpickering-dev/deploy/SETUP-INSTRUCTIONS.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 48min

---

