# AI Life Coach

**Project ID:** MST-023  
**Status:** 🔵 in_progress  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/ai-life-coach-api.git

Phone-callable AI life coach with 3 personas. Design complete at `knowledge/projects/ai-life-coach/DESIGN.md`. Platform: Vapi.ai (~$20/mo at 30 min/week). Blocked on Nick creating Vapi account.

---

## Tasks (17 total)


### ⏳ QUEUED (1)

#### T-264: Test all 3 coaches end-to-end

Voice quality, persona accuracy, conversation flow

- **Priority:** 50
- **Owner:** Nick
- **Category:** N/A
- **Estimated:** 60min

---


### ✅ DONE (16)

#### T-260: Design coach personas and routing

3 coaches: Marcus (strategy), Sage (emotional), Kai (daily planning)

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-261: Nick creates Vapi.ai account

Vapi.ai account created

- **Priority:** 50
- **Owner:** Nick
- **Category:** N/A
- **Estimated:** 10min
- **Completed:** 2026-02-08

---

#### T-262: Configure coaches in Vapi (system prompts, voices)

Coaches configured in Vapi: Marcus, Sage, Kai + Greeter

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min
- **Completed:** 2026-02-08

---

#### T-263: Set up phone number + greeter routing

Comprehensive setup runbook created at knowledge/projects/ai-life-coach/vapi-phone-setup-runbook.md (20KB). Covers phone number purchase, greeter configuration, routing setup, required info checklist, recommended scripts, troubleshooting, cost breakdown. Complete 2026-02-04.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min

---

#### T-265: Integrate with Fox (session summaries, follow-ups)

Coach sessions feed back to Fox for tracking

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-1208: SEC: Encrypted Backups

noop worker: prepared workspace (cloned https://github.com/gr84x/fox-workspace.git)

- **Priority:** 3
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 120min
- **Completed:** 2026-02-18

---

#### T-1209: SEC: Incident Response Plan

noop worker: prepared workspace (cloned https://github.com/gr84x/fox-workspace.git)

- **Priority:** 3
- **Owner:** Fox
- **Category:** operations
- **Estimated:** 90min
- **Completed:** 2026-02-18

---

#### T-1210: SEC: Client Consent Management

2026-02-18T22:47:05.310784Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T22:47:05.333211Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T22:47:05.358274Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T22:47:05.380855Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T22:47:05.403198Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T22:47:05.425438Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 3
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 150min
- **Completed:** 2026-02-18

---

#### T-1211: SEC: Secrets Rotation Policy

2026-02-18T10:06:06.662449Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5

- **Priority:** 3
- **Owner:** Fox
- **Category:** operations
- **Estimated:** 60min
- **Completed:** 2026-02-18

---

#### T-1204: SEC: Data Encryption at Rest

2026-02-18T22:54:35.796862Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T22:54:35.828530Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T22:54:35.840418Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T22:54:35.856037Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T22:54:35.882524Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T22:54:35.920731Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-18

---

#### T-1205: SEC: Data Retention Policy

2026-02-18T22:30:34.468917Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T22:30:34.490761Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T22:30:34.512758Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T22:30:34.534903Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T22:30:34.556982Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T22:30:34.578853Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-18

---

#### T-1206: SEC: Right to Deletion Endpoint

2026-02-18T22:17:33.674949Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T22:17:33.703074Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T22:17:33.728103Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T22:17:33.753574Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T22:17:33.776091Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T22:17:33.800233Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 2
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-18

---

#### T-1207: SEC: Review Third-Party DPAs

2026-02-18T23:02:06.206693Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T23:02:06.228889Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T23:02:06.251117Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T23:02:06.273054Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T23:02:06.295308Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T23:02:06.317197Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 2
- **Owner:** Fox
- **Category:** research
- **Estimated:** 120min
- **Completed:** 2026-02-18

---

#### T-1201: SEC: API Key Authentication

2026-02-18T22:37:34.940101Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T22:37:34.966160Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T22:37:34.990260Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T22:37:35.014718Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T22:37:35.037076Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T22:37:35.059920Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-18

---

#### T-1202: SEC: Salt Phone Number Hashes

2026-02-18T21:56:01.925224Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T21:56:01.948186Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T21:56:01.970898Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T21:56:01.993000Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T21:56:02.015115Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T21:56:02.037696Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-18

---

#### T-1203: SEC: Access Logging

2026-02-18T22:22:34.092729Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T22:22:34.117052Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T22:22:34.138898Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T22:22:34.160642Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T22:22:34.182345Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T22:22:34.203848Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-18

---

