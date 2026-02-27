# Chess App — AI Coach

**Project ID:** MST-084  
**Status:** 🟢 active  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/chess-coach.git

Chess app with AI opponent and real-time coaching. AI analyzes player moves post-hoc: pros/cons, better alternatives, pattern recognition (openings, tactics, endgames).

---

## Tasks (37 total)


### ✅ DONE (37)

#### T-1577: Fix CI: lint errors and broken e2e selectors

Fixed lint errors, dead code, and E2E selectors. PR #31 merged.

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1548: Bug: AI opponent doesn't move first when playing black

Fixed in commit c63593a - maybeAIMove() now called on startup

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-18

---

#### T-1553: Bug: Visual artifacts when moving or switching pieces

Fixed :has() CSS selector causing repaint artifacts, replaced with .occupied class

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-18

---

#### T-1559: Redesign: Modern mobile-first UI, less AI slop

2026-02-18T11:47:16.389774Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T11:47:16.411573Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 70
- **Owner:** Fox
- **Category:** design
- **Estimated:** 180min
- **Completed:** 2026-02-18

---

#### T-1584: Rebase PR 29: Show top 3 moves (resolve conflicts)

Rebased and merged PR 29 - show top 3 moves

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1585: Rebase PR 30: Coach chat scroll (resolve conflicts)

Rebased and merged PR 30 - coach chat scroll

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1595: Fix piece movement during AI thinking

Enabled exploration dragging during AI thinking; removed thinking/loading UI lock; preserved turn-based move commit restrictions

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1594: Improve chess board visual style

Polished chessboard UI with premium colors/gradients, framed board, refined highlights, improved piece styling, and orientation-aware coordinates

- **Priority:** 65
- **Owner:** Fox
- **Category:** design
- **Estimated:** 45min
- **Completed:** 2026-02-18

---

#### T-1463: Create gr84x/chess-coach repository

Created gr84x/chess-coach (private), src/ + public/ structure, .gitignore, README, pushed to main.

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 15min
- **Completed:** 2026-02-12

---

#### T-1464: Chess app CI workflow

GitHub Actions CI: ESLint for JS, html-validate for HTML, test runner if tests exist. Status badge added to README.

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-12

---

#### T-1465: Chess app CD to chess.gr84x.com

GitHub Actions CD: triggers after CI passes, builds dist/, deploys via SSH/rsync. Needs DEPLOY_SSH_KEY, DEPLOY_HOST, DEPLOY_USER secrets.

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 25min
- **Completed:** 2026-02-12

---

#### T-1466: DNS: chess.gr84x.com

Caddy configured, /var/www/chess.gr84x.com/ created, placeholder deployed. DNS record needed in Cloudflare: A chess → 167.172.22.186

- **Priority:** 60
- **Owner:** Fox
- **Category:** operations
- **Estimated:** 15min
- **Completed:** 2026-02-12

---

#### T-1551: UX: Improve opponent turn waiting experience

2026-02-18T10:34:38.712812Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5

- **Priority:** 60
- **Owner:** Fox
- **Category:** design
- **Estimated:** 45min
- **Completed:** 2026-02-18

---

#### T-1555: Drag-and-drop pieces with move highlighting

2026-02-18T12:15:28.712191Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T12:15:28.737726Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c70ac-9379-7262-9e97-6b9f75d4a758
2026-02-18T12:15:28.759756Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c70a9-6ebf-77c3-869f-532dd6f8f720
2026-02-18T12:15:28.783840Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-18

---

#### T-1558: Coach chat: Scrollable message history

2026-02-18T12:19:58.929134Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T12:19:58.943603Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c70ac-9379-7262-9e97-6b9f75d4a758
2026-02-18T12:19:58.956847Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c70a9-6ebf-77c3-869f-532dd6f8f720
2026-02-18T12:19:58.983728Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-18

---

#### T-1561: Opening summaries: History and midgame guidance

When opening is detected (toast already exists), show expanded info: summary of the opening, historical context, and considerations for transitioning to midgame. Pre-generate all content at dev time — no runtime LLM. Static data for common openings.

- **Priority:** 60
- **Owner:** Fox
- **Category:** content
- **Estimated:** 120min
- **Completed:** 2026-02-18

---

#### T-1593: Fix GitHub Actions SSH deploy to great-fox

2026-02-18T14:47:28.798429Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T14:47:28.821910Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 60
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1596: Make coach chat taller on wide screens

Increased AI coach panel max-height on wide desktop via responsive CSS override

- **Priority:** 60
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-18

---

#### T-1597: Update footer to 'a gr84x experiment'

2026-02-18T14:52:28.023125Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T14:52:28.044525Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 55
- **Owner:** Fox
- **Category:** design
- **Estimated:** 15min
- **Completed:** 2026-02-18

---

#### T-1057: Chess board UI (HTML/CSS/JS) with drag-drop pieces

Board UI complete: drag-drop, flip, last-move highlight, responsive

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-1058: Game state engine (legal moves, check/checkmate, castling, en passant)

Fixed loading bug: 1) base URL injection for path resolution, 2) chess.js-compatible API wrapper on engine.js. Full game state: legal moves, check/mate/stalemate, castling, en passant, promotion, SAN generation.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-12

---

#### T-1059: AI opponent — integrate Stockfish.js or similar

Stockfish WASM + Web Worker, chess.js for validation, Play vs AI toggle

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-1060: Difficulty levels (beginner to grandmaster)

Difficulty dropdown + localStorage persistence + basic AI turn system

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min
- **Completed:** 2026-02-08

---

#### T-1061: AI Coach — post-move analysis (pros/cons, better alternatives)

Post-move analysis: pros/cons lists, move score 0-100 from Stockfish CPL, better alternatives with eval delta.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min
- **Completed:** 2026-02-12

---

#### T-1062: Opening recognition + naming (Sicilian, Queen's Gambit, etc.)

Opening book with ECO codes, name display, win rate stats

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-1063: Tactical pattern detection (forks, pins, skewers, discovered attacks)

tactics.py module: forks, pins (absolute/relative), skewers, discovered attacks, double attacks, back rank threats. Integrated into observations. Tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-12

---

#### T-1064: Move history + notation (PGN export)

Move history panel with SAN notation, click-to-jump, PGN export dialog with copy to clipboard + download .pgn file.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min
- **Completed:** 2026-02-12

---

#### T-1065: Game replay with coach annotations

Game replay with coach annotations implemented.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min
- **Completed:** 2026-02-12

---

#### T-1066: Deploy to gr84x.com/demos/chess

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min
- **Completed:** 2026-02-09

---

#### T-1067: UX design pass — mobile-first layout, touch interactions, visual polish

Mobile-first redesign: bottom-sheet panels, 44px touch targets, AI thinking overlay, undo/redo + swipe navigation

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 240min
- **Completed:** 2026-02-08

---

#### T-1425: Complete UI/UX redesign — modern, mobile-first, visually polished chess interface

Current UI is broken/ugly on mobile (no board visible). Needs: proper responsive chess board, clean modern design, intuitive touch controls, visual feedback for moves/checks. Reference: chess.com, lichess mobile apps.

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 12min
- **Completed:** 2026-02-11

---

#### T-1552: Add row/column labels to chess grid (1-8, a-h)

Added grid labels (a-h, 1-8), respects board orientation

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-1554: Game history: Store and display past games

2026-02-18T11:29:15.630495Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T11:29:15.643819Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-18

---

#### T-1556: Show button: Display top 3 recommended moves

2026-02-18T13:21:38.248835Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T13:21:38.276583Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-18

---

#### T-1557: Brand AI opponent as Fox with profile icon

Added Fox avatar + branding for AI opponent

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 45min
- **Completed:** 2026-02-18

---

#### T-1560: Remove Best button from UI

Removed Best button, PR merged

- **Priority:** 40
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 15min
- **Completed:** 2026-02-18

---

#### T-1576: Add gr84x experience link to footer

2026-02-18T12:04:17.264194Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T12:04:17.276437Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 40
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 20min
- **Completed:** 2026-02-18

---

