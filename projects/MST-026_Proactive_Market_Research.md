# Proactive Market Research

**Project ID:** MST-026  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Continuous market intelligence across ALL of Nick's domains — not just cancer research. Identify unique angles, early signals, emerging opportunities. Propose high-value product/service offers. Covers: SWE consulting, applied AI, payroll/HR, cancer research/bioinformatics, video games, robotics, content creation, career coaching, and any emerging intersections.

---

## Tasks (7 total)


### ✅ DONE (7)

#### T-290: Build market research framework (evaluation criteria, signal detection, opportunity scoring)

Framework at knowledge/research/MARKET-RESEARCH-FRAMEWORK.md, scan script at tools/research/market_scan.py

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-291: Initial landscape scan — all 8 domains

Comprehensive scan at knowledge/market-research/landscape-scan-2026-02.md — covers all 8 domains with confidence ratings, key players, signals, and concrete opportunities for Nick. Top 3 immediate opportunities identified: Fractional CTO positioning, Cancer Research + 10x Genomics, AI Readiness Assessment.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 960min

---

#### T-292: Identify top 5 near-term opportunities (30-day actionable)

Top 5 documented at knowledge/market-research/top-5-opportunities-2026-02.md: 1) Fractional CTO rebrand, 2) AI Readiness Assessment, 3) 10x Genomics Service Provider Program, 4) Spatial Biology Pipeline Packages, 5) Immunopeptidomics Consulting Retainers. Combined revenue potential: +$240-670K ARR.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-293: Build product/service offer proposals for top opportunities

Comprehensive proposals for top 5 opportunities at knowledge/market-research/service-proposals-2026-02.md (101KB) — detailed pricing, positioning, GTM, revenue projections, risk assessment for Fractional CTO, AI Readiness, 10x Genomics, Spatial Biology Pipelines, Immunopeptidomics Retainers

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-294: Set up recurring market scan (weekly cron or heartbeat)

Weekly cron job (Mon 6:15AM ET) created. Script: tools/research/weekly_market_scan.sh, Output: knowledge/market-research/weekly/, Cron ID: 6e4e2046-3b0b-45ce-869f-5054f79fe468

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-295: Create knowledge/market-research/ KB area

Directory created with weekly/ subdirectory, README.md index, and automated maintenance scripts

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-296: Add market intelligence section to daily summary

Morning Brief cron updated with "📈 Market Intelligence" section. Helper script: tools/research/daily_market_intel.sh pulls recent weekly scans or landscape highlights (3-7 bullets + 1-2 opportunities). Script reuses existing scans for zero-cost daily intel. Cron job ID: 74b1005f-5c46-4b25-a76e-c8edafe178a3

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

