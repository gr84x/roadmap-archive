# CC Deep Bug Review

**Project ID:** MST-052  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Comprehensive audit of every CC page, API endpoint, and feature.
Test every button, form, link, filter, search, modal.
Generate a task for each bug found — track and fix systematically.
Include: JS console errors, broken layouts, dead links, API failures, edge cases.
Known issue: Chat send button not working (under investigation).

---

## Tasks (142 total)


### ✅ DONE (141)

#### T-573: Audit all CC pages — click every button, test every feature, log all bugs

Comprehensive bug audit complete. Found 29 bugs across 7 categories (2 critical, 10 high, 14 medium, 3 low). Full report at knowledge/projects/command-center/bug-audit-2026-02-04.md. Tested all API endpoints, auth flows, static resources, page routing, error handling. Completed 2026-02-04.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-574: Audit all CC API endpoints — test every route with valid + invalid input

Test: auth required, correct responses, error handling, edge cases. Check for 500s, missing error messages, silent failures.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-575: Fix: Chat send button not working

Known bug. JS event handlers not firing. No POST /api/chat reaches server. Overlay pointer-events fix deployed — needs verification. May need deeper JS debugging.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-577: Fix all P0 bugs from audit

Critical bugs: broken features, data loss, auth issues, crashes.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-579: Fix BUG-001: API returns 307 redirect instead of 401 for unauthenticated /api/*

BUG-001 (Critical; Security) — from CC bug audit. Fixed 2026-02-04.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-580: Fix BUG-002: Internal API key fails for POST /api/index/rebuild

BUG-002 (Critical; Functionality) — from CC bug audit. Fixed 2026-02-04.

- **Priority:** 95
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-576: Generate bug tasks from audit results (1 task per bug)

After T-573/T-574 complete, create individual tasks for each bug. Add to this project.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-578: Fix all P1/P2 bugs from audit

Visual glitches, UX issues, edge cases, mobile problems. ✅ Verified P1/P2 audit items already implemented in codebase; no additional deltas required.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-581: Fix BUG-003: Add CSRF protection for state-changing endpoints

BUG-003 (High; Security) — from CC bug audit.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-582: Fix BUG-004: Add rate limiting for API endpoints

BUG-004 (High; Security/Performance) — from CC bug audit.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-583: Fix BUG-005: Validate search query length on /api/search and /api/unified-search

BUG-005 (High; Performance/DoS) — from CC bug audit.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-584: Fix BUG-006: Graceful 400 for malformed project/task IDs

BUG-006 (High; Error handling) — from CC bug audit.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-585: Fix BUG-007: Validate Content-Type application/json for POST/PUT

BUG-007 (High; API robustness) — from CC bug audit.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-586: Fix BUG-008: Configure CORS headers/middleware

BUG-008 (High; API integration) — from CC bug audit.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-587: Fix BUG-009: Log failed authentication attempts (/auth/callback)

BUG-009 (High; Security audit) — from CC bug audit.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-589: Fix BUG-011: Add pagination to /api/tasks endpoint

BUG-011 (High; Performance) — from CC bug audit.

- **Priority:** 80
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-588: Fix BUG-010: Replace deprecated datetime.utcnow() usage

BUG-010 (Medium; Tech debt) — from CC bug audit.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-591: Fix BUG-013: Add empty-state UI for empty search results

BUG-013 (Medium; UX) — from CC bug audit.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-592: Fix BUG-014: Document task status update notes field

BUG-014 (Medium; API documentation) — from CC bug audit. | ✅ Done — documented notes semantics for task status update endpoint (append vs overwrite).

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 48min

---

#### T-593: Fix BUG-015: Validate allowed task status values

BUG-015 (Medium; Validation) — from CC bug audit.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-594: Fix BUG-016: Define/remove toggleCompletedProjects() JS hook

BUG-016 (Medium; JavaScript error) — from CC bug audit.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-595: Fix BUG-017: Define/remove toggleProject() JS hook

BUG-017 (Medium; JavaScript error) — from CC bug audit.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-596: Fix BUG-018: Test + fix mobile responsiveness issues

BUG-018 (Medium; UX) — from CC bug audit.
✅ Done — mobile responsiveness fixes deployed (CSS + templates).

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-597: Fix BUG-019: Add JS global error boundary/handler

BUG-019 (Medium; Resilience) — from CC bug audit. | ✅ Done — added global JS error handler + backend logging endpoint.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-598: Fix BUG-020: Fix path traversal risk in /api/document/{path:path}

BUG-020 (Medium; Security) — from CC bug audit.
✅ Done — Hardened /api/document path handling (realpath+allowlist, blocks traversal/symlink escape).

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-602: Fix BUG-024: Add API versioning prefix (/api/v1)

BUG-024 (Medium; API design) — from CC bug audit.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-603: Fix BUG-025: Expand /health to check dependencies

BUG-025 (Medium; Monitoring) — from CC bug audit.

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-610: Build CC Regression Test Suite + Cron Job

Implemented automated CC regression tests script at tools/cc/regression_tests.py on 2026-02-04T09:11:37Z.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-711: BUG: api: GET /api/v1/roadmap returns JSON with projects[] — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/roadmap returns JSON with projects[]
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/roadmap returns JSON with projects[]",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-712: BUG: api: GET /api/v1/tasks returns JSON with tasks[] — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/tasks returns JSON with tasks[]
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/tasks returns JSON with tasks[]",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json

Done (2026-02-06T02:07:15Z): Fixed internal API auth: accept Authorization: Bearer <INTERNAL_API_KEY> (and X-Internal-Key) for require_auth; /api/v1/tasks now returns 200 under regression tests.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min

---

#### T-713: BUG: api: GET /api/v1/activity returns JSON with events[] — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/activity returns JSON with events[]
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/activity returns JSON with events[]",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-714: BUG: api: GET /api/v1/activity/live returns JSON with activeWorkers[] — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/activity/live returns JSON with activeWorkers[]
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/activity/live returns JSON with activeWorkers[]",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-715: BUG: api: GET /api/v1/activity/stats returns valid JSON — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/activity/stats returns valid JSON
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/activity/stats returns valid JSON",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-716: BUG: api: GET /api/v1/agents/status returns valid JSON — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/agents/status returns valid JSON
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/agents/status returns valid JSON",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-717: BUG: api: GET /api/v1/infra/droplets returns valid JSON — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/infra/droplets returns valid JSON
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/infra/droplets returns valid JSON",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-718: BUG: api: GET /api/v1/cron/jobs returns JSON with jobs[] — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/cron/jobs returns JSON with jobs[]
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/cron/jobs returns JSON with jobs[]",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-719: BUG: api: GET /api/v1/crm/metrics returns valid JSON — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/crm/metrics returns valid JSON
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/crm/metrics returns valid JSON",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-720: BUG: api: GET /api/v1/search?q=test returns valid JSON — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/search?q=test returns valid JSON
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/search?q=test returns valid JSON",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-721: BUG: api: GET /api/v1/kb/tree returns valid JSON — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/kb/tree returns valid JSON
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/kb/tree returns valid JSON",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-722: BUG: api: GET /api/v1/daily/dates returns JSON with dates[] — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/daily/dates returns JSON with dates[]
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/daily/dates returns JSON with dates[]",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-723: BUG: api: POST /api/v1/index/rebuild returns 200 — status_code=403

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: POST /api/v1/index/rebuild returns 200
Failure: status_code=403

Details:
{
  "name": "api: POST /api/v1/index/rebuild returns 200",
  "detail": "status_code=403",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-724: BUG: api: GET /api/roadmap (legacy) returns JSON with projects[] — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/roadmap (legacy) returns JSON with projects[]
Failure: status_code=401

Details:
{
  "name": "api: GET /api/roadmap (legacy) returns JSON with projects[]",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-725: BUG: api: GET /api/v1/daily/summary/{latest} returns 200 when dates exist — dates_status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/daily/summary/{latest} returns 200 when dates exist
Failure: dates_status_code=401

Details:
{
  "name": "api: GET /api/v1/daily/summary/{latest} returns 200 when dates exist",
  "detail": "dates_status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-726: BUG: api: tasks statusDisplay normalized (done → ✅ Done) — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:15Z
Base URL: http://127.0.0.1:8000

Test: api: tasks statusDisplay normalized (done → ✅ Done)
Failure: status_code=401

Details:
{
  "name": "api: tasks statusDisplay normalized (done → ✅ Done)",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-732: BUG: health: GET /health returns 200 + {status: ok} — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /health (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e824b0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: health: GET /health returns 200 + {status: ok}
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /health (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e824b0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "health: GET /health returns 200 + {status: ok}",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /health (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e824b0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42e824b0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /health (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e824b0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 242, in check_health\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /health (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e824b0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-733: BUG: availability: GET /login returns 200 without auth — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /login (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83e30>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: availability: GET /login returns 200 without auth
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /login (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83e30>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "availability: GET /login returns 200 without auth",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /login (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83e30>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42e83e30>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /login (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83e30>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 258, in check_login_page\n    r = sess.get(url, timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /login (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83e30>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-734: BUG: static: GET /static/css/style.css returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/css/style.css (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081d0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: static: GET /static/css/style.css returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/css/style.css (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081d0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "static: GET /static/css/style.css returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/css/style.css (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081d0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d081d0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/css/style.css (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081d0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 277, in check_static_assets\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/css/style.css (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081d0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-735: BUG: static: GET /static/js/activity.js returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/activity.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08530>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: static: GET /static/js/activity.js returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/activity.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08530>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "static: GET /static/js/activity.js returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/activity.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08530>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d08530>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/activity.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08530>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 277, in check_static_assets\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/activity.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08530>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-736: BUG: static: GET /static/js/kanban.js returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/kanban.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08860>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: static: GET /static/js/kanban.js returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/kanban.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08860>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "static: GET /static/js/kanban.js returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/kanban.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08860>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d08860>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/kanban.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08860>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 277, in check_static_assets\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /static/js/kanban.js (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08860>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-737: BUG: auth: unauth GET /api/v1/roadmap returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf43880620>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/v1/roadmap returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf43880620>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/v1/roadmap returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf43880620>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf43880620>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf43880620>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf43880620>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-738: BUG: auth: unauth GET /api/v1/tasks returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83260>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/v1/tasks returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83260>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/v1/tasks returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83260>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42e83260>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83260>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83260>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-739: BUG: auth: unauth GET /api/v1/activity returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d083b0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/v1/activity returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d083b0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/v1/activity returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d083b0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d083b0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d083b0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d083b0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-740: BUG: auth: unauth GET /api/v1/activity/live returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d082f0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/v1/activity/live returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d082f0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/v1/activity/live returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d082f0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d082f0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d082f0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d082f0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-741: BUG: auth: unauth GET /api/v1/activity/stats returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081a0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/v1/activity/stats returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081a0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/v1/activity/stats returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081a0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d081a0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081a0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d081a0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-742: BUG: auth: unauth GET /api/v1/agents/status returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09430>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/v1/agents/status returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09430>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/v1/agents/status returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09430>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d09430>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09430>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09430>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-743: BUG: auth: unauth GET /api/v1/search?q=test returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d098e0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/v1/search?q=test returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d098e0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/v1/search?q=test returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d098e0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d098e0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d098e0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d098e0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-744: BUG: auth: unauth GET /api/v1/kb/tree returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09ca0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/v1/kb/tree returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09ca0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/v1/kb/tree returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09ca0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d09ca0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09ca0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09ca0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-745: BUG: auth: unauth GET /api/v1/infra/droplets returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a0f0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/v1/infra/droplets returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a0f0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/v1/infra/droplets returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a0f0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0a0f0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a0f0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a0f0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-746: BUG: auth: unauth GET /api/roadmap returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/roadmap returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/roadmap returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0a4e0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-747: BUG: auth: unauth GET /api/tasks returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83fb0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/tasks returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83fb0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/tasks returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83fb0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42e83fb0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83fb0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83fb0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-748: BUG: auth: unauth GET /api/activity returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a690>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/activity returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a690>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/activity returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a690>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0a690>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a690>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a690>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-749: BUG: auth: unauth GET /api/activity/live returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a00>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/activity/live returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a00>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/activity/live returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a00>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d09a00>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a00>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a00>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-750: BUG: auth: unauth GET /api/activity/stats returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09550>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/activity/stats returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09550>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/activity/stats returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09550>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d09550>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09550>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09550>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-751: BUG: auth: unauth GET /api/agents/status returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09700>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/agents/status returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09700>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/agents/status returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09700>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d09700>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09700>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09700>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-752: BUG: auth: unauth GET /api/search?q=test returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d090a0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/search?q=test returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d090a0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/search?q=test returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d090a0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d090a0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d090a0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d090a0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-753: BUG: auth: unauth GET /api/kb/tree returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d088c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/kb/tree returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d088c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/kb/tree returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d088c0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d088c0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d088c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d088c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-754: BUG: auth: unauth GET /api/infra/droplets returns 401 (not redirect) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08c50>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /api/infra/droplets returns 401 (not redirect)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08c50>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /api/infra/droplets returns 401 (not redirect)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08c50>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d08c50>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08c50>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 320, in check_api_unauth\n    r = s.get(f\"{BASE_URL}{ep}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08c50>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-755: BUG: auth: unauth GET / redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b020>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET / redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b020>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET / redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b020>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0b020>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b020>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b020>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-756: BUG: auth: unauth GET /tasks redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b500>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /tasks redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b500>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /tasks redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b500>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0b500>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b500>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b500>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-757: BUG: auth: unauth GET /roadmap redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83020>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /roadmap redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83020>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /roadmap redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83020>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42e83020>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83020>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42e83020>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-758: BUG: auth: unauth GET /kanban redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0aa20>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /kanban redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0aa20>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /kanban redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0aa20>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0aa20>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0aa20>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0aa20>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-759: BUG: auth: unauth GET /agents redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08320>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /agents redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08320>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /agents redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08320>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d08320>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08320>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d08320>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-760: BUG: auth: unauth GET /crm redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d091c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /crm redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d091c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /crm redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d091c0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d091c0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d091c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d091c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-761: BUG: auth: unauth GET /activity redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09940>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /activity redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09940>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /activity redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09940>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d09940>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09940>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09940>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-762: BUG: auth: unauth GET /infra redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a90>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /infra redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a90>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /infra redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a90>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d09a90>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a90>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09a90>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-763: BUG: auth: unauth GET /cron redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b6b0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /cron redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b6b0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /cron redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b6b0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0b6b0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b6b0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0b6b0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-764: BUG: auth: unauth GET /credentials redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bb00>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /credentials redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bb00>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /credentials redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bb00>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0bb00>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bb00>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bb00>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-765: BUG: auth: unauth GET /sessions redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bf50>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /sessions redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bf50>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /sessions redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bf50>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0bf50>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bf50>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0bf50>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-766: BUG: auth: unauth GET /daily redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c470>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /daily redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c470>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /daily redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c470>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3c470>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c470>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c470>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-767: BUG: auth: unauth GET /notifications redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c8c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /notifications redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c8c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /notifications redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c8c0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3c8c0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c8c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c8c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-768: BUG: auth: unauth GET /usage redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0ba70>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /usage redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0ba70>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /usage redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0ba70>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0ba70>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0ba70>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0ba70>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-769: BUG: auth: unauth GET /knowledge redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a6c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /knowledge redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a6c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /knowledge redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a6c0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d0a6c0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a6c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d0a6c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-770: BUG: auth: unauth GET /chat redirects to /login — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09520>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: auth: unauth GET /chat redirects to /login
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09520>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "auth: unauth GET /chat redirects to /login",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09520>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d09520>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09520>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 362, in check_pages_unauth_redirect\n    r = s.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=False)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d09520>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-771: BUG: pages: auth GET / returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c3b0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET / returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c3b0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET / returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c3b0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3c3b0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c3b0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c3b0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-772: BUG: pages: auth GET /tasks returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c080>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /tasks returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c080>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /tasks returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c080>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3c080>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c080>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c080>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-773: BUG: pages: auth GET /roadmap returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d040>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /roadmap returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d040>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /roadmap returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d040>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3d040>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d040>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d040>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-774: BUG: pages: auth GET /kanban returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d1c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /kanban returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d1c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /kanban returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d1c0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3d1c0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d1c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /kanban (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d1c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-775: BUG: pages: auth GET /agents returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d670>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /agents returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d670>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /agents returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d670>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3d670>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d670>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /agents (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d670>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-776: BUG: pages: auth GET /crm returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d520>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /crm returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d520>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /crm returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d520>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3d520>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d520>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d520>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-777: BUG: pages: auth GET /crm/metrics returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dfa0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /crm/metrics returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dfa0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /crm/metrics returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dfa0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3dfa0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dfa0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dfa0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-778: BUG: pages: auth GET /activity returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e3c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /activity returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e3c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /activity returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e3c0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3e3c0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e3c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e3c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-779: BUG: pages: auth GET /daily returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e750>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /daily returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e750>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /daily returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e750>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3e750>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e750>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /daily (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e750>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-780: BUG: pages: auth GET /infra returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ea80>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /infra returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ea80>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /infra returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ea80>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3ea80>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ea80>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /infra (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ea80>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-781: BUG: pages: auth GET /cron returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e660>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /cron returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e660>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /cron returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e660>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3e660>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e660>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /cron (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e660>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-782: BUG: pages: auth GET /credentials returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ebd0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /credentials returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ebd0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /credentials returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ebd0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3ebd0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ebd0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /credentials (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ebd0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-783: BUG: pages: auth GET /sessions returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e720>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /sessions returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e720>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /sessions returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e720>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3e720>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e720>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /sessions (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e720>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-784: BUG: pages: auth GET /notifications returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /notifications returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /notifications returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3e4e0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /notifications (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e4e0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-785: BUG: pages: auth GET /usage returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ddf0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /usage returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ddf0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /usage returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ddf0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3ddf0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ddf0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /usage (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3ddf0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-786: BUG: pages: auth GET /knowledge returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dbe0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /knowledge returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dbe0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /knowledge returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dbe0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3dbe0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dbe0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /knowledge (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dbe0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-787: BUG: pages: auth GET /chat returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d850>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: pages: auth GET /chat returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d850>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "pages: auth GET /chat returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d850>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3d850>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d850>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 514, in check_pages_auth\n    r = sess.get(f\"{BASE_URL}{p}\", timeout=TIMEOUT_S, allow_redirects=True)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /chat (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d850>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-788: BUG: api: GET /api/v1/roadmap returns JSON with projects[] — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d4c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/roadmap returns JSON with projects[]
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d4c0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/roadmap returns JSON with projects[]",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d4c0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3d4c0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d4c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d4c0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-789: BUG: api: GET /api/v1/tasks returns JSON with tasks[] — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cc80>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/tasks returns JSON with tasks[]
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cc80>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/tasks returns JSON with tasks[]",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cc80>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3cc80>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cc80>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cc80>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-790: BUG: api: GET /api/v1/activity returns JSON with events[] — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c410>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/activity returns JSON with events[]
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c410>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/activity returns JSON with events[]",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c410>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3c410>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c410>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3c410>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-791: BUG: api: GET /api/v1/activity/live returns JSON with activeWorkers[] — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f140>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/activity/live returns JSON with activeWorkers[]
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f140>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/activity/live returns JSON with activeWorkers[]",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f140>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3f140>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f140>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/live (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f140>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-792: BUG: api: GET /api/v1/activity/stats returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f5f0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/activity/stats returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f5f0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/activity/stats returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f5f0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3f5f0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f5f0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/activity/stats (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f5f0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-793: BUG: api: GET /api/v1/agents/status returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f950>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/agents/status returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f950>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/agents/status returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f950>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3f950>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f950>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/agents/status (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f950>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-794: BUG: api: GET /api/v1/infra/droplets returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cbc0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/infra/droplets returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cbc0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/infra/droplets returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cbc0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3cbc0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cbc0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/infra/droplets (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cbc0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-795: BUG: api: GET /api/v1/cron/jobs returns JSON with jobs[] — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/cron/jobs (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cfb0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/cron/jobs returns JSON with jobs[]
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/cron/jobs (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cfb0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/cron/jobs returns JSON with jobs[]",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/cron/jobs (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cfb0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3cfb0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/cron/jobs (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cfb0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/cron/jobs (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3cfb0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-796: BUG: api: GET /api/v1/crm/metrics returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d430>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/crm/metrics returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d430>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/crm/metrics returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d430>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3d430>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d430>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d430>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-797: BUG: api: GET /api/v1/search?q=test returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d610>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/search?q=test returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d610>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/search?q=test returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d610>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3d610>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d610>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3d610>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-798: BUG: api: GET /api/v1/kb/tree returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dca0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/kb/tree returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dca0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/kb/tree returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dca0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3dca0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dca0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3dca0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-799: BUG: api: GET /api/v1/daily/dates returns JSON with dates[] — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e120>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/daily/dates returns JSON with dates[]
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e120>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/daily/dates returns JSON with dates[]",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e120>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3e120>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e120>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e120>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-800: BUG: api: POST /api/v1/index/rebuild returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e5a0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: POST /api/v1/index/rebuild returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e5a0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: POST /api/v1/index/rebuild returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e5a0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3e5a0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e5a0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 416, in check_api_auth\n    r = sess.post(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 637, in post\n    return self.request(\"POST\", url, data=data, json=json, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e5a0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-801: BUG: api: GET /api/roadmap (legacy) returns JSON with projects[] — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e990>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/roadmap (legacy) returns JSON with projects[]
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e990>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/roadmap (legacy) returns JSON with projects[]",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e990>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3e990>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e990>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 414, in check_api_auth\n    r = sess.get(url, timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3e990>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-802: BUG: api: GET /api/v1/daily/summary/{latest} returns 200 when dates exist — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f920>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/daily/summary/{latest} returns 200 when dates exist
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f920>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/daily/summary/{latest} returns 200 when dates exist",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f920>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3f920>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f920>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 435, in check_api_auth\n    r = sess.get(f\"{BASE_URL}/api/v1/daily/dates\", timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3f920>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-803: BUG: api: tasks statusDisplay normalized (done → ✅ Done) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3fe30>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:34:36Z
Base URL: http://127.0.0.1:8000

Test: api: tasks statusDisplay normalized (done → ✅ Done)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3fe30>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: tasks statusDisplay normalized (done → ✅ Done)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3fe30>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x7ecf42d3fe30>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3fe30>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 463, in check_api_auth\n    r = sess.get(f\"{BASE_URL}/api/v1/tasks?status=done&limit=500\", timeout=TIMEOUT_S)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7ecf42d3fe30>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-804: BUG: api: GET /api/v1/agents/status returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Read timed out. (read timeout=10.0)

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/agents/status returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Read timed out. (read timeout=10.0)

Details:
{
  "name": "api: GET /api/v1/agents/status returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Read timed out. (read timeout=10.0)",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 537, in _make_request\n    response = conn.getresponse()\n               ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 461, in getresponse\n    httplib_response = super().getresponse()\n                       ^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3.12/http/client.py\", line 1448, in getresponse\n    response.begin()\n  File \"/usr/lib/python3.12/http/client.py\", line 336, in begin\n    version, status, reason = self._read_status()\n                              ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3.12/http/client.py\", line 297, in _read_status\n    line = str(self.fp.readline(_MAXLINE + 1), \"iso-8859-1\")\n               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3.12/socket.py\", line 707, in readinto\n    return self._sock.recv_into(b)\n           ^^^^^^^^^^^^^^^^^^^^^^^\nTimeoutError: timed out\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 472, in increment\n    raise reraise(type(error), error, _stacktrace)\n          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/util.py\", line 39, in reraise\n    raise value\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 539, in _make_request\n    self._raise_timeout(err=e, url=url, timeout_value=read_timeout)\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 371, in _raise_timeout\n    raise ReadTimeoutError(\nurllib3.exceptions.ReadTimeoutError: HTTPConnectionPool(host='127.0.0.1', port=8000): Read timed out. (read timeout=10.0)\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 495, in check_api_auth\n    r, retry_meta = _maybe_retry_401(method, url, sess)\n                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 446, in _maybe_retry_401\n    r2 = _do(sess2)\n         ^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 426, in _do\n    return s.get(url, timeout=TIMEOUT_S)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 532, in send\n    raise ReadTimeout(e, request=request)\nrequests.exceptions.ReadTimeout: HTTPConnectionPool(host='127.0.0.1', port=8000): Read timed out. (read timeout=10.0)\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-805: BUG: api: GET /api/v1/infra/droplets returns valid JSON — status_code=500

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/infra/droplets returns valid JSON
Failure: status_code=500

Details:
{
  "name": "api: GET /api/v1/infra/droplets returns valid JSON",
  "detail": "status_code=500",
  "meta": {
    "retriedWithEnvFileKey": true,
    "envFileKeySource": "/opt/command-center",
    "retryStatusCode": 500
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-806: BUG: api: GET /api/v1/cron/jobs returns JSON with jobs[] — status_code=500

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/cron/jobs returns JSON with jobs[]
Failure: status_code=500

Details:
{
  "name": "api: GET /api/v1/cron/jobs returns JSON with jobs[]",
  "detail": "status_code=500",
  "meta": {
    "retriedWithEnvFileKey": true,
    "envFileKeySource": "/opt/command-center",
    "retryStatusCode": 500
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-807: BUG: api: GET /api/v1/crm/metrics returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0ccb56d0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/crm/metrics returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0ccb56d0>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/crm/metrics returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0ccb56d0>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x795e0ccb56d0>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0ccb56d0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 495, in check_api_auth\n    r, retry_meta = _maybe_retry_401(method, url, sess)\n                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 429, in _maybe_retry_401\n    r = _do(sess)\n        ^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 426, in _do\n    return s.get(url, timeout=TIMEOUT_S)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/crm/metrics (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0ccb56d0>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-808: BUG: api: GET /api/v1/search?q=test returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7b00>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/search?q=test returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7b00>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/search?q=test returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7b00>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x795e0c9a7b00>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7b00>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 495, in check_api_auth\n    r, retry_meta = _maybe_retry_401(method, url, sess)\n                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 429, in _maybe_retry_401\n    r = _do(sess)\n        ^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 426, in _do\n    return s.get(url, timeout=TIMEOUT_S)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/search?q=test (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7b00>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-809: BUG: api: GET /api/v1/kb/tree returns valid JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6000>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/kb/tree returns valid JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6000>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/kb/tree returns valid JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6000>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x795e0c9a6000>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6000>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 495, in check_api_auth\n    r, retry_meta = _maybe_retry_401(method, url, sess)\n                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 429, in _maybe_retry_401\n    r = _do(sess)\n        ^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 426, in _do\n    return s.get(url, timeout=TIMEOUT_S)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/kb/tree (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6000>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-810: BUG: api: GET /api/v1/daily/dates returns JSON with dates[] — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7f80>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/daily/dates returns JSON with dates[]
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7f80>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/daily/dates returns JSON with dates[]",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7f80>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x795e0c9a7f80>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7f80>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 495, in check_api_auth\n    r, retry_meta = _maybe_retry_401(method, url, sess)\n                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 429, in _maybe_retry_401\n    r = _do(sess)\n        ^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 426, in _do\n    return s.get(url, timeout=TIMEOUT_S)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7f80>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-811: BUG: api: POST /api/v1/index/rebuild returns 200 — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991400>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: POST /api/v1/index/rebuild returns 200
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991400>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: POST /api/v1/index/rebuild returns 200",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991400>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x795e0c991400>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991400>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 495, in check_api_auth\n    r, retry_meta = _maybe_retry_401(method, url, sess)\n                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 429, in _maybe_retry_401\n    r = _do(sess)\n        ^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 427, in _do\n    return s.post(url, timeout=TIMEOUT_S)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 637, in post\n    return self.request(\"POST\", url, data=data, json=json, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/index/rebuild (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991400>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-812: BUG: api: GET /api/roadmap (legacy) returns JSON — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991670>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/roadmap (legacy) returns JSON
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991670>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/roadmap (legacy) returns JSON",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991670>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x795e0c991670>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991670>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 495, in check_api_auth\n    r, retry_meta = _maybe_retry_401(method, url, sess)\n                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 429, in _maybe_retry_401\n    r = _do(sess)\n        ^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 426, in _do\n    return s.get(url, timeout=TIMEOUT_S)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/roadmap (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c991670>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-813: BUG: api: GET /api/v1/daily/summary/{latest} returns 200 when dates exist — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7170>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: GET /api/v1/daily/summary/{latest} returns 200 when dates exist
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7170>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: GET /api/v1/daily/summary/{latest} returns 200 when dates exist",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7170>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x795e0c9a7170>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7170>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 515, in check_api_auth\n    r, retry_meta = _maybe_retry_401(\"GET\", f\"{BASE_URL}/api/v1/daily/dates\", sess)\n                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 429, in _maybe_retry_401\n    r = _do(sess)\n        ^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 426, in _do\n    return s.get(url, timeout=TIMEOUT_S)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/daily/dates (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a7170>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-814: BUG: api: tasks statusDisplay normalized (done → ✅ Done) — exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6540>: Failed to establish a new connection: [Errno 111] Connection refused'))

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:21Z
Base URL: http://127.0.0.1:8000

Test: api: tasks statusDisplay normalized (done → ✅ Done)
Failure: exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6540>: Failed to establish a new connection: [Errno 111] Connection refused'))

Details:
{
  "name": "api: tasks statusDisplay normalized (done → ✅ Done)",
  "detail": "exception=HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6540>: Failed to establish a new connection: [Errno 111] Connection refused'))",
  "meta": {
    "traceback": "Traceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 203, in _new_conn\n    sock = connection.create_connection(\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 85, in create_connection\n    raise err\n  File \"/usr/lib/python3/dist-packages/urllib3/util/connection.py\", line 73, in create_connection\n    sock.connect(sa)\nConnectionRefusedError: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 791, in urlopen\n    response = self._make_request(\n               ^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 497, in _make_request\n    conn.request(\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 395, in request\n    self.endheaders()\n  File \"/usr/lib/python3.12/http/client.py\", line 1351, in endheaders\n    self._send_output(message_body, encode_chunked=encode_chunked)\n  File \"/usr/lib/python3.12/http/client.py\", line 1111, in _send_output\n    self.send(msg)\n  File \"/usr/lib/python3.12/http/client.py\", line 1055, in send\n    self.connect()\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 243, in connect\n    self.sock = self._new_conn()\n                ^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connection.py\", line 218, in _new_conn\n    raise NewConnectionError(\nurllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPConnection object at 0x795e0c9a6540>: Failed to establish a new connection: [Errno 111] Connection refused\n\nThe above exception was the direct cause of the following exception:\n\nTraceback (most recent call last):\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 486, in send\n    resp = conn.urlopen(\n           ^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/connectionpool.py\", line 845, in urlopen\n    retries = retries.increment(\n              ^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/urllib3/util/retry.py\", line 517, in increment\n    raise MaxRetryError(_pool, url, reason) from reason  # type: ignore[arg-type]\n    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\nurllib3.exceptions.MaxRetryError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6540>: Failed to establish a new connection: [Errno 111] Connection refused'))\n\nDuring handling of the above exception, another exception occurred:\n\nTraceback (most recent call last):\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 545, in check_api_auth\n    r, retry_meta = _maybe_retry_401(\"GET\", f\"{BASE_URL}/api/v1/tasks?status=done&limit=500\", sess)\n                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 429, in _maybe_retry_401\n    r = _do(sess)\n        ^^^^^^^^^\n  File \"/home/node/.openclaw/workspace/tools/cc/regression_tests.py\", line 426, in _do\n    return s.get(url, timeout=TIMEOUT_S)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 602, in get\n    return self.request(\"GET\", url, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 589, in request\n    resp = self.send(prep, **send_kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/sessions.py\", line 703, in send\n    r = adapter.send(request, **kwargs)\n        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/lib/python3/dist-packages/requests/adapters.py\", line 519, in send\n    raise ConnectionError(e, request=request)\nrequests.exceptions.ConnectionError: HTTPConnectionPool(host='127.0.0.1', port=8000): Max retries exceeded with url: /api/v1/tasks?status=done&limit=500 (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x795e0c9a6540>: Failed to establish a new connection: [Errno 111] Connection refused'))\n"
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-815: BUG: api: tasks statusDisplay normalized (done → ✅ Done) — mismatched=2

Automated CC regression test failure.

Timestamp: 2026-02-06T01:38:51Z
Base URL: http://127.0.0.1:8000

Test: api: tasks statusDisplay normalized (done → ✅ Done)
Failure: mismatched=2

Details:
{
  "name": "api: tasks statusDisplay normalized (done → ✅ Done)",
  "detail": "mismatched=2",
  "meta": {
    "sample": [
      {
        "id": "T-610",
        "statusDisplay": null
      },
      {
        "id": "T-564",
        "statusDisplay": "✅ Complete"
      }
    ]
  }
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-08

---

#### T-816: BUG: api: GET /api/v1/roadmap returns JSON (list or {projects:[...]}) — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T02:04:17Z
Base URL: https://cc.fox.gr84x.com

Test: api: GET /api/v1/roadmap returns JSON (list or {projects:[...]})
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/roadmap returns JSON (list or {projects:[...]})",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-817: BUG: api: GET /api/v1/tasks returns JSON (supports {items:[...]} / {tasks:[...]}) — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T02:04:17Z
Base URL: https://cc.fox.gr84x.com

Test: api: GET /api/v1/tasks returns JSON (supports {items:[...]} / {tasks:[...]})
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/tasks returns JSON (supports {items:[...]} / {tasks:[...]})",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-818: BUG: api: GET /api/v1/activity returns JSON (supports {events:[...]}) — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T02:04:17Z
Base URL: https://cc.fox.gr84x.com

Test: api: GET /api/v1/activity returns JSON (supports {events:[...]})
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/activity returns JSON (supports {events:[...]})",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-819: BUG: api: GET /api/v1/activity/live returns JSON (supports {activeWorkers:[...]}) — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T02:04:17Z
Base URL: https://cc.fox.gr84x.com

Test: api: GET /api/v1/activity/live returns JSON (supports {activeWorkers:[...]})
Failure: status_code=401

Details:
{
  "name": "api: GET /api/v1/activity/live returns JSON (supports {activeWorkers:[...]})",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-820: BUG: api: GET /api/roadmap (legacy) returns JSON — status_code=401

Automated CC regression test failure.

Timestamp: 2026-02-06T02:04:17Z
Base URL: https://cc.fox.gr84x.com

Test: api: GET /api/roadmap (legacy) returns JSON
Failure: status_code=401

Details:
{
  "name": "api: GET /api/roadmap (legacy) returns JSON",
  "detail": "status_code=401",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-821: BUG: pages: auth GET /roadmap returns 200 — status_code=500

Automated CC regression test failure.

Timestamp: 2026-02-06T02:06:55Z
Base URL: https://cc.fox.gr84x.com

Test: pages: auth GET /roadmap returns 200
Failure: status_code=500

Details:
{
  "name": "pages: auth GET /roadmap returns 200",
  "detail": "status_code=500",
  "meta": {}
}

How to reproduce:
- Run: python3 tools/cc/regression_tests.py
- Inspect report in logs/cc-regression-YYYY-MM-DD.json
 | Bulk archived 2026-02-08

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 90min
- **Completed:** 2026-02-08

---

#### T-590: Fix BUG-012: Reduce/adjust navigation.js console warning

BUG-012 (Low; UX/Noise) — from CC bug audit.

- **Priority:** 40
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 48min

---

#### T-599: Fix BUG-021: Add cache headers for static resources

BUG-021 (Low; Performance) — from CC bug audit.

- **Priority:** 40
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-600: Fix BUG-022: Enable gzip compression for API responses

BUG-022 (Low; Performance) — from CC bug audit.

- **Priority:** 40
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-601: Fix BUG-023: Add global favicon

BUG-023 (Low; UX) — from CC bug audit.

- **Priority:** 40
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 48min

---

#### T-605: Fix BUG-027: Normalize status emoji usage (tasks vs projects)

BUG-027 (Low; UX polish) — from CC bug audit.

- **Priority:** 40
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 48min

---

#### T-606: Fix BUG-028: Add dark mode support

BUG-028 (Low; UX enhancement) — from CC bug audit.

- **Priority:** 40
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-607: Fix BUG-029: Document keyboard shortcuts (Ctrl+K/Ctrl+H)

BUG-029 (Low; UX documentation) — from CC bug audit. ✅ Fixed 2026-02-04: Created comprehensive keyboard shortcuts modal (?, Ctrl+K, Ctrl+H, Esc, arrows, Ctrl+S), added help button to topbar, visual hints on search box, documented all shortcuts across navigation, editor, modals, chat, search.

- **Priority:** 40
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 48min

---


### 🚫 CANCELLED (1)

#### T-604: Fix BUG-026: Add request ID tracking in logs

Project archived

- **Priority:** 60
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

