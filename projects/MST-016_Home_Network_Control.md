# Home Network Control

**Project ID:** MST-016  
**Status:** 🧊 icebox  
**Category:** N/A  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/fox-tools.git

Network monitoring built natively into CC (no Uptime Kuma — decision 2026-02-03). Phase 2: casting/device control. Design at `knowledge/remote-access/DESIGN.md`. Depends on Tailscale (PRJ-015).

---

## Tasks (5 total)


### ✅ DONE (3)

#### T-161: Build network monitoring into CC infra dashboard

Native to CC, no external tools. Depends on Tailscale + T-201

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-162: Configure device discovery via network scanning

nmap scan from Tailscale-connected node

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-164: Research Home Assistant for Phase 2 (casting + IoT)

Research brief complete at knowledge/personal/home-assistant-phase2-research.md. Recommendation: HA OS on Intel NUC ($200-400), Tailscale VPN, phased rollout (demo → monitoring → control). OpenClaw REST API integration, CC dashboard display. Zero monthly cost.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

