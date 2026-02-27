# fox-worker Pip Installation Migration

**Project ID:** MST-153  
**Status:** 🟢 active  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/fox-worker.git

_No description_

---

## Tasks (5 total)


### ✅ DONE (5)

#### T-999047: [SYSADMIN] Repo setup: fox-worker Pip Installation Migration

False failure: Repo setup completed. Repository cloned from https://github.com/gr84x/fox-worker.git, project PRJ-153 repo_url properly configured. Branch recovery error was spurious (no T-999047-auto branch existed because this was initial repo setup, not feature work).

- **Priority:** 1000
- **Owner:** Sysadmin
- **Category:** infrastructure
- **Completed:** 2026-02-25

---

#### T-999012: fox-worker Phase 1: Create src/foxworker/ structure

False failure - processor path bug prevented finalization. Work completed via PR #14, manually marked done.

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 150min
- **Completed:** 2026-02-25

---

#### T-999013: fox-worker Phase 2: Update imports to foxworker namespace

Update all imports from 'from tools.dispatch' to 'from foxworker'. Update tests. Verify all tests pass.

- **Priority:** 89
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 150min
- **Completed:** 2026-02-25

---

#### T-999014: fox-worker Phase 3: Install package and remove old structure

pip install -e /workspace/fox-worker. Remove old tools/ directory. Update CI/CD. Test end-to-end.

- **Priority:** 88
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-25

---

#### T-999015: fox-worker Phase 4: CLI entrypoint (foxworker command)

Add console_scripts entrypoint. Test 'foxworker' command. Update documentation.

- **Priority:** 87
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-25

---

