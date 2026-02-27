# Tech Debt Analyzer

**Project ID:** MST-064  
**Status:** 🔵 in_progress  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/tech-debt-analyzer.git

Spec referenced in transcript: knowledge/products/tech-debt-analyzer/SPEC.md
Created with 9 tasks (T-844–T-852)

---

## Tasks (10 total)


### ✅ DONE (10)

#### T-657324: Bug: syntax error in calculate_debt_score

2026-02-18T15:01:45.517957Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T15:01:45.541013Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7140-2f7b-7951-ba24-8f0713e7fef2
2026-02-18T15:01:45.564569Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 100
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 15min
- **Completed:** 2026-02-18

---

#### T-844: V0 MVP: GitHub OAuth + repo clone + baseline metrics

GitHub OAuth + repo clone + baseline metrics implemented

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-08

---

#### T-845: V0 MVP: PDF report template

PDF report generator + API using fpdf2. Shareable via signed download URLs. Mounted at /api/v1/reports/pdf with tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-846: Hotspot detection (churn × complexity)

Hotspot detector implemented - ranks files by churn × complexity. Script at scripts/hotspots.py, reports at reports/T-846-hotspots.md and .csv

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-847: Dependency risk + secrets scanning

Dependency audit + secrets scan complete. Found Python vuln packages (python-multipart, authlib, jinja2, starlette, requests, gitpython). CRITICAL: plaintext secrets found in id_ed25519, cc-migration-report.md, .env.production - recommend rotation.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-848: Cost model v1 (debt → $$$)

Cost model v1 implemented - converts tech-debt hotspots into maintenance tax, remediation effort, and risk cost estimates

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-849: Deploy demo

Flask demo web UI implemented. Endpoints at / (demo page), /demo (form), /api/analyze (JSON). Run with scripts/run_demo.sh. 12 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-850: Sample anonymized report

Created sample anonymized report + one-pager for sales/marketing. Artifacts at artifacts/PRJ-064/T-850-sample-anonymized-report.md and T-850-sample-anonymized-report-onepager.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-851: GitLab integration

2026-02-18T22:04:02.777409Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T22:04:02.796766Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T22:04:02.822709Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T22:04:02.848953Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T22:04:02.871283Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T22:04:02.893266Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-18

---

#### T-852: V1 self-serve flow

2026-02-18T22:11:03.122154Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T22:11:03.136342Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T22:11:03.161159Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-18T22:11:03.186721Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T22:11:03.215204Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-18T22:11:03.237593Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-18

---

