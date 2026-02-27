# Spatial Explorer — V1.0 Core

**Project ID:** MST-057  
**Status:** 🔵 in_progress  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/spatial-explorer.git

Implement the locked-in V1.0 Core (no AI) scope for Spatial Explorer: robust data loading (CSV/TSV, CosMx, Xenium), shareable URL state, exports, gating, scale bar, performance, refactor, and docs.

---

## Tasks (19 total)


### ✅ DONE (19)

#### T-650: Implement CSV/TSV data loading with drag-drop

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-651: Implement CosMx native format parser

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-652: Implement Xenium native format parser

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-653: Implement shareable URL state (zoom, pan, gene, selection)

Implemented shareable URL hash state for view transform (zoom/pan), selected gene, and selected cell. URL updates are debounced + use history.replaceState; URL state is validated/clamped on restore.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-06

---

#### T-654: Implement PNG export

PNG export hardened with canvas.toBlob fallback

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min
- **Completed:** 2026-02-08

---

#### T-655: Implement SVG export

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-656: Implement boolean gating UI (phenotype queries)

Boolean gating UI verified + test coverage added

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-657: Add scale bar with user-configurable µm/pixel

Scale bar with µm/pixel calibration implemented and documented in Spatial Explorer README

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min
- **Completed:** 2026-02-08

---

#### T-658: Refactor code into modules (data.js, render.js, ui.js)

Refactored into ES modules: app.js, data.js, render.js, ui.js, perf.js, scale_bar.js. All tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-659: Performance optimization for 10K+ cells

Spatial Explorer 10K+ cells optimized - WebGL2 + quadtree

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-660: Write README with data format documentation

README updated with data format docs + JSON schema

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-1564: Consolidate repo, CI/CD, badges

Consolidated all code into gr84x/spatial-explorer. Added CI/CD, badges, CONTRIBUTING.md, LICENSE.

- **Priority:** 1
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 2min
- **Completed:** 2026-02-18

---

#### T-1565: Modern UI redesign

Design spec for UI redesign. Goals: mobile-first, subtle animations, modern workflows, clean typography, professional feel. No AI slop. Output: design document with mockups/specs for implementation.

- **Priority:** 1
- **Owner:** Fox
- **Category:** design
- **Estimated:** 4min
- **Completed:** 2026-02-18

---

#### T-1566: Deploy to spatialexplorer.gr84x.com

Deploy static app to spatialexplorer.gr84x.com. Set up DNS in Cloudflare, configure hosting (Cloudflare Pages or DigitalOcean). SSL cert. Health check.

[auto-block] missing repo_url

- **Priority:** 1
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 1min
- **Completed:** 2026-02-18

---

#### T-1568: Modern UI redesign - Implementation

Implement the UI redesign based on T-1565 design spec. Mobile-first, subtle animations, clean typography, professional feel.

[auto-block] missing repo_url

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-18

---

#### T-1570: UI polish: simplified title + upload workflow

2026-02-19T00:19:05.359885Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T00:19:05.390091Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T00:19:05.412991Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T00:19:05.438011Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T00:19:05.459659Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T00:19:05.481481Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-19

---

#### T-1571: Add feedback form

2026-02-19T00:26:41.209528Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T00:26:41.232287Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T00:26:41.253973Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T00:26:41.275721Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T00:26:41.297554Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T00:26:41.319615Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-19

---

#### T-1572: Fix stretched/broken cell visualization

2026-02-19T00:01:20.217782Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T00:01:20.240696Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T00:01:20.262814Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T00:01:20.284941Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T00:01:20.307155Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T00:01:20.329193Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 1
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-19

---

#### T-1573: CI/CD auto-deploy on main merge

2026-02-19T00:09:24.986357Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-19T00:09:25.010036Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T00:09:25.032748Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T00:09:25.054865Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T00:09:25.077047Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c728f-d2de-75f1-a99b-558d4fe6e2fc
2026-02-19T00:09:25.099227Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 1
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 1min
- **Completed:** 2026-02-19

---

