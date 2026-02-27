# CC Pipeline UI Polish

**Project ID:** MST-122  
**Status:** 🟢 active  
**Category:** design  
**Owner:** Fox  
**Repository:** https://github.com/gr84x/command-center

UI/UX improvements for pipeline interface

---

## Tasks (6 total)


### 🔄 RUNNING (2)

#### T-657444: Fix error text readability in Recent History

[VALIDATION] Task marked done in 31 seconds but no PR created. Used 51,092 Codex tokens but produced no git commits. Likely gave up or hit limits. Defensive validation now in place to catch this.

- **Priority:** 80
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-19

---

#### T-657447: Change Task Pipeline icon to construction theme

Marked failed: cleanup incorrectly marked as done despite errors (1min runtime, no PR/deploy evidence)

- **Priority:** 50
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-19

---


### ✅ DONE (4)

#### T-657448: Show blocked tasks in Task Queue with dependency info

2026-02-19T20:12:59.074640Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-13f4-7580-b9be-1fdafc7d1b38
2026-02-19T20:12:59.088394Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7787-6af4-7b02-af18-33439b73d3d7
2026-02-19T20:12:59.115762Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1618-77a1-92f5-df1de9ccd739
2026-02-19T20:12:59.141242Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d42e-7da0-b459-4aa12d8ffbd8
2026-02-19T20:12:59.168146Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777e-d15d-7902-a29f-0c4d4fe4e76d
2026-02-19T20:12:59.193197Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c763d-20ca-7cc0-b931-42aa29ac97a0
2026-02-19T20:12:59.217580Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7676-ccfb-7361-a7c4-6d34b228d5c8
2026-02-19T20:12:59.241439Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1501-7182-b207-9bc9189085f6
2026-02-19T20:12:59.265308Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d3a1-79d1-a493-8c2b66806ceb
2026-02-19T20:12:59.289909Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T20:12:59.312025Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f41d-7b13-b9fe-16450f672c5b
2026-02-19T20:12:59.334892Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7693-3e70-73b3-bc05-e96fc467064b
2026-02-19T20:12:59.348777Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d305-7661-8d92-8e2edebdd26c
2026-02-19T20:12:59.373747Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d1fb-7df3-b096-823f19f5402e
2026-02-19T20:12:59.396718Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7741-5f21-7e31-be30-260a07505b41
2026-02-19T20:12:59.421041Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777e-d072-7c23-a8e6-5c69adb0c215
2026-02-19T20:12:59.446036Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7759-9881-7632-8700-17f26e4f35ba
2026-02-19T20:12:59.458719Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777e-d1a5-77d2-b212-656df95b0c61
2026-02-19T20:12:59.481062Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7740-f577-7f92-ba38-9de9366199e2
2026-02-19T20:12:59.506433Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7630-e808-7142-bfa5-68b3e256a07c
2026-02-19T20:12:59.528777Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c76bc-df2f-7121-b7ec-7053747be7ca
2026-02-19T20:12:59.553253Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7631-dee9-78a2-aba4-548762603de4
2026-02-19T20:12:59.575510Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7787-6a33-71b1-8709-c14cc72549c7
2026-02-19T20:12:59.599013Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777c-c06c-76d2-872c-9fbaaf703412
2026-02-19T20:12:59.621103Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7787-6b82-73d1-b9c0-8609ffe46cc7
2026-02-19T20:12:59.644867Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f518-7f61-8ccc-b8fd80e0dd48
2026-02-19T20:12:59.667023Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25a0-7f20-96bd-a6c27340a8b7
2026-02-19T20:12:59.689507Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f40b-7ee0-91bb-e204a8ca0bfb
2026-02-19T20:12:59.711109Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c77

- **Priority:** 90
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-19

---

#### T-657445: Remove 'task processor running' header status, keep 'Pipeline OK' version

codex run finished

- **Priority:** 70
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-19

---

#### T-657452: Display PR link on task detail page when applicable

2026-02-19T20:40:16.723700Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c77a1-202f-7210-92da-ff807bb40f46
2026-02-19T20:40:16.742214Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-13f4-7580-b9be-1fdafc7d1b38
2026-02-19T20:40:16.774907Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1618-77a1-92f5-df1de9ccd739
2026-02-19T20:40:16.803028Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d42e-7da0-b459-4aa12d8ffbd8
2026-02-19T20:40:16.837755Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777e-d15d-7902-a29f-0c4d4fe4e76d
2026-02-19T20:40:16.863443Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c77a1-c38f-7390-b82d-d80ef0529c04
2026-02-19T20:40:16.890751Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c763d-20ca-7cc0-b931-42aa29ac97a0
2026-02-19T20:40:16.903499Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7676-ccfb-7361-a7c4-6d34b228d5c8
2026-02-19T20:40:16.932917Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1501-7182-b207-9bc9189085f6
2026-02-19T20:40:16.958313Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d3a1-79d1-a493-8c2b66806ceb
2026-02-19T20:40:16.988645Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T20:40:17.014669Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f41d-7b13-b9fe-16450f672c5b
2026-02-19T20:40:17.028000Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7693-3e70-73b3-bc05-e96fc467064b
2026-02-19T20:40:17.050499Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d305-7661-8d92-8e2edebdd26c
2026-02-19T20:40:17.084717Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c77a1-1ec1-7ce1-ac71-1d522105a14f
2026-02-19T20:40:17.116803Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d1fb-7df3-b096-823f19f5402e
2026-02-19T20:40:17.140736Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c77a1-20f2-7350-8d6a-1bb9c6dcec0f
2026-02-19T20:40:17.193714Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7741-5f21-7e31-be30-260a07505b41
2026-02-19T20:40:17.213012Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777e-d072-7c23-a8e6-5c69adb0c215
2026-02-19T20:40:17.241615Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7759-9881-7632-8700-17f26e4f35ba
2026-02-19T20:40:17.270921Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777e-d1a5-77d2-b212-656df95b0c61
2026-02-19T20:40:17.297099Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7740-f577-7f92-ba38-9de9366199e2
2026-02-19T20:40:17.314703Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7793-657e-7273-b097-31825e1be8a2
2026-02-19T20:40:17.338362Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7630-e808-7142-bfa5-68b3e256a07c
2026-02-19T20:40:17.366026Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c76bc-df2f-7121-b7ec-7053747be7ca
2026-02-19T20:40:17.393940Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7631-dee9-78a2-aba4-548762603de4
2026-02-19T20:40:17.418269Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7795-b396-71d2-851e-a136d60f6079
2026-02-19T20:40:17.442293Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777c-c06c-76d2-872c-9fbaaf703412
2026-02-19T20:40:17.467872Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75

- **Priority:** 70
- **Owner:** Fox
- **Category:** engineering
- **Completed:** 2026-02-19

---

#### T-657446: Center-align Knowledge Base and Content Pipeline text in Quick Actions

2026-02-19T20:32:20.170026Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-13f4-7580-b9be-1fdafc7d1b38
2026-02-19T20:32:20.192713Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1618-77a1-92f5-df1de9ccd739
2026-02-19T20:32:20.215282Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d42e-7da0-b459-4aa12d8ffbd8
2026-02-19T20:32:20.238115Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777e-d15d-7902-a29f-0c4d4fe4e76d
2026-02-19T20:32:20.260509Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c763d-20ca-7cc0-b931-42aa29ac97a0
2026-02-19T20:32:20.282683Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7676-ccfb-7361-a7c4-6d34b228d5c8
2026-02-19T20:32:20.304766Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7634-1501-7182-b207-9bc9189085f6
2026-02-19T20:32:20.327161Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d3a1-79d1-a493-8c2b66806ceb
2026-02-19T20:32:20.349320Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c717b-3d57-79b0-8682-9327a9010540
2026-02-19T20:32:20.371316Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f41d-7b13-b9fe-16450f672c5b
2026-02-19T20:32:20.393631Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7693-3e70-73b3-bc05-e96fc467064b
2026-02-19T20:32:20.415843Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d305-7661-8d92-8e2edebdd26c
2026-02-19T20:32:20.438236Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777d-d1fb-7df3-b096-823f19f5402e
2026-02-19T20:32:20.460895Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7741-5f21-7e31-be30-260a07505b41
2026-02-19T20:32:20.483245Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777e-d072-7c23-a8e6-5c69adb0c215
2026-02-19T20:32:20.505755Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7759-9881-7632-8700-17f26e4f35ba
2026-02-19T20:32:20.528256Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777e-d1a5-77d2-b212-656df95b0c61
2026-02-19T20:32:20.550350Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7740-f577-7f92-ba38-9de9366199e2
2026-02-19T20:32:20.572366Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7793-657e-7273-b097-31825e1be8a2
2026-02-19T20:32:20.594848Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7630-e808-7142-bfa5-68b3e256a07c
2026-02-19T20:32:20.617295Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c76bc-df2f-7121-b7ec-7053747be7ca
2026-02-19T20:32:20.639297Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7631-dee9-78a2-aba4-548762603de4
2026-02-19T20:32:20.661385Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7795-b396-71d2-851e-a136d60f6079
2026-02-19T20:32:20.683504Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c777c-c06c-76d2-872c-9fbaaf703412
2026-02-19T20:32:20.705694Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7799-8e4f-70c1-83e3-d28e57c79014
2026-02-19T20:32:20.727595Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75f1-f518-7f61-8ccc-b8fd80e0dd48
2026-02-19T20:32:20.749442Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c75fb-25a0-7f20-96bd-a6c27340a8b7
2026-02-19T20:32:20.770971Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c7626-f40b-7ee0-91bb-e204a8ca0bfb
2026-02-19T20:32:20.792662Z ERROR codex_core::rollout::list: state db missing rollout path for thread 019c77

- **Priority:** 60
- **Owner:** Fox
- **Category:** design
- **Completed:** 2026-02-19

---

