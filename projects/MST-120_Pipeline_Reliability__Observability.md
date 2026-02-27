# Pipeline Reliability & Observability

**Project ID:** MST-120  
**Status:** 🟢 active  
**Category:** infrastructure  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/command-center

Implement state machine enforcement, zombie cleanup, and observability

---

## Tasks (8 total)


### ✅ DONE (8)

#### T-657430: Add FrozenProjectError and StateTransitionError exception classes

Create backend/exceptions.py with custom exception classes per STATE_MACHINE.md. Export from __init__.py.

- **Priority:** 100
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 15min
- **Completed:** 2026-02-19

---

#### T-657423: Implement validate_project_mutation pre-flight check

Implemented validate_project_mutation() with frozen project guards, wired into all task mutation entrypoints, added integration tests

- **Priority:** 95
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-657431: Implement zombie worker cleanup in heartbeat

Add cleanup_dead_workers() to HEARTBEAT.md. Check PID liveness for subprocess: workers. Mark tasks as failed if PID dead. Log to activity.jsonl.

- **Priority:** 95
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 45min
- **Completed:** 2026-02-19

---

#### T-657424: Create atomic task state transition functions

Implemented atomic state transitions module and tests

- **Priority:** 90
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min
- **Completed:** 2026-02-19

---

#### T-657432: Add structured activity logging to task state transitions

Log all task status changes to logs/activity.jsonl per OBSERVABILITY.md schema. Include task_created, task_started, task_completed, task_failed events with metadata.

- **Priority:** 90
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min
- **Completed:** 2026-02-19

---

#### T-657425: Add stuck task detection and auto-requeue to heartbeat

Implement requeue_stuck_tasks() per STATE_MACHINE.md. Find tasks running >2hr (configurable). Kill subprocess if needed. Reset to queued, increment retry_count. Add to HEARTBEAT.md.

- **Priority:** 85
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 45min
- **Completed:** 2026-02-19

---

#### T-657426: Build metrics collection script

Implemented metrics collection script, cleanup.py reusable zombie detection, updated HEARTBEAT.md and docs/OBSERVABILITY.md

- **Priority:** 80
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min
- **Completed:** 2026-02-19

---

#### T-657427: Implement alert checker with Discord notifications

Implemented alert checker and observability docs

- **Priority:** 75
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 45min
- **Completed:** 2026-02-19

---

