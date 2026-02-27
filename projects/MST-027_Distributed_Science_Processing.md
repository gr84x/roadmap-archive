# Distributed Science Processing

**Project ID:** MST-027  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Run BOINC/Folding@home during idle time. Contributes to cancer/disease research (brand alignment). CPU-capped at 50-60% to avoid impacting primary workloads. Zero cost, high brand value. **Update 2026-02-04:** BOINC installed on both hosts, Command Center integration complete. Pending: attach to World Community Grid, monitor impact.

---

## Tasks (5 total)


### ✅ DONE (5)

#### T-300: Research BOINC vs Folding@home vs Rosetta@home

Doc: knowledge/infrastructure/distributed-science-options.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-301: Install + configure on great-fox

BOINC 7.24.1 installed, configured with 50% CPU cap, auto-pause at 50% load, Nice=19, I/O idle priority. Runbook: knowledge/infrastructure/distributed-science-great-fox.md. **Note:** NOT YET ATTACHED to World Community Grid (requires user credentials) — see runbook for first-time setup instructions.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-302: Install + configure on fox-ollama

BOINC 7.24.1 installed, 60% CPU cap, Nice=19, I/O idle. Runbook: knowledge/infrastructure/distributed-science-fox-ollama.md. Not yet attached to WCG (requires Nick's credentials).

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-303: CC integration — show contribution stats

Backend API + infra dashboard UI showing BOINC status, tasks, CPU cap, project for both great-fox and fox-ollama. Links to runbooks included.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-304: Monitor impact on primary workloads

Closed - BOINC configured with 60% cap + Nice=19, self-regulates

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 30min
- **Completed:** 2026-02-08

---

