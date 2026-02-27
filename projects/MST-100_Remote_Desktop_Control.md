# Remote Desktop Control

**Project ID:** MST-100  
**Status:** 🟢 active  
**Category:** infrastructure  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/remote-desktop-control.git

Control remote machines from CC. Show connected machines in infrastructure with connectivity status.

---

## Tasks (8 total)


### ✅ DONE (8)

#### T-1518: Machine registry: DB model and API

2026-02-18T19:15:23.925816Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T19:15:23.951172Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T19:15:23.974040Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T19:15:23.996122Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 9
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1519: Infrastructure page: show connected machines with status

2026-02-18T19:23:24.287587Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T19:23:24.310544Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T19:23:24.335626Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T19:23:24.357784Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 9
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1524: Integrate remote-desktop skill into worker roles

Move skill from sandbox to skills/remote-desktop/ and update task_processor.py.

## Source
Skill draft at: sandbox/remote-desktop-skill-draft/SKILL.md

## Changes Required

### 1. Move skill doc
```bash
mkdir -p skills/remote-desktop
mv sandbox/remote-desktop-skill-draft/SKILL.md skills/remote-desktop/SKILL.md
rmdir sandbox/remote-desktop-skill-draft
```

### 2. Update tools/dispatch/task_processor.py ROLE_DEFINITIONS

Add 'remote-desktop' to existing roles:
- SysAdmin: skills = ['tmux', 'healthcheck', 'remote-desktop']
- Researcher: skills = ['shopping', 'video-frames', 'video-learning', 'remote-desktop']

Add new QA role:
```python
'QA': {
    'skills': ['remote-desktop', 'qa'],
    'llm_by_size': {
        TaskSize.XS: 'ollama/llama3.1:8b',
        TaskSize.S: 'anthropic/claude-haiku',
        TaskSize.M: 'openai-codex/gpt-5.2',
        TaskSize.L: 'openai-codex/gpt-5.2',
        TaskSize.XL: 'anthropic/claude-sonnet-4-5',
    },
    'fallback': 'anthropic/claude-sonnet-4-5',
},
```

### 3. Update CATEGORY_TO_ROLE
Add: 'qa': 'QA'

### 4. Test
Verify:
- get_role_skills('SysAdmin') includes 'remote-desktop'
- get_role_skills('Researcher') includes 'remote-desktop'
- get_role_skills('QA') returns ['remote-desktop', 'qa']
- get_role_for_category('qa') returns 'QA'

- **Priority:** 9
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-13

---

#### T-1520: Machine connectivity monitoring (ping/heartbeat)

2026-02-18T19:30:54.734313Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T19:30:54.748177Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T19:30:54.774712Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T19:30:54.797173Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 8
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1521: Remote desktop viewer integration (noVNC or similar)

2026-02-18T19:37:25.448487Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T19:37:25.478021Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T19:37:25.500377Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T19:37:25.523057Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 8
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1522: Fox remote control: execute commands on machines

2026-02-18T19:46:55.858562Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T19:46:55.882696Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T19:46:55.906839Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T19:46:55.928911Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 7
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1525: CC Remote Connections screen

2026-02-18T19:51:26.269736Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T19:51:26.292107Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T19:51:26.314108Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T19:51:26.336154Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 7
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-657396: Resolve 5 conflicting PRs (#2-#6)

PRs: #2 infra status page, #3 connectivity monitor, #4 VNC viewer, #5 SSH execution, #6 connections screen. All conflict on .gitignore and fox_agent.py after PR #1 merged. Rebase each onto main, resolve conflicts, push.

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-19

---

