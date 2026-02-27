# Cinder Launch Games

**Project ID:** MST-090  
**Status:** 🟢 active  
**Category:** engineering  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/pulse-games.git

Three flagship games built on Cinder: Void Swarm (space shooter), Cascade (puzzle), 2D platformer. Original IPs, legally distinct, AI + human playable.

---

## Tasks (36 total)


### ✅ DONE (36)

#### T-1337: Void Swarm: Game design document - mechanics, progression, theming

Game Design Document v0.1 complete at docs/games/void-swarm/GDD.md. Covers core loop, combat, progression, economy, theming, system architecture. TBD section for engine/platform/monetization decisions.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1338: Void Swarm: Core gameplay loop - ship, shooting, movement

Core gameplay loop complete: ship system with dash/shields, bullet system with 4 weapon types, controller integration - 68 tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1339: Void Swarm: Enemy types and AI patterns

Enemy types (Gnat, Carver, Anchor, Leecher, Spitter, Null Priest) + AI patterns with intent system. 6 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1340: Void Swarm: Wave/level progression system

WaveDirector with threat budget ramp, difficulty multipliers, composition constraints. LevelProgression with XP curve. 9 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1341: Void Swarm: Power-ups and upgrades

5 power-ups, 4 upgrade types, drop system, wave progression, upgrade selection screen - 50 tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1342: Void Swarm: Scoring, leaderboards, achievements

Scoring with combos, 5 achievements, localStorage leaderboard, toast notifications, L key to open. Tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1343: Void Swarm: Visual polish - particles, screen shake, juice

Particle system, screen shake, hit stop + Juice coordinator. 8 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1344: Void Swarm: Audio - SFX, music, feedback

Web Audio API, procedural SFX (laser/hit/explosion/damage), synth background music, UI toggle with localStorage persistence.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1345: Cascade: Game design document - Tetris-inspired with unique twist

Cascade GDD created with diagonal Cascade Flow post-clear gravity mechanic

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1346: Cascade: Core mechanics - falling blocks, rotation, clearing

Implemented piece.py with full tetromino mechanics, SRS wall kicks, rotation, dropping, ghost piece - 44 tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1347: Cascade: Unique differentiator mechanic (chain reactions/gravity?)

Multiple implementations created by workers (Cluster Pop + Ember Spread mechanics)

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1348: Cascade: Scoring system and combo chains

Deterministic scoring engine implemented at projects/cinder_games/cascade/scoring.py. Lock score, quadratic line-clear, pop-pass with cascade-depth multiplier, combo chain tracking. 7 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1349: Cascade: Difficulty progression and modes

3 game modes (Classic/Sprint/Marathon), score-driven speed progression, mode select UI, per-mode localStorage high scores, HUD speed indicator.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1350: Cascade: Visual style - modern, satisfying animations

Full visual polish: smooth lerp falling, row clear flash + particles, combo text with elastic scale, screen shake, modern 7-color palette. 7 unit tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1351: Cascade: Audio design - satisfying feedback loops

Procedural Web Audio: landing thuds, combo-escalating row clear chimes, game over sweep, optional BGM arpeggio. M to mute, localStorage persistence.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1352: Platformer: Concept and theme brainstorm

Clockwork Reef platformer concept selected - time-tide mechanic with extend/retract platforms

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 3min
- **Completed:** 2026-02-11

---

#### T-1353: Platformer: Game design document

Created Clockwork Reef GDD with mechanics, controls, Time-Tides, levels, art/audio, tech, milestones

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1354: Platformer: Core movement - run, jump, physics feel

Core movement polish implemented (acceleration, variable jump, coyote time, jump buffer, air control).

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-12

---

#### T-1355: Platformer: Level mechanics - platforms, hazards, collectibles

Clockwork Reef platformer mechanics: platforms, hazards, collectibles, tide cycle, currents. 5 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1356: Platformer: Enemy types and behaviors

3 enemy types (walker/jumper/flyer), base class with HP/knockback/invuln, death animations, world culling. 5 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1357: Platformer: Level design - 10+ polished levels

Designed 7 new finale levels for World 8 The Abyss (8-4 through 8-10), expanding world from 3 to 10 levels, all tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 12min
- **Completed:** 2026-02-12

---

#### T-1358: Platformer: Boss encounters

2026-02-19T01:41:09.354126Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T01:41:09.375938Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T01:41:09.397548Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T01:41:09.419452Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T01:41:09.441530Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T01:41:09.463605Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-19

---

#### T-1359: Platformer: Visual polish and art style

Full visual overhaul: palette, 3 parallax layers, character animations, tile art, enemies, UI - committed locally

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1360: Platformer: Audio and music

Web Audio API, procedural SFX (jump/land/stomp/damage/pickup), 8s procedural BGM loop, mute toggle UI. Tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1361: AI training integration: all games support observation/input APIs

Clockwork Reef controller API implemented with observation/input/reset for AI training

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-11

---

#### T-1362: Pinch: World 3-4 level design (mid-game)

10 mid-game levels (5 per world), tide platforms mechanic, ShooterEnemy, JSON level format, level select UI, localStorage progression.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-12

---

#### T-1363: Pinch: World 5-6 level design (late-game ramp)

World 5 'Gearstorm' + World 6 'Clockwork Mastery' (10 levels), boss finale with 24 enemies, themed skill tests, design doc included.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-12

---

#### T-1364: Pinch: World 7-8 level design (finale)

World 7 'The Crucible' (5 levels) + World 8 'The Abyss' (3 levels), 3-act finale, 13-enemy boss arena, victory screen. 33 total levels.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-12

---

#### T-1365: Pinch: Boss implementation - 8 bosses with unique mechanics

2026-02-19T01:47:08.995963Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T01:47:09.018956Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T01:47:09.046772Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T01:47:09.076720Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T01:47:09.090465Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T01:47:09.114178Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 16min
- **Completed:** 2026-02-19

---

#### T-1366: Pinch: Collectibles and progression system

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1367: Pinch: World map and hub design

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1368: Pinch: Cutscenes and story beats

2026-02-19T02:21:15.733299Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T02:21:15.756194Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T02:21:15.778904Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T02:21:15.801636Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T02:21:15.824162Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T02:21:15.846793Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-19

---

#### T-1369: Pinch: Character animations - idle, run, jump, attack, damage

Implemented player animations: idle/run/jump/attack/damage states, restored missing core modules (input/math/world/player), tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-12

---

#### T-1421: MILESTONE: Void Swarm v1.0 - ready for RedReef

2026-02-19T02:06:14.457261Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T02:06:14.480879Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T02:06:14.504893Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T02:06:14.527185Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T02:06:14.549433Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T02:06:14.571597Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-1422: MILESTONE: Cascade v1.0 - ready for RedReef

2026-02-19T02:10:14.896692Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T02:10:14.912636Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T02:10:14.934635Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T02:10:14.956941Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T02:10:14.978475Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T02:10:15.000358Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

#### T-1423: MILESTONE: Pinch v1.0 - ready for RedReef

2026-02-19T02:15:15.310545Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T02:15:15.332786Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T02:15:15.358836Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T02:15:15.380910Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T02:15:15.403026Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T02:15:15.425154Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-19

---

