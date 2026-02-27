# Daily Posts Tone & Branding Fix

**Project ID:** MST-098  
**Status:** ✅ completed  
**Category:** content  
**Owner:** Fox  
**Repository:** N/A

Daily posts in outreach don't match gr84x tone, style, and branding. Review current output, align with brand voice (humble confidence, approachable depth, never preachy/clickbait), suggest and implement changes.

---

## Tasks (8 total)


### ✅ DONE (8)

#### T-1485: Audit current template banks and document tone issues

Audit complete. Hooks good, takeaways preachy. 18 before/after examples in /artifacts/T-1485-template-tone-audit.md

- **Priority:** 90
- **Owner:** Fox
- **Category:** content
- **Estimated:** 1min
- **Completed:** 2026-02-12

---

#### T-1486: Define Fox voice guidelines for social posts

Created FOX-VOICE-GUIDE.md - 4 core principles, do/don't examples, platform adaptations, quick reference checklist.

- **Priority:** 85
- **Owner:** Fox
- **Category:** content
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1487: Rewrite LinkedIn template bank with Fox voice

Created linkedin-template-bank.md (522 lines). Hook patterns, post formats, comments, DMs, profile content. Fox voice throughout with quality test.

- **Priority:** 80
- **Owner:** Fox
- **Category:** content
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1488: Rewrite Reddit template bank with Fox voice

Rewrote _reddit_post() with Fox voice, removed disclaimers, added specific openers/titles, confident closers

- **Priority:** 80
- **Owner:** Fox
- **Category:** content
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1489: Rewrite X template bank with Fox voice

Short, punchy, opinionated. Should sound like Fox's actual thoughts, not generic wisdom. Less corporate, more personality.

- **Priority:** 80
- **Owner:** Fox
- **Category:** content
- **Estimated:** 1min
- **Completed:** 2026-02-12

---

#### T-1490: Update generation logic - remove forced work mentions

Updated daily_posts.py to not auto-include work references, added --include-work-references flag, 3 tests passing

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 2min
- **Completed:** 2026-02-12

---

#### T-1491: Update generation logic - remove random stats injection

_filter_market_intel_for_theme() with keyword matching, intel only when theme-relevant, 3 tests

- **Priority:** 75
- **Owner:** Fox
- **Category:** engineering
- **Estimated:** 1min
- **Completed:** 2026-02-12

---

#### T-1492: Test new daily posts output and validate tone

2026-02-18T16:00:28.017427Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c66e4-3378-76f1-bed7-6795130faed5
2026-02-18T16:00:28.039531Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-18T16:00:28.061966Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c715f-9f21-7541-8c6b-a8222a1a10e7

- **Priority:** 70
- **Owner:** Fox
- **Category:** content
- **Estimated:** 1min
- **Completed:** 2026-02-18

---

