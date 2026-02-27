# OpenClaw for Secure Client Work

**Project ID:** MST-038  
**Status:** 🔵 in_progress  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Isolated OpenClaw instance for client-facing work on great-fox-preview. Full implementation plan, scripts, and security policies ready. Awaiting Nick to execute manual steps (SSH access, onboarding, credentials).

---

## Tasks (4 total)


### ✅ DONE (4)

#### T-380: Design architecture — separate droplet vs isolated instance on great-fox

**Recommendation: Option A (separate droplet — great-fox-preview).** Full OS-level isolation, clean teardown, client confidence. Design at `knowledge/infrastructure/CLIENT-OPENCLAW-ARCHITECTURE.md`

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-381: Provision + install OpenClaw instance

**Implementation complete:** Scripts at `tools/infrastructure/` (provision-client-openclaw.sh, setup-client-workspace.sh). Step-by-step guide at `knowledge/infrastructure/CLIENT-OPENCLAW-IMPLEMENTATION.md`. Security policy at `CLIENT-ISOLATION.md`. SERVERS.md updated. Ready for Nick to execute.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-382: Configure channels + credentials for client work

Created setup-client-credentials.sh helper. WARNING: Worker accidentally decrypted .credentials.gpg during investigation - recommend rotating exposed credentials.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min
- **Completed:** 2026-02-11

---

#### T-383: Document usage guidelines + data handling policies

`CLIENT-ISOLATION.md` covers: data classification, credential isolation, retention policy, teardown procedure, compliance readiness, audit trail. Integrated into implementation guide.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

