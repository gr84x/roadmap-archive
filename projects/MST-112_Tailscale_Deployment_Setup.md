# Tailscale Deployment Setup

**Project ID:** MST-112  
**Status:** 🟢 active  
**Category:** infrastructure  
**Owner:** Fox  
**Repository:** N/A

_No description_

---

## Tasks (3 total)


### ✅ DONE (3)

#### T-657411: Trigger CC deploy to verify Tailscale works

Tailscale secrets already set. Push trivial commit to trigger deploy workflow and verify it works.

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Completed:** 2026-02-19

---

#### T-657412: Add Tailscale to chess-coach deployment

2026-02-19T16:30:46.950055Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-13f4-7580-b9be-1fdafc7d1b38
2026-02-19T16:30:46.965774Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1618-77a1-92f5-df1de9ccd739
2026-02-19T16:30:46.984588Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c763d-20ca-7cc0-b931-42aa29ac97a0
2026-02-19T16:30:47.012950Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7676-ccfb-7361-a7c4-6d34b228d5c8
2026-02-19T16:30:47.037459Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1501-7182-b207-9bc9189085f6
2026-02-19T16:30:47.069643Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T16:30:47.098396Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f41d-7b13-b9fe-16450f672c5b
2026-02-19T16:30:47.127834Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7693-3e70-73b3-bc05-e96fc467064b
2026-02-19T16:30:47.141454Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7630-e808-7142-bfa5-68b3e256a07c
2026-02-19T16:30:47.158186Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c76bc-df2f-7121-b7ec-7053747be7ca
2026-02-19T16:30:47.182493Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7631-dee9-78a2-aba4-548762603de4
2026-02-19T16:30:47.208485Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f518-7f61-8ccc-b8fd80e0dd48
2026-02-19T16:30:47.221880Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25a0-7f20-96bd-a6c27340a8b7
2026-02-19T16:30:47.236389Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f40b-7ee0-91bb-e204a8ca0bfb
2026-02-19T16:30:47.250978Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T16:30:47.276057Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-2695-7f53-b48f-14a242423efd
2026-02-19T16:30:47.290923Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f5d2-7c93-8531-1dd5c8fc08a4
2026-02-19T16:30:47.314331Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3f3-71e3-85c8-25a309506550
2026-02-19T16:30:47.337248Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3c7-75d0-aaab-61a9f1737063
2026-02-19T16:30:47.363091Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ea-8fe5-7203-9bb8-09bfa43a0f06
2026-02-19T16:30:47.385227Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c762f-6ffb-7060-859d-51a9a2e654d9
2026-02-19T16:30:47.398695Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7630-64d1-7381-86ab-789e8e384056
2026-02-19T16:30:47.423423Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ee-ad7c-79f3-8f09-a1e17583a5b3
2026-02-19T16:30:47.446500Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e9-2e77-7033-adb0-9ae9be3a2ad0
2026-02-19T16:30:47.470988Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f686-7962-b71d-0c765223f580
2026-02-19T16:30:47.493540Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c76bc-6929-7330-9d93-bce5f7aaa001
2026-02-19T16:30:47.507827Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T16:30:47.537460Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e6-e136-71e0-b126-4b1611216878
2026-02-19T16:30:47.562697Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c76

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Completed:** 2026-02-19

---

#### T-657413: Add Tailscale to ai-life-coach-api deployment

2026-02-19T16:30:47.076384Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-13f4-7580-b9be-1fdafc7d1b38
2026-02-19T16:30:47.093295Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1618-77a1-92f5-df1de9ccd739
2026-02-19T16:30:47.117841Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c763d-20ca-7cc0-b931-42aa29ac97a0
2026-02-19T16:30:47.141114Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7676-ccfb-7361-a7c4-6d34b228d5c8
2026-02-19T16:30:47.176880Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1501-7182-b207-9bc9189085f6
2026-02-19T16:30:47.202256Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T16:30:47.231083Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f41d-7b13-b9fe-16450f672c5b
2026-02-19T16:30:47.254242Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7693-3e70-73b3-bc05-e96fc467064b
2026-02-19T16:30:47.278767Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c76bd-5a89-7220-ad12-fb1ba96043d9
2026-02-19T16:30:47.301170Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7630-e808-7142-bfa5-68b3e256a07c
2026-02-19T16:30:47.328176Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c76bc-df2f-7121-b7ec-7053747be7ca
2026-02-19T16:30:47.350089Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7631-dee9-78a2-aba4-548762603de4
2026-02-19T16:30:47.364583Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f518-7f61-8ccc-b8fd80e0dd48
2026-02-19T16:30:47.391931Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25a0-7f20-96bd-a6c27340a8b7
2026-02-19T16:30:47.416001Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f40b-7ee0-91bb-e204a8ca0bfb
2026-02-19T16:30:47.438553Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7275-088c-7ba3-ad22-9e8e31d261bf
2026-02-19T16:30:47.461008Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-2695-7f53-b48f-14a242423efd
2026-02-19T16:30:47.484029Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f5d2-7c93-8531-1dd5c8fc08a4
2026-02-19T16:30:47.497866Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3f3-71e3-85c8-25a309506550
2026-02-19T16:30:47.526110Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f3c7-75d0-aaab-61a9f1737063
2026-02-19T16:30:47.548773Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ea-8fe5-7203-9bb8-09bfa43a0f06
2026-02-19T16:30:47.572733Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c762f-6ffb-7060-859d-51a9a2e654d9
2026-02-19T16:30:47.598729Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7630-64d1-7381-86ab-789e8e384056
2026-02-19T16:30:47.623161Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75ee-ad7c-79f3-8f09-a1e17583a5b3
2026-02-19T16:30:47.647866Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75e9-2e77-7033-adb0-9ae9be3a2ad0
2026-02-19T16:30:47.671716Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f686-7962-b71d-0c765223f580
2026-02-19T16:30:47.696064Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c76bc-6929-7330-9d93-bce5f7aaa001
2026-02-19T16:30:47.718367Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7060-defc-7ac0-b3b7-5997ac6ab9b2
2026-02-19T16:30:47.745822Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75

- **Priority:** 50
- **Owner:** Fox
- **Category:** infrastructure
- **Completed:** 2026-02-19

---

