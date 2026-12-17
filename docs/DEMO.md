# Demo script, video storyboard and pitch outline

The core path was run on the live site on 2026-11-19 through the API (README "Deploy"). **This UI script has not been run end to end yet**: run it for real before every recording or live demo, then write the date and result here. The UI is in Chinese; button names are quoted exactly as they appear, with an English gloss.

## What is real and what is simulated (say this out loud in the demo)

| Real | Simulated (shown with the 模拟 badge) |
| --- | --- |
| Owner sign-in with the Concordium Browser Wallet (signed challenge, checked by the server) | x402 settlement (`sim_` hash, no money moves) |
| Ed25519 verification of agent requests against the registered public key; replay protection (single-use nonce, time window) on the agent API. In the sandbox the server signs with the agent's demo key that it holds; a real agent signs with its own key (README "Deploy" records such a call) | "ZKP" checks (the caller self-reports jurisdiction and age; no zero-knowledge proof) |
| Hash-chained audit ledger and its tamper check | CIS-8004 agent registration (local registry, no contract write) |
| Audit root anchored on Concordium testnet with a `RegisterData` transaction, checked by the server (finalized, right sender, right data) before it gets a CCDScan link | CIS-3 gas sponsorship |

## Before you start (pre-flight)

1. Open https://accordgate.onrender.com/ about 2 minutes before you start. The free service sleeps after 15 minutes idle and the first load takes about a minute.
2. Expect seed data only: state resets after every sleep and redeploy, so anything from an earlier run is gone. That is expected.
3. Concordium Browser Wallet on **testnet**, with the owner account listed in `OWNER_ACCOUNTS` and enough testnet CCD for one `RegisterData` transaction (check the fee in the wallet before approving).
4. Sign in before recording: sidebar button "用 Concordium 钱包登录（所有者）" (sign in with Concordium wallet, owner), then approve in the wallet.
5. Browser zoom 100 %, one tab, notifications off. Keep the wallet popup on the same screen.
6. Fallback if the live site is down: `npm ci`, `npm run build`, then start with `NODE_ENV=production` (README "Run it") and demo on http://localhost:3000.

## Demo script (about 3 minutes)

| # | Tab | Do | Expected |
| --- | --- | --- | --- |
| 1 | 可信 Agent 注册表 (Agent registry) | Open the register form. Fill the name, "归属法人 / 真人主体 *" (legal owner, required) and **"VCDC 企业域名（可选）"** (company domain; new endpoints require it, without it step 3 returns 403). Keep the default spend limits (75 PLT per call, 500 PLT a day). Click "登记到本地注册表" (register in local registry). | A new agent with a `did:ccd:testnet:…` DID and the badge "已验证活跃 (Active)". Point at the 模拟 badge: the CIS-8004 write is simulated. |
| 2 | ZKP 隐私门控策略 (Gate policies) | Click "新增端点" (new endpoint). Fill name and path, set "x402 (EURt)" to a small fee such as 0.5 (above 45, the 5 PLT test call plus the fee exceeds the 50 per-call cap and step 3 returns 403 `BLOCKED_SPENDING_LIMIT`), click "创建门控端点" (create gated endpoint). Then open the new endpoint in the editor and show its defaults: "ZKP 合规司法管辖区白名单" (jurisdiction allow-list: EU, EEA), per-call limit 50, daily cap 500, VCDC domain required. | The new endpoint is listed with those defaults. |
| 3 | 协议交互沙盒 (Protocol sandbox) | Click preset "合规放行 + 402" (compliant + 402). It picks your new agent but a seed endpoint: select **your** endpoint in the second dropdown. Click "执行门控握手请求" (run gated request). | HTTP 402 with an invoice id. The trace shows the Ed25519 check passing (sandbox: server-signed, see table above). |
| 4 | same | Click "模拟支付并重试" (simulated pay and retry). | HTTP 200, tool result shown. The settlement is labelled simulated. |
| 5 | same | Click preset "ZKP 辖区/年龄失败" (jurisdiction/age fail), select your endpoint again, run. | HTTP 403 `BLOCKED_ZKP_FAILED`. |
| 6 | EU AI Act 审计账本 (Audit ledger) | Show the new entries and the chain check. Click "锚定根哈希至 Testnet" (anchor root to testnet) and approve the transaction in the wallet. | A new anchor row whose label starts "钱包上报，服务器未核验：…" (wallet reported, not verified), then "链上 RegisterData（服务器已核验，已最终确认）" (on chain, verified by server, finalized) once the transaction is finalized. Only then a CCDScan link appears; open it. |
| 7 | 可信 Agent 注册表 | On your agent, click "一键吊销权限 (Kill Switch)" (revoke). | Badge "已吊销 (Revoked)". |
| 8 | 协议交互沙盒 | Click preset "已吊销拦截" (revoked block); it picks your revoked agent. Select your endpoint, run. | HTTP 403 `BLOCKED_REVOKED`, and the block is in the audit ledger. |

If something goes differently:
- **Anchor**: if the toast says "钱包只签名了根哈希（未上链，未发交易）", the wallet only signed and nothing went on chain; say so and anchor again. If the row is still not verified after about a minute, the page stops polling; click "重新核验" (re-verify).
- **Circuit breaker**: three failed calls in a row suspend an agent (default threshold 3); after that every call returns 403 `BLOCKED_REVOKED`. A success resets the count. So do not repeat failing runs on your agent before step 8.

Optional extras, only after step 8 (the presets pick the first active seed agent). Run them in this order: "超出单笔限额" (over the per-call limit), "伪造签名拦截" (forged signature), "卡片哈希篡改" (tampered card), and "QPM 突发限流 (429)" (rate-limit burst) last. Each one counts towards the circuit breaker (threshold 3): the third still shows its own 403, but it suspends that seed agent. So before the 429 burst, go to the agent registry and click "恢复活跃 (Activate)" on the suspended agent (it resets the count); otherwise the burst picks the next agent, whose parent is now suspended, and shows 403 `BLOCKED_REVOKED` instead of 429. The 429 burst fills that agent's 60-second rate window, so wait a minute before calling with it again. These are **injected faults** (their checkboxes are labelled 模拟); present them as "this is what the gateway does when…", not as real attacks.

Not in the UI: the replay check. On 2026-11-19 the same signed request sent twice returned 200 then 403 `BLOCKED_REPLAYED` (API call, README "Deploy"). Mention it; do not claim it on screen.

## Video storyboard (target 3:00)

| Time | Shot | Voice-over (key point) |
| --- | --- | --- |
| 0:00–0:20 | Title card, then the overview tab | AI agents now call paid APIs on their own. Companies need to know which agent is calling, whether it may, and keep proof for the EU AI Act. |
| 0:20–0:35 | Wallet sign-in | The compliance officer signs in with the Concordium wallet; no passwords. |
| 0:35–1:00 | Steps 1–2 | Register an agent with a Concordium DID and spend limits; put a gate policy with price, allow-list and limits on an endpoint. |
| 1:00–1:50 | Steps 3–5 | Every call is signed and checked by the gateway: pay-per-call with x402 (simulated here), jurisdiction and age gate (self-reported here, ZKP is the target), blocked when it fails. |
| 1:50–2:30 | Step 6 | Each decision is in a hash chain. One click anchors its root on Concordium testnet; the server checks the transaction before it shows the CCDScan link. |
| 2:30–2:50 | Steps 7–8 | Kill switch: revoke and the very next call is blocked, and that is logged too. |
| 2:50–3:00 | Real vs simulated table, URL, repo | What is real today, what comes next. |

## Pitch outline (6 slides)

1. **Problem**: autonomous agents calling business APIs; no identity, no spend control, no audit trail regulators accept.
2. **Solution**: AccordGate, a gateway in front of the API: identity, policy gate, pay-per-call, tamper-evident audit.
3. **Why Concordium**: identity layer on chain (DIDs, CIS-8004 agent registry, ZK proofs over verified credentials), and a cheap public anchor for the audit root.
4. **Live demo**: the 3-minute script above.
5. **What is real vs simulated**: the table at the top of this file. Be explicit; judges check.
6. **Next**: real ZK proofs from Concordium ID, CIS-8004 registration on chain, real x402 settlement, rate limits on public sign-in (SECURITY S8), persistent storage.
