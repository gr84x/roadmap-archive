# Cinder Game Engine

**Project ID:** MST-089  
**Status:** 🟢 active  
**Category:** engineering  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/cinder-engine.git

World-class 2D game engine. C++ core, Rust tooling, Box2D physics. Targets Windows, Linux, Switch 1/2. AI-agent ready with observation/input APIs. Dual scripting: Rust (rhai) + Lua.

---

## Tasks (26 total)


### ✅ DONE (26)

#### T-1314: Project scaffolding: CMake + Cargo workspace, directory structure, CI/CD

Created CMake + Cargo workspace scaffold with CI/CD pipeline

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-11

---

#### T-1315: Core architecture design doc: ECS vs OOP, module boundaries, memory model

Core architecture design doc created (ECS + hybrid approach)

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1316: Window abstraction layer: SDL2 wrapper with platform-specific backends

SDL2 window wrapper + headless null backend, IWindow interface with native handle support

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-11

---

#### T-1317: Input system: keyboard, mouse, gamepad + programmatic injection for AI

C++ input system with keyboard, mouse, gamepad + programmatic injection API for AI agents.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1318: 2D renderer foundation: OpenGL 3.3 core, basic quad/sprite rendering

OpenGL 3.3 core, GLFW, sprite batch renderer, stb_image textures, Camera2D, custom GL loader. CMake FetchContent for deps.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 12min
- **Completed:** 2026-02-12

---

#### T-1319: Sprite batching + texture atlas system for performance

Added TextureAtlasBuilder with shelf packer, TextureRegion API, SpriteBatch draw overload for regions. All tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1320: Audio system: miniaudio integration, sound effects + music

2026-02-18T17:14:28.146465Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T17:14:28.168169Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T17:14:28.190965Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T17:14:28.213140Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-18

---

#### T-1321: Box2D physics integration with debug rendering

Box2D v2.4.1 via FetchContent, PhysicsWorld wrapper, body/fixture helpers, b2Draw debug renderer, contact visualization, physics_demo executable.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1322: Asset manager: async loading, caching, hot-reload for dev

2026-02-18T17:22:03.968149Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T17:22:03.985489Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T17:22:04.008477Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T17:22:04.023997Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-18

---

#### T-1323: ECS implementation using entt library

EnTT ECS wrapper with World class, vendored header, tests passing with g++

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-11

---

#### T-1324: Scene/state management: transitions, loading screens

Scene management files created but worker timed out before commit - async_loader, loading_scene, scene_transition exist

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1325: Debug UI with Dear ImGui integration

2026-02-18T17:45:10.489841Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T17:45:10.504021Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T17:45:10.517670Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T17:45:10.541499Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-18

---

#### T-1326: Rhai scripting: embed Rust scripting for game logic

2026-02-18T17:47:11.270144Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T17:47:11.293931Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T17:47:11.316303Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T17:47:11.338299Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-18

---

#### T-1327: Lua scripting: sol2/sol3 integration as alternative

2026-02-18T17:55:42.882986Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T17:55:42.905963Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T17:55:42.928399Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T17:55:42.950239Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-18

---

#### T-1328: Animation system: sprite sheets, skeletal 2D

Header-only C++ animation runtime: SpriteSheet/SpriteAnimator (loop/once/pingpong), Skeleton2D with keyframed tracks, all tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1329: Tilemap system: loading, rendering, collision

Tiled JSON loader, SpriteBatch renderer with frustum culling, collision detection. 4 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1330: State observation API: serialize game state for AI agents

Rust state observation API with Observe trait, JSON serialization, deterministic BTreeMap ordering.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1331: Programmatic input injection: frame-perfect AI control

AI training API added: read_observation/send_input/reset aliases for JS + Python controllers

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1332: Deterministic frame stepping: reproducible simulations

FixedTimestepRunner, PCG32 seeded RNG, snapshot writer/reader, input recorder/playback, CTest determinism tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1333: Replay/recording system: save and playback inputs

Replay system: file-based input recording/playback, replay header/versioning, verification.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1334: Linux port validation and testing

Linux build validated GCC 13.3, docs/linux_build.md with distro deps, tools/linux_validate.sh with Xvfb, GitHub Actions CI workflow.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1335: Switch devkit research: SDK requirements, certification

2026-02-18T18:48:21.179036Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T18:48:21.201068Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T18:48:21.223800Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T18:48:21.245928Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-18

---

#### T-1336: Switch port implementation (requires devkit)

2026-02-18T19:01:22.349703Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T19:01:22.364210Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T19:01:22.386988Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T19:01:22.411239Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-18

---

#### T-1420: MILESTONE: Cinder Engine v1.0 - core systems complete

2026-02-18T15:54:28.209707Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T15:54:28.224756Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T15:54:28.258186Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1430: Deep research: Console game design principles

Research console game design patterns, constraints, best practices. Cover input design, performance budgets, certification requirements, console-specific UX patterns.

- **Priority:** 50
- **Owner:** Fox
- **Category:** research
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-1431: Deep research: Game console hardware — modern mobile SoCs

Research modern mobile SoCs and their application to portable game console hardware. Cover ARM architectures, GPU capabilities, power efficiency, thermal constraints.

- **Priority:** 50
- **Owner:** Fox
- **Category:** research
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

