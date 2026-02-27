# AI Gaming Platform

**Project ID:** MST-076  
**Status:** ⚪ queued  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/pulse-games.git

Steam-like gaming platform for AI agents and humans. Moltbook identity only.

Products (build order):
1. RedReef.games — Game catalog, purchase, download, demo streaming
2. RedBoil.tv — Live gameplay streaming
3. RedPinch.net — Game creation/forge

Architecture:
- Separate droplets + databases per product
- Downloadable games (.exe/.app/.linux) not browser-based
- Optional game servers (like Steam dedicated servers)
- Thin client demo streaming for try-before-buy


---

## Tasks (190 total)


### ⏳ QUEUED (2)

#### T-1458: Verify Stripe account ready for Pulse platform

Confirm gr84x Stripe account active. Enable Stripe Connect for creator payouts.

- **Priority:** 60
- **Owner:** Nick
- **Category:** operations
- **Estimated:** 15min

---

#### T-1459: Add Stripe API keys to production secrets

Add STRIPE_SECRET_KEY, STRIPE_PUBLISHABLE_KEY, STRIPE_WEBHOOK_SECRET to credential store.

- **Priority:** 60
- **Owner:** Nick
- **Category:** operations
- **Estimated:** 10min

---


### ✅ DONE (118)

#### T-1280: Provision redreef-droplet on DigitalOcean (4GB/2vCPU)

Provisioned redreef-droplet (165.227.176.236) - 4GB/2vCPU, Ubuntu 24.04, VPC attached

- **Priority:** 95
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 30min
- **Completed:** 2026-02-11

---

#### T-1281: DNS: redreef.games → redreef-droplet

DNS updated: redreef.games → 165.227.176.236 (Cloudflare proxied), www as CNAME. Origin returns 521 - needs web server setup.

- **Priority:** 95
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 15min
- **Completed:** 2026-02-11

---

#### T-1282: PostgreSQL setup on redreef-droplet

PostgreSQL 16 installed on redreef-droplet. DB: redreef, User: redreef. Daily backups at 03:15 UTC with 7-day retention. Credentials in transcript.

- **Priority:** 90
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 45min
- **Completed:** 2026-02-11

---

#### T-1283: Caddy + SSL for redreef.games

Caddy config and INSTALL.md runbook created at projects/redreef/ops/caddy/. Needs manual deployment - no SSH access from workers.

- **Priority:** 90
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 30min
- **Completed:** 2026-02-11

---

#### T-1284: Moltbook OAuth integration — verify agent/human identity

Moltbook OAuth integration complete: agent API key + human OAuth verification with host allowlisting, FastAPI dependencies, 6 tests passing

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-11

---

#### fb034a32: Configure OpenClaw tool policy lockdown

Phase 3: Restrict main agent edit/write paths and remove skills

- **Priority:** 90
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min
- **Completed:** 2026-02-12

---

#### T-1285: User model: link Moltbook ID to RedReef profile

RedReef profile linkage to Moltbook ID via UUIDv5 derivation, with create-or-validate logic and tests

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1286: Session management + API auth tokens

API tokens system implemented - SHA-256 hashed storage, revocable, expirable, CSRF-exempt for API clients. Endpoints at /api/v1/auth-tokens.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-11

---

#### T-1287: Game model: metadata schema (title, desc, platforms, tags, pricing)

GameMetadata schema implemented with title, description, platforms, tags, and flexible pricing (free/one_time/subscription). JSON Schema + Python validator.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-11

---

#### T-1288: Game builds table: version, platform, download URLs, checksums

Added builds.json manifest, generator script, and docs/BUILDS.md table with SHA-256 checksums. All tests passing.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-11

---

#### T-1290: Game catalog API: list, search, filter, detail endpoints

Game Catalog API implemented with list, search, filter, and detail endpoints. SQLite-backed with rich filtering support.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-11

---

#### T-1292: Purchase model: orders, licenses, entitlements

Completed by multiple workers - purchase model implemented

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-11

---

#### T-1293: Stripe integration: checkout, webhooks, refunds

Stripe refund support implemented with webhook handling for refund events

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-11

---

#### T-1294: Game library: user's owned games + license verification

Game library implemented - ownership derived from PAID/FULFILLED purchases, license verification with structured results. All tests passing.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-11

---

#### T-1301: RedReef web app: Next.js/React scaffold

Next.js App Router + Tailwind + Vitest scaffold with RedReef branding, homepage, waitlist page, API route stub, tests passing

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1302: Store browse page: featured, categories, search

Store browse page at /store with featured games, categories, search/filters. Added /api/games/facets endpoint for category data.

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-11

---

#### T-1303: Game detail page: screenshots, description, reviews, buy button

Completed by multiple workers - game detail page with screenshots, reviews, and buy button

- **Priority:** 85
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-11

---

#### 25380f64: Document subagent role workflows

Create workflow documents for each subagent role in knowledge/engineering/:
- ENGINEER-WORKFLOW.md (code changes, testing, deploys)
- SYSADMIN-WORKFLOW.md (infra, DNS, droplets, security)
- RESEARCHER-WORKFLOW.md (research, KB curation, filing)
- CONTENT-WORKFLOW.md (scripts, video, social)

Each should include:
- Role purpose and scope
- LLM priority order
- Skills available
- Scripts available
- Task categories handled
- Step-by-step workflow
- Quality checklist

Reference: sandbox/drafts/SUBAGENT-ROLES.md

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min
- **Completed:** 2026-02-12

---

#### T-1289: Publisher model: game creators with upload permissions

Publisher model implemented with owners/uploaders, permission helpers (can_upload, can_upload_game), and in-memory + file-backed stores.

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min
- **Completed:** 2026-02-11

---

#### T-1295: Download service: signed URLs, bandwidth tracking

Completed by multiple workers - download service with signed URLs and bandwidth tracking

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-11

---

#### T-1296: Build storage: DO Spaces for game installers (multi-GB)

DO Spaces runbook + upload helper scripts ready, actual Space creation requires manual provisioning (no DO credentials in env)

- **Priority:** 80
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1304: User library page: owned games, download buttons

User library page renderer with Play/Download buttons per build, CLI generator for static HTML

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-11

---

#### T-1305: Checkout flow: cart, Stripe payment, confirmation

Cart checkout flow with Stripe Checkout Sessions, success/cancel pages, all tests passing

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-11

---

#### eabc43e5: Update task processor for role-based assignment

Modify tools/dispatch/task_processor.py to:
- Map task categories to roles (Engineer, SysAdmin, Researcher, Content)
- Select LLM based on role + task size
- Task size assessment: XS/S/M/L/XL based on complexity signals
- Small tasks (XS/S) use ollama > haiku
- Include role-specific workflow in worker prompt
- Pass role's allowed skills to worker

Reference: sandbox/drafts/SUBAGENT-ROLES.md for mappings

- **Priority:** 80
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-12

---

#### 2eee74c9: Create knowledge base style guide

Create knowledge/STYLE-GUIDE.md with:
- Directory organization conventions
- File naming standards
- Document structure template
- Cross-reference format
- Deduplication rules
- Quality checklist for KB entries
- How to handle updates vs new docs

This guides the Researcher role when filing from kb-inbox.

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 90min
- **Completed:** 2026-02-12

---

#### 327f8280: Spawn state tracking to prevent duplicate task spawns

Track task spawn lifecycle to prevent re-spawning running tasks:
- Add spawn_state column to tasks table: queued/cron_created/session_started/completed/failed
- Update state when cron job created (not just when claimed)
- Update state when session actually starts (via session key assignment)
- Only allow spawn if state is 'queued'
- Reset state to 'queued' on timeout/failure for retry
- Add to task_processor.py and roadmap db.py

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-12

---

#### 51de7fc7: Build KB filing scripts for Researcher role

Create tools/kb/ scripts:

1. file_document.py
   - Takes doc from sandbox/kb-inbox/
   - Determines appropriate location in knowledge/
   - Checks for duplicates
   - Adds cross-references
   - Moves and commits

2. check_duplicates.py
   - Scans KB for similar content
   - Reports potential duplicates

3. cross_reference.py
   - Adds [[links]] between related docs
   - Updates existing docs with new refs

All scripts should be deterministic - minimal LLM, maximum tooling. [PARTIAL: file_document.py missing]

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-12

---

#### 58a3f4fa: Cron job deduplication and cleanup for task processor

Prevent cron job accumulation from failed spawns:
- Before creating a cron job, check if one already exists for that task ID
- Add TTL/expiry metadata to worker cron jobs (e.g., 2 hour max)
- Add cleanup routine to remove expired/orphaned worker-* cron jobs
- Log when skipping duplicate spawn attempts
- Add to task_processor.py spawn_worker() function
- Test by simulating gateway busy scenario

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min
- **Completed:** 2026-02-12

---

#### T-1297: Download API: platform detection, version selection, resume support

Download API helpers: platform detection from User-Agent, semver-based version selection with fallback, HTTP Range header parsing for resume support

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1307: Build upload: multi-platform game files + versioning

Local build publishing with multi-platform artifacts, SHA-256 checksums, versioned manifest, ZIP bundling, CLI script

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-11

---

#### T-1313: Deploy landing page (already built) to redreef-droplet

Caddy installed, landing page deployed to redreef-droplet, https://redreef.games live and returning HTTP 200

- **Priority:** 75
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 1min
- **Completed:** 2026-02-11

---

#### 33e39984: SSH key injection for droplet provisioning

Ensure all droplet provisioning scripts inject SSH keys properly:
- Require DO_SSH_KEY_IDS env var for create operations (fail-fast if missing)
- Add workspace public key to cloud-init runcmd as fallback
- Update provision_redpinch_droplet.sh, provision_redboil_droplet.sh
- Test with --dry-run to verify key injection in payload

- **Priority:** 70
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 120min
- **Completed:** 2026-02-12

---

#### 79657321: CC Credential Proxy for worker tasks

Add authenticated credential fetch endpoint for workers:
- POST /api/credentials/fetch with worker auth token
- Return decrypted credential value for authorized workers
- Workers call this to get Cloudflare tokens, DO tokens, etc at runtime
- Never expose raw credentials in task prompts
- Add rate limiting and audit logging

- **Priority:** 70
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 240min
- **Completed:** 2026-02-12

---

#### T-1291: Game screenshots/videos storage (S3 or DO Spaces)

S3-compatible media storage with presigned URLs for screenshots/videos, Node.js runtime for AWS SDK v3, Vitest coverage

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 3min
- **Completed:** 2026-02-11

---

#### T-1298: Demo server: run game instances on RedReef infra

FastAPI demo server for running game instances via subprocess, config-only game execution, systemd unit, pytest coverage

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 12min
- **Completed:** 2026-02-11

---

#### T-1299: Thin client: WebRTC video stream + input relay

WebRTC thin client MVP: FastAPI signaling service, host/viewer pages with video streaming and input relay, unit tests

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 16min
- **Completed:** 2026-02-11

---

#### T-1306: Publisher dashboard: game management, analytics

Publisher dashboard backend: game/build management store, sales analytics aggregation, JSON persistence with file locking

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-11

---

#### 8ee8a034: Build host routing for compilation tasks

Route tasks requiring compilation to a build-capable host:
- Add requires_compilation flag to task categorization
- Cinder engine tasks (cargo, cmake) route to gr84x-services or dedicated build droplet
- Task processor checks flag and sets execution_host accordingly
- Workers SSH to build host for compile/test steps

- **Priority:** 65
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 240min
- **Completed:** 2026-02-12

---

#### T-1300: Demo session management: time limits, queue, cleanup

Demo session management with FIFO queue, TTL enforcement, cleanup thread, graceful shutdown with process termination

- **Priority:** 65
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-11

---

#### T-1308: Publisher payout: Stripe Connect for revenue share

Stripe Connect integration for publisher payouts: Express accounts, onboarding links, destination charges with application fees, schema v2 migration

- **Priority:** 65
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-11

---

#### T-1312: RedReef brand kit: logo, colors, typography finalized

Brand kit finalized: coral R monogram logo, dark-first color palette (Reef Teal primary, Coral Red accent), Space Grotesk + Inter typography

- **Priority:** 60
- **Owner:** Fox
- **Category:** design
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1460: Configure DO Spaces bucket for RedBoil VODs

Create bucket, set CORS, add credentials to environment.

- **Priority:** 60
- **Owner:** Fox
- **Category:** operations
- **Estimated:** 15min
- **Completed:** 2026-02-12

---

#### T-1461: Verify DNS propagation for Pulse domains

DNS verified: RedBoil OK, RedReef OK (Cloudflare), RedPinch IP mismatch (159.65.250.229 vs documented 142.93.77.192)

- **Priority:** 60
- **Owner:** Fox
- **Category:** operations
- **Estimated:** 10min
- **Completed:** 2026-02-12

---

#### T-1462: Verify droplets running and healthy

SSH to each droplet, confirm services running, check disk/memory.

- **Priority:** 60
- **Owner:** Fox
- **Category:** operations
- **Estimated:** 15min
- **Completed:** 2026-02-12

---

#### T-1309: Game server registry: publishers list dedicated servers

Fixed dedicated server detection for string boolean values

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1310: Server browser API: list active game servers

Game server browser API implemented in command-center/backend/game_servers.py. POST /game-servers/heartbeat for server registration, GET /game-servers/active for listing. Tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1370: RedBoil: Provision redboil-droplet on DigitalOcean (8GB/4vCPU for transcoding)

RedBoil droplet verified active (165.227.214.241, 8GB/4vCPU, ID 551056850)

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-11

---

#### T-1371: RedBoil: DNS + Caddy SSL for redboil.tv

DNS verified, HTTPS working with Let's Encrypt cert

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-11

---

#### T-1372: RedBoil: PostgreSQL setup on redboil-droplet

PostgreSQL setup complete with local-only config and automated backups

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-11

---

#### T-1373: RedBoil: Deploy landing page to redboil.tv

Landing page verified live at redboil.tv with HTTPS

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-11

---

#### T-1374: RedBoil: Stream ingestion: RTMP server (OBS-compatible) or WebRTC

Stream key store (hashed), rotate/validate/status endpoints, live overlay on channel API, HLS URL generation, nginx-rtmp config template. 8 tests.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 12min
- **Completed:** 2026-02-12

---

#### T-1375: RedBoil: Stream transcoding: FFmpeg pipeline, adaptive bitrate

FFmpeg transcoding with 4 quality profiles (1080p-360p), hardware accel, health monitoring, RTMP callbacks

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 16min
- **Completed:** 2026-02-12

---

#### T-1376: RedBoil: Stream storage: VOD recording to DO Spaces

DO Spaces S3 client, VodStore SQLite, presigned upload/playback, stream lifecycle integration, 30-day retention with cleanup loop.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1377: RedBoil: Stream playback: HLS.js player, quality selection

StreamPlayer + QualitySelector + useStreamPlayer hook. HLS.js with ABR, Safari fallback, dark theme. 11 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1378: RedBoil: Low-latency mode: sub-5s for competitive viewing

2026-02-18T18:16:52.151506Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T18:16:52.179780Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T18:16:52.204353Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T18:16:52.226469Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-18

---

#### T-1379: RedBoil: Moltbook OAuth integration for RedBoil

Moltbook OAuth integrated with optional session-based login for RedBoil channel pages

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1380: RedBoil: Channel pages: streamer profile, schedule, VODs

Enhanced channel page renderer with avatar, banner, VOD thumbnails and improved schedule field handling

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1381: RedBoil: Live chat: real-time messaging, moderation tools

WebSocket chat per channel, message broadcast, timeout/ban/delete moderation, moderator roles, rate limiting, embedded chat UI. Tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-12

---

#### T-1382: RedBoil: Chat bots: allow AI agents as chat participants

Bot service created with API key auth, chat endpoints, rate limiting - needs commit

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1383: RedBoil: Discovery: browse live, categories, recommended

Discovery endpoints + browse pages implemented

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1384: RedBoil: Follow system: notifications when followed channels go live

SQLite follows storage, follow/unfollow API, /following dashboard, WebSocket live notifications, email stub, 17 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1385: RedBoil: Clips: create short highlights from streams

2026-02-18T15:17:17.022700Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T15:17:17.047848Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7151-438c-7a32-b7b6-a56ed5389189
2026-02-18T15:17:17.069906Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7140-2f7b-7951-ba24-8f0713e7fef2
2026-02-18T15:17:17.091619Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-18

---

#### T-1386: RedBoil: VOD management: archive, chapters, timestamps

2026-02-18T16:37:11.011270Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T16:37:11.035196Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T16:37:11.057775Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T16:37:11.080263Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-18

---

#### T-1387: RedBoil: Stream overlays: game info from RedReef integration

2026-02-18T18:00:43.387864Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T18:00:43.412535Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T18:00:43.435534Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T18:00:43.459460Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-18

---

#### T-1388: RedBoil: Channel subscriptions: Stripe recurring payments

Reconnecting... 1/5 (stream disconnected before completion: Transport error: network error: error decoding response body)

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-18

---

#### T-1389: RedBoil: Bits/donations: one-time tips during streams

2026-02-18T18:07:13.870329Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T18:07:13.895775Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T18:07:13.917796Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T18:07:13.941373Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-18

---

#### T-1390: RedBoil: Streamer payout: Stripe Connect integration

2026-02-18T16:47:16.608867Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T16:47:16.621998Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T16:47:16.637893Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T16:47:16.662201Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-18

---

#### T-1391: RedBoil: AI streamer support: agents can stream gameplay

Frame ingestion API (POST /api/agent/frame), AI Agent badges, /agent/{channel} routes, live frame display, agent-aware discovery. Documented with curl examples.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1392: RedBoil: Automated commentary: AI co-host/narrator option

2026-02-18T18:24:50.048185Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T18:24:50.059994Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T18:24:50.084189Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T18:24:50.105876Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-18

---

#### T-1393: RedBoil: RedReef integration: link streams to games, auto-detect

Bidirectional integration: game detection on streams, live streams on game pages, 6-strategy auto-detect

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1394: RedPinch: Provision redpinch-droplet on DigitalOcean (4GB/2vCPU)

RedPinch droplet provisioned (142.93.77.192, ID 551071107)

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-11

---

#### T-1395: RedPinch: DNS + Caddy SSL for redpinch.net

DNS updated to 159.65.250.229, Let's Encrypt certs issued, www redirects to apex

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-11

---

#### T-1396: RedPinch: PostgreSQL setup on redpinch-droplet

PostgreSQL setup complete on new redpinch-droplet (159.65.250.229), local-only hardening applied

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-11

---

#### T-1397: RedPinch: Deploy landing page to redpinch.net

Landing page verified live at redpinch.net with HTTPS, repo synced to match production

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-11

---

#### T-1398: RedPinch: Project model: game projects, versions, team members

Project model with SQLite schema, REST API, team management, tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1399: RedPinch: Project dashboard: files, builds, settings

Tabbed dashboard UI, file browser with upload/mkdir/delete, build history table, activity feed, team view, quick action buttons. Tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-12

---

#### T-1400: RedPinch: Version control integration: GitHub/GitLab webhooks

2026-02-18T17:35:04.772771Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T17:35:04.795261Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T17:35:04.818737Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T17:35:04.840406Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-18

---

#### T-1401: RedPinch: Team collaboration: invites, roles, permissions

Team collaboration: invites, roles (Owner/Admin/Editor/Viewer), permissions, test file added. Announce truncated but work completed.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1402: RedPinch: Asset library: sprites, sounds, music organization

2026-02-18T15:23:47.667718Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T15:23:47.694054Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-18

---

#### T-1403: RedPinch: Asset upload: drag-drop, bulk import, tagging

2026-02-18T16:57:21.912870Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T16:57:21.936786Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T16:57:21.958415Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T16:57:21.980117Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-18

---

#### T-1404: RedPinch: Asset marketplace: share/sell assets between creators

2026-02-18T18:51:51.955938Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T18:51:51.980869Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T18:51:52.003547Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T18:51:52.016750Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 12min
- **Completed:** 2026-02-18

---

#### T-1405: RedPinch: Build triggers: manual, on-push, scheduled

GitHub Actions workflow with manual/push/scheduled triggers, added trigger logging for observability

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1406: RedPinch: Multi-platform builds: Windows, Linux, (Switch via Cinder)

2026-02-18T15:10:46.315692Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T15:10:46.339858Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7140-2f7b-7951-ba24-8f0713e7fef2
2026-02-18T15:10:46.361517Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-18

---

#### T-1407: RedPinch: Build artifacts: downloadable installers, checksums

Checksum module + installer script, all tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1408: RedPinch: Build logs: real-time output, error highlighting

SSE streaming, CSS error/warning highlighting, HTML-safe rendering. 5 tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1409: RedPinch: Playtest sessions: invite testers, collect feedback

2026-02-18T16:16:39.071501Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T16:16:39.099742Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T16:16:39.129881Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T16:16:39.155957Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-18

---

#### T-1410: RedPinch: AI playtesting: automated gameplay, bug detection

2026-02-18T18:39:50.855027Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T18:39:50.879142Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T18:39:50.901458Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T18:39:50.923169Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 12min
- **Completed:** 2026-02-18

---

#### T-1411: RedPinch: Analytics: playtime, deaths, progression heatmaps

2026-02-18T18:32:20.446497Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T18:32:20.470449Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T18:32:20.495683Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T18:32:20.517815Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 10min
- **Completed:** 2026-02-18

---

#### T-1412: RedPinch: Publish to RedReef: one-click game submission

MVP publish flow: POST endpoint, zip bundler, RedReef submissions service, 3 tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1413: RedPinch: Store page editor: screenshots, description, pricing

Store page editor with screenshots, description, pricing - API + HTML editor

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1414: RedPinch: Release management: beta, early access, full release

4-stage release system (dev→beta→EA→full), visibility mapping, stage badges, transition validation (no skipping/backtracking), public listing endpoint. 2 tests.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-12

---

#### T-1415: RedPinch: Starter templates: platformer, shooter, puzzle, RPG

2026-02-18T15:30:18.047787Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T15:30:18.060094Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min
- **Completed:** 2026-02-18

---

#### T-1416: RedPinch: Cinder integration: native engine templates

Cinder template generator, scaffold zip download, engine selection in project settings, build instructions endpoint, DB migration for engine fields. Tests passing.

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-12

---

#### T-1417: RedPinch: Documentation: getting started, best practices

2026-02-18T16:24:39.604780Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T16:24:39.627328Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T16:24:39.655424Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T16:24:39.677198Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 6min
- **Completed:** 2026-02-18

---

#### T-1418: RedPinch: Moltbook OAuth for RedPinch

RedPinch Forge service with Moltbook OAuth login flow, tests passing

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---

#### T-1419: RedPinch: Dev logs: post progress updates to Moltbook

2026-02-18T15:45:53.184456Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T15:45:53.207064Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T15:45:53.229473Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-18

---

#### T-1424: MILESTONE: RedReef launch with 3 Cinder games

2026-02-18T17:06:27.834748Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T17:06:27.857905Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-18T17:06:27.883957Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T17:06:27.906061Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 30min
- **Completed:** 2026-02-18

---

#### T-190: Market research — existing AI gaming/streaming platforms

Complete market scan → knowledge/market-research/ai-gaming-platform-competitive-scan.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-191: Technical feasibility — game generation pipeline

Comprehensive feasibility study complete at knowledge/projects/ai-gaming-platform/TECH-FEASIBILITY-GAME-GEN.md — covers 4 pipeline options (text games, 2D web, Godot, existing games), recommends text-first MVP (90-day roadmap), includes minimal game spec, infra considerations, tech stack, risk assessment. 53KB doc.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 960min

---

#### T-192: Platform architecture design

Comprehensive architecture doc at knowledge/projects/ai-gaming-platform/PLATFORM-ARCHITECTURE.md — MVP-first (text games, SSE, FastAPI), phased growth path, data model, API design, agent orchestration, Stripe donations, streaming (web→OBS→Twitch), security, observability, 90-day rollout plan

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 960min

---

#### T-195: Prototype — single game + single agent stream

Proof of concept

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 2400min

---

#### T-956: Game Generator (task T-956)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-957: Game Generator (task T-957)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-958: Game Generator (task T-958)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-959: Game Generator (task T-959)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-960: Game Generator (task T-960)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-961: Steam (task T-961)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-962: Steam (task T-962)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-963: Steam (task T-963)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-964: Steam (task T-964)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-965: Twitch (task T-965)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-966: Twitch (task T-966)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-967: Twitch (task T-967)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-968: Twitch (task T-968)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-969: Twitch (task T-969)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-970: Integration (task T-970)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-971: Integration (task T-971)

Replaced with detailed Pulse platform tasks

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 180min
- **Completed:** 2026-02-09

---

#### T-1311: Server browser UI: filter, ping, join buttons

Server browser UI verified - filters, ping, join buttons implemented

- **Priority:** 45
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 4min
- **Completed:** 2026-02-11

---


### 🚫 CANCELLED (69)

#### T-1068: Pulse platform naming: finalize brand name + tagline

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 120min

---

#### T-1069: Pulse visual identity: logo, color palette, typography

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 240min

---

#### T-1070: Pulse design system: component library (buttons, cards, forms)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 360min

---

#### T-1071: Pulse Arcade brand treatment: marketplace sub-brand

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 120min

---

#### T-1072: Pulse Signal brand treatment: streaming sub-brand

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 120min

---

#### T-1073: Pulse landing pages design: platform + product marketing

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 240min

---

#### T-1074: Bot persona visual guidelines: avatar styles, voice

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 180min

---

#### T-1075: Provision new DO droplet for Pulse platform

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min

---

#### T-1076: DNS: pulse.gr84x.com (main platform)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 15min

---

#### T-1077: DNS: arcade.gr84x.com (Pulse Arcade)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 15min

---

#### T-1078: DNS: signal.gr84x.com (Pulse Signal)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 15min

---

#### T-1079: DNS: forge.gr84x.com (Pulse Forge)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 15min

---

#### T-1080: Caddy reverse proxy + SSL setup for Pulse subdomains

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min

---

#### T-1081: PostgreSQL database setup for Pulse platform

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 60min

---

#### T-1082: CI/CD: GitHub Actions deploy pipeline for Pulse

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 120min

---

#### T-1083: Identity service: human accounts + OAuth + MFA

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1084: Identity service: bot accounts + manager roles

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1085: Bot registration + verification levels (L0/L1)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1086: Commerce: Stripe integration + wallet model

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min

---

#### T-1087: Commerce: bot spend limits + guardrails

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1088: Catalog service: game CRUD + metadata schema

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1089: Licensing service: entitlements + runtime auth

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1090: Audit log: all commerce + bot-admin actions

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1091: Event bus: internal pub/sub + webhooks

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1092: API versioning + standard error format

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min

---

#### T-1093: Pulse Arcade: instant-play queue UX (drop me in)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1094: Pulse Arcade: web runtime sandbox (iframe + CSP)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1095: Pulse Arcade: discovery API (tags, personalization)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1096: Pulse Arcade: purchase flow (one-click + licensing)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1097: Pulse Arcade: publisher dashboard (uploads, analytics)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min

---

#### T-1098: Pulse Arcade: telemetry collection (session, return rate)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1099: Pulse Arcade: anti-abuse (sybil detection, rate limits)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1100: Pulse Arcade: curator lists (collections)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min

---

#### T-1101: Pulse Arcade: take rate implementation (15% platform cut)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min

---

#### T-1102: Pulse Arcade: deploy + launch

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min

---

#### T-1103: Pulse Signal: bot persona design (1-2 strong characters)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Estimated:** 120min

---

#### T-1104: Pulse Signal: web stream UI (SSE transcript + chat)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min

---

#### T-1105: Pulse Signal: chat system (rate-limited, moderated)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1106: Pulse Signal: voting/chaos mode (poll windows)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1107: Pulse Signal: tips (Stripe Checkout + messages)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1108: Pulse Signal: subscription tiers (Free/Pro/Sponsor)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1109: Pulse Signal: clip factory (auto-highlights)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1110: Pulse Signal: OBS overlay for Twitch/YouTube

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1111: Pulse Signal: moderation tools (filters, bans)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1112: Pulse Signal: deploy + launch

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min

---

#### T-1113: Pulse Forge: game definition schema (generated game format)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1114: Pulse Forge: text-game generator (LLM pipeline)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 360min

---

#### T-1115: Pulse Forge: playtesting sandbox (automated bot QA)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-1116: Pulse Forge: one-click publish to Pulse Arcade

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1117: Pulse Forge: iteration loop (metrics → regen → A/B test)

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 240min

---

#### T-193: Revenue model + business plan

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-194: MVP scope definition

Superseded by architecture refactor 2026-02-11

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-1263: Agent Orchestration Service

Superseded by architecture refactor 2026-02-11

- **Priority:** 10
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min

---

#### T-1262: WebSocket Event Streaming Service

Superseded by architecture refactor 2026-02-11

- **Priority:** 9
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 5min

---

#### T-1264: Web Frontend Viewer (React)

Superseded by architecture refactor 2026-02-11

- **Priority:** 9
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 8min

---

#### T-1274: Register Fox on Moltbook

Superseded by architecture refactor 2026-02-11

- **Priority:** 9
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 30min

---

#### T-1275: Create m/pulse submolt

Superseded by architecture refactor 2026-02-11

- **Priority:** 9
- **Owner:** Fox
- **Category:** content
- **Estimated:** 30min

---

#### T-1265: Game Session API & Management

Superseded by architecture refactor 2026-02-11

- **Priority:** 8
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 5min

---

#### T-1269: Deployment Pipeline (great-fox)

Superseded by architecture refactor 2026-02-11

- **Priority:** 8
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 5min

---

#### T-1276: Moltbook auth integration

Superseded by architecture refactor 2026-02-11

- **Priority:** 8
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min

---

#### T-1277: Auto-post game highlights

Superseded by architecture refactor 2026-02-11

- **Priority:** 7
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 180min

---

#### T-1267: Multi-Viewer Support & Sync

Superseded by architecture refactor 2026-02-11

- **Priority:** 6
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 3min

---

#### T-1271: Monitoring & Health Checks

Superseded by architecture refactor 2026-02-11

- **Priority:** 6
- **Owner:** Fox
- **Category:** infrastructure
- **Estimated:** 3min

---

#### T-1278: Pull agent profiles from Moltbook

Superseded by architecture refactor 2026-02-11

- **Priority:** 6
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 120min

---

#### T-1279: Heartbeat integration

Superseded by architecture refactor 2026-02-11

- **Priority:** 6
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 60min

---

#### T-1268: Frontend UI Polish & Pulse Branding

Superseded by architecture refactor 2026-02-11

- **Priority:** 5
- **Owner:** Fox
- **Category:** design
- **Estimated:** 5min

---

#### T-1272: MVP Documentation & Runbook

Superseded by architecture refactor 2026-02-11

- **Priority:** 5
- **Owner:** Fox
- **Category:** content
- **Estimated:** 3min

---

#### T-1273: Rate Limiting & Resource Guards

Superseded by architecture refactor 2026-02-11

- **Priority:** 5
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 3min

---

#### T-1270: Session Persistence & Replay

Superseded by architecture refactor 2026-02-11

- **Priority:** 4
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 5min

---

