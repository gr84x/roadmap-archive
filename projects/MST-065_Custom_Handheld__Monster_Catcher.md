# Custom Handheld — Monster Catcher

**Project ID:** MST-065  
**Status:** 🟢 active  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/monster-catcher

Custom handheld gaming device with original monster catcher game.
Intentionally AI-free — contrarian retro play. No AI, no cloud, no always-online.
Offline monster catching + local wireless trading with friends.
Dedicated hardware: ESP32/RP2040/Pi-based, custom PCB, screen, buttons, battery.
Trade mechanic via device (IR/BLE local exchange).

---

## Tasks (29 total)


### ⏳ QUEUED (12)

#### T-1432: Web prototype: Tile-based overworld + movement

Create simple tile grid overworld with arrow key movement, collision, and grass tiles that trigger encounters.

- **Priority:** 50
- **Owner:** Nick
- **Category:** engineering
- **Estimated:** 120min

---

#### T-1433: Web prototype: Random encounter system

Walking in grass has chance to trigger encounter. Transition to encounter screen, return to overworld on result.

- **Priority:** 50
- **Owner:** Nick
- **Category:** engineering
- **Estimated:** 60min

---

#### T-1434: Web prototype: Monster data + party system

Define monster schema (id, name, type, stats, sprite). Player party array. Wild monster pools by area.

- **Priority:** 50
- **Owner:** Nick
- **Category:** engineering
- **Estimated:** 90min

---

#### T-1435: Web prototype: Collection/party screen

View caught monsters, see stats, reorder party. Accessible from overworld pause menu.

- **Priority:** 50
- **Owner:** Nick
- **Category:** engineering
- **Estimated:** 90min

---

#### T-1436: Web prototype: Connect rhythm catch mechanic

When encounter ends in CATCH phase, use rhythm prototype as the catch mini-game. Success adds to party.

- **Priority:** 50
- **Owner:** Nick
- **Category:** engineering
- **Estimated:** 60min

---

#### T-1437: Web prototype: localStorage save/load

Persist party, position, seen/caught dex, playtime. Auto-save on key events.

- **Priority:** 50
- **Owner:** Nick
- **Category:** engineering
- **Estimated:** 60min

---

#### T-1438: Web prototype: Time-of-day cycle

Track elapsed playtime or real clock. Different encounters dawn/day/dusk/night. Visual tint changes.

- **Priority:** 50
- **Owner:** Nick
- **Category:** engineering
- **Estimated:** 90min

---

#### T-1439: Web prototype: Monster sprites (8 initial)

Create or source 8 pixel art monster sprites. Different types/elements.

- **Priority:** 50
- **Owner:** Nick
- **Category:** design
- **Estimated:** 120min

---

#### T-1440: Web prototype: Sound effects + music

Add encounter music loop, catch jingle, menu sounds. Use Web Audio or embed MP3s.

- **Priority:** 50
- **Owner:** Nick
- **Category:** design
- **Estimated:** 90min

---

#### T-856: Order dev kit / prototype components

Blocked until BOM finalized

- **Priority:** 50
- **Owner:** Nick
- **Category:** N/A
- **Estimated:** 180min

---

#### T-857: Build hardware prototype v1 (breadboard/devkit)

Requires ordered components

- **Priority:** 50
- **Owner:** Nick
- **Category:** N/A
- **Estimated:** 240min

---

#### T-860: Design monster sprites (8–16 initial monsters)

Initial monster set

- **Priority:** 50
- **Owner:** Nick
- **Category:** N/A
- **Estimated:** 180min

---


### ✅ DONE (17)

#### T-657345: [SYSADMIN] Repo setup: Custom Handheld — Monster Catcher

False failure resolved by resolve-T-657345 worker. Repo https://github.com/gr84x/monster-catcher exists and is properly configured. PRJ-065 already has correct repo_url in database. Repo contains fully functional Monster Catcher project (game engine, SDL2/terminal/ESP32 ports, build scripts, docs). Worker failed to write completion.json but work was already complete.

- **Priority:** 1000
- **Owner:** Fox
- **Category:** infrastructure
- **Completed:** 2026-02-24

---

#### T-1443: Combat Phase 3: Grid-based positioning + aimable attacks

Grid combat complete - 3x3 grids, terrain tiles, aimable attacks, single screen

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 300min
- **Completed:** 2026-02-11

---

#### T-1444: Combat: Full momentum system - gains + spend actions

Full momentum system: 6 gain sources, 3 spend actions (Surge/Interrupt/Parry), visual states, enemy AI

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-1445: Combat: Species-specific momentum abilities + full meter spend

Species momentum abilities complete: doubled gains, full meter spend, 6 unique abilities, boost toggle UI, enemy AI

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min
- **Completed:** 2026-02-11

---

#### T-1448: Demo: Overworld map + movement + encounter flow

Overworld complete: 12x8 map, WASD/tap/swipe movement, 15% encounters on grass, combat integration, party system, localStorage save

- **Priority:** 95
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 300min
- **Completed:** 2026-02-11

---

#### T-1442: Combat Phase 2: Positions, catching, status, momentum, 2v2

Phase 2 complete: positions, catching, status, terrain, momentum, 2v2, mobile gestures

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min
- **Completed:** 2026-02-11

---

#### T-1446: Combat AI: Type awareness, target priority, positioning

Combat AI now picks type-advantaged moves, prioritizes KO finishers, and uses Eclipse strategically

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-1447: Combat: Status effects (burn/poison/chill) with tick damage

Burn/Poison/Chill status effects with stacking, tick damage, speed debuffs, freeze chance, visual HUD indicators, terrain-based cleansing

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 150min
- **Completed:** 2026-02-11

---

#### T-1441: Web prototype: Turn-based combat system

Combat prototype delivered - 6 monsters, 10 types, damage formula, HP animations, mobile-responsive

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min
- **Completed:** 2026-02-11

---

#### T-853: Research handheld hardware platforms (ESP32/RP2040/Pi)

Completed as part of Monster Catcher handheld game development.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-21

---

#### T-854: Write game concept doc

Completed as part of Monster Catcher handheld game development.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-21

---

#### T-855: BOM + form factor

Completed as part of Monster Catcher handheld game development.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-21

---

#### T-858: Set up software dev environment

Completed as part of Monster Catcher handheld game development.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-21

---

#### T-859: Game loop + sprites pipeline

Completed as part of Monster Catcher handheld game development.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-21

---

#### T-861: Implement catching mechanic

Completed as part of Monster Catcher handheld game development.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-21

---

#### T-862: Implement battle system

Completed as part of Monster Catcher handheld game development.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-21

---

#### T-863: Implement local wireless trading (IR/BLE monster exchange)

Completed as part of Monster Catcher handheld game development.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-21

---

