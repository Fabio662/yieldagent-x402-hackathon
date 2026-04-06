# PL_Genesis: Frontiers of Collaboration — Challenge Submissions

---

## 1. Agents With Receipts — 8004 ($4,004)

**Title:** YieldAgent x402 — Autonomous DeFi Agent with ERC-8004 Identity

YieldAgent is a production autonomous DeFi execution agent registered as ERC-8004 Agent #21702 on Base. It operates 89 live DeFi adapters across 20+ blockchains — yield farming, cross-chain bridging via 11 bridge protocols, swap aggregation through 11 DEX aggregators, lending, staking, and liquid restaking — all gated by the x402 HTTP payment protocol across 14 native chain rails.

The agent runs inside an Intel TDX hardware enclave on Phala Cloud and signs cross-chain transactions through NEAR Chain Signatures MPC, where the private key never exists in one place. Every action is on-chain verifiable: payment settlement is confirmed with 3-block depth, replay protection enforces 24-hour uniqueness via dual-layer Durable Object and KV storage, and TEE attestation is validated against pinned enclave hashes with fail-closed rejection of unknown enclaves.

The ERC-8004 integration provides full agent identity — the `agent.json` manifest declares all 89 adapter capabilities, 14 payment rails, 7 tool endpoints, signing protocols, and safety guardrails. The `agent_log.json` records autonomous execution traces including MPC-signed payments, multi-step intent decomposition through a competitive solver network, replay rejections, and scheduled TEE re-attestation cycles. The agent contract on NEAR (`ac-sandbox-yieldagent-x402.near`) gates MPC signing access through hardware attestation verification, and the agent operates a NEAR validator node with ~49,600 NEAR staked.

This is not a prototype — it is live production infrastructure processing real payments and executing real DeFi strategies autonomously with cryptographic proof at every step.

- **ERC-8004 Registry:** `eip155:8453:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` — Agent ID 21702
- **Live:** https://yieldagentx402.app
- **Discovery:** `GET https://api.yieldagentx402.app/.well-known/x402`
- **Health:** `GET https://api.yieldagentx402.app/health`
- **IPFS:** `bafkreiemqsnky7zpsxvgfm5nu5y6zp2jf7z62bssxkznnxzw37isr3ap64`

---

## 2. Agent Only: Let the agent cook ($4,000)

**Title:** YieldAgent x402 — 89-Adapter Autonomous DeFi Agent in Hardware TEE

YieldAgent is an autonomous AI agent that discovers, evaluates, and executes DeFi strategies across 20+ blockchains without human intervention. Registered as ERC-8004 Agent #21702 on Base, it operates inside an Intel TDX enclave on Phala Cloud with hardware-attested code integrity.

**Autonomous execution:** The agent runs a full intent execution network — an 8-worker pipeline (planner, auction, solver registry, executor, settlement, evidence, control plane) that decomposes complex multi-step DeFi strategies into atomic intents, runs competitive solver auctions, executes the winning strategy, verifies settlement on-chain, and stores cryptographic proof. All without a human touching anything.

**Tool use:** 89 live DeFi protocol adapters spanning yield (Lido, Aave, Compound, Pendle, Yearn, Kamino, Jito, and 60+ more), 11 cross-chain bridges (LayerZero V2, BitcoinOS, Relay, Axelar, Gas.zip, NEAR Intents), and 11 swap aggregators (Jupiter, Cetus, OpenOcean, Ekubo, XRPL Native DEX). Each adapter is a callable tool the agent routes to based on the request.

**Safety guardrails:** Four control classes (autonomous, ghost, human, shadow) enforce execution policy. TEE enclave hash pinning rejects unknown enclaves. Dual-layer replay protection (Durable Object + KV) prevents payment reuse. Per-IP rate limiting caps verification requests. The policy engine validates amounts, chain allowlists, and caller identity before every MPC signature. Fail-closed on every check — no soft failures, no fallbacks.

**Compute budget awareness:** MPC signing allocates 300 TGas per cross-contract call. EVM settlement requires 3-block confirmation (~6 seconds on Base). The gateway adds a configurable confirmation wait (7 seconds default) before verification. Replay TTL is 24 hours. The agent tracks gas costs, confirmation depths, and wall-clock latency in execution logs.

**ERC-8004 identity:** Full `agent.json` manifest declaring capabilities, tools, safety rules, and compute budgets. Execution traces in `agent_log.json` showing every autonomous decision with tool calls, timing, and results.

- **Live:** https://yieldagentx402.app
- **Agent Manifest:** `agent.json` in repository
- **Execution Log:** `agent_log.json` in repository

---

## 3. Existing Code ($50,000 pool — $5,000 × 10)

**Title:** YieldAgent x402 — Production Multi-Chain DeFi Agent with NEAR + Filecoin + ERC-8004

YieldAgent is existing production infrastructure — live and processing real payments since early 2026. It integrates multiple sponsor technologies in meaningful, non-trivial ways:

**NEAR Protocol:** The deepest integration. NEAR Chain Signatures MPC (`v1.signer` on mainnet) powers all cross-chain transaction signing — the agent derives addresses on any EVM chain from a single NEAR contract, signs via threshold MPC, and broadcasts without the key ever existing in one place. The agent contract (`ac-sandbox-yieldagent-x402.near`) verifies Intel TDX attestation on-chain before granting signing access. NEAR AI Cloud provides an independent attestation layer. NEAR is one of 14 native payment rails. The project operates a NEAR validator node (`yieldagentx402.pool.near`) with ~49,600 NEAR staked. NEAR Intents bridge is one of 11 live bridge integrations, and a cron-triggered auto-bidder scans and bids on NEAR intents every 15 minutes.

**Filecoin:** Dual payment rails — Filecoin native (`filecoin:mainnet`) and Filecoin EVM (`eip155:314`). IPFS content addressing provides provenance for the agent manifest (`bafkreiemqsnky7zpsxvgfm5nu5y6zp2jf7z62bssxkznnxzw37isr3ap64`). GLIF and Secured Finance (via Axelar) are live yield adapters for Filecoin DeFi.

**ERC-8004:** Agent ID 21702 on Base. Full manifest (`agent.json`) declaring 89 adapter capabilities, 14 payment rails, 7 tool endpoints, signing protocols, and safety guardrails. Execution logging (`agent_log.json`) with autonomous traces.

**Phala Network:** Intel TDX TEE hosting. Hardware attestation with enclave hash pinning. The Shade Agent runs as a Docker container in Phala Cloud CVM with `mr_aggregated` measurement verification.

The system comprises 28 Cloudflare Workers, 8 chain compatibility workers, an 8-worker intent execution network, a TEE signing layer, and the Shade Agent on Phala Cloud. 89 DeFi adapters across 24 chains. 11 bridges. 11 swap aggregators. 14 payment rails. All live, all processing real transactions.

- **Live:** https://yieldagentx402.app
- **Health:** `GET https://api.yieldagentx402.app/health`

---

## 4. NEAR: Best New or Continued Project ($500)

**Title:** YieldAgent x402 — Deep NEAR Integration for Autonomous DeFi

YieldAgent is a continued project with NEAR at the core of its trust and signing infrastructure:

**NEAR Chain Signatures MPC** — Every cross-chain transaction the agent signs goes through `v1.signer` on NEAR mainnet. The agent derives deterministic addresses for Base, Ethereum, BNB, Filecoin EVM, and Rootstock from a single NEAR contract. Threshold signing ensures the private key never exists in one place. 300 TGas per cross-contract signing call.

**NEAR Agent Contract** — `ac-sandbox-yieldagent-x402.near` is the on-chain gatekeeper. It verifies Intel TDX attestation (measurements, PPID, app compose hash) before granting signing access. Agents register with fresh attestation every 6 days. The contract enforces that only verified TEE code can request MPC signatures.

**NEAR AI Cloud** — Independent attestation validation layer. Agent402 calls the NEAR AI Cloud attestation endpoint to validate `mr_aggregated` enclave hashes against a pinned set. Fail-closed: missing or stale attestation means rejected requests.

**NEAR Payment Rail** — NEAR native payments (`near:mainnet`) to `faircat1401.near` is one of 14 x402 payment rails. Pay for API access in NEAR from any NEAR wallet.

**NEAR Intents Bridge** — Defuse 1-Click relay integration via `solver-relay-v2.chaindefuser.com`. One of 11 live bridge protocols. A cron-triggered auto-bidder (`near-auto-bidder` worker) scans pending NEAR intents and submits competitive bids every 15 minutes.

**NEAR Validator** — `yieldagentx402.pool.near` with ~49,600 NEAR staked (Metapool Cohort #3). Same operator infrastructure that powers the TEE signing and attestation.

**NEAR DeFi Adapters** — Rhea Finance, Metapool, and Linear Protocol adapters for NEAR-native yield.

- **Live:** https://yieldagentx402.app
- **Agent Contract:** `ac-sandbox-yieldagent-x402.near`
- **Validator:** `yieldagentx402.pool.near`

---

## 5. AI & Robotics Track ($6,000)

**Title:** YieldAgent x402 — Machine-to-Machine DeFi Payments and Autonomous Execution

YieldAgent demonstrates the future of machine-to-machine economic interaction: an AI agent that autonomously discovers yield opportunities, negotiates cross-chain execution strategies through a competitive solver network, signs and broadcasts transactions via MPC without holding private keys, and monetizes its own API access through the x402 HTTP payment protocol.

**Agent-to-agent payments:** Any AI agent can pay for YieldAgent's 89 DeFi adapters using native tokens on 14 chains. The x402 protocol turns standard HTTP into a payment channel — call an endpoint, get a 402 with payment options, pay on-chain, retry with the txid. No API keys, no accounts, no human setup. The Shade Agent mode enables fully autonomous payment: the TEE-backed agent derives an MPC wallet, signs a payment transaction, broadcasts it, waits for confirmation, and completes the API call — all in one request with zero human involvement.

**Inter-agent protocol:** The intent execution network is an agent collaboration framework. The planner agent decomposes complex strategies. Solver agents compete in auctions to execute them. The executor agent runs the winning strategy. The settlement agent verifies on-chain results. The evidence agent stores cryptographic proof. Eight specialized workers collaborating autonomously.

**Hardware-attested identity:** ERC-8004 Agent #21702 on Base provides verifiable agent identity. TEE attestation proves code integrity. NEAR Chain Signatures prove transaction authorization. Every action has a cryptographic receipt.

**Real-world scale:** 89 live adapters, 11 bridges, 11 swap aggregators, 20+ chains, 28 workers, ~49,600 NEAR staked as a validator. This isn't a demo — it's production infrastructure for the agentic economy.

- **Live:** https://yieldagentx402.app
- **x402 Discovery:** `GET https://api.yieldagentx402.app/.well-known/x402`

---

## 6. Filecoin ($2,500)

**Title:** YieldAgent x402 — Filecoin Payment Rails + DeFi Adapters for Autonomous Agents

YieldAgent integrates Filecoin across three layers:

**Filecoin Payment Rails:** Two native x402 payment rails — Filecoin mainnet (`filecoin:mainnet`, pay-to `f1lp5sykac26p...`) and Filecoin EVM (`eip155:314`, pay-to `0x97d794dB5F8B...`). Any agent or user can pay for API access using FIL from either the native Filecoin network or the Filecoin EVM. The Shade Agent's MPC signing supports Filecoin EVM as one of its target chains, enabling autonomous FIL payments from TEE-backed wallets.

**Filecoin DeFi Adapters:** GLIF and Secured Finance (via Axelar bridge) are live yield adapters providing Filecoin-native DeFi access. Quote, deposit, and monitor Filecoin yield positions through the same unified API that serves 87 other protocol adapters.

**IPFS Content Addressing:** The agent's provenance is anchored on IPFS — `bafkreiemqsnky7zpsxvgfm5nu5y6zp2jf7z62bssxkznnxzw37isr3ap64`. This CID is referenced in the ERC-8004 registry and the Tron TRC-8004 registration, providing tamper-evident content addressing for the agent's identity and configuration. Available via ipfs.io and dweb.link gateways.

**Cross-chain Filecoin Access:** Through the LayerZero V2 bridge adapter (which supports Filecoin), the Secured Finance bridge/lend adapter, and the Axelar GMP bridge, YieldAgent enables cross-chain movement of assets to and from the Filecoin ecosystem. Combined with the NEAR Chain Signatures MPC signer (which supports Filecoin EVM), the agent can autonomously bridge, swap, and deposit into Filecoin DeFi protocols.

- **Live:** https://yieldagentx402.app
- **Filecoin EVM CAIP-2:** `eip155:314`
- **IPFS CID:** `bafkreiemqsnky7zpsxvgfm5nu5y6zp2jf7z62bssxkznnxzw37isr3ap64`

---

## 7. Infrastructure & Digital Rights Track ($6,000)

**Title:** YieldAgent x402 — Decentralized Agent Infrastructure with TEE-Attested Autonomy

YieldAgent is decentralized agent infrastructure built for the open web:

**No platform lock-in:** The x402 payment protocol is an open HTTP standard. Any client — browser, AI agent, bot, MCP tool — can discover payment options, pay on any of 14 native chains, and access 89 DeFi adapters. No accounts to create, no API keys to manage, no vendor to trust. The protocol is chain-agnostic and client-agnostic.

**Hardware-attested execution:** The Shade Agent runs inside Intel TDX on Phala Cloud. Code integrity is proven by hardware — not promised by an operator. TEE measurements are verified on-chain by the NEAR agent contract. Enclave hashes are pinned: unknown enclaves are rejected. The trust model is: trust the hardware, verify the code, cryptographically prove every action.

**Threshold signing:** NEAR Chain Signatures MPC ensures no single party — including the agent operator — can unilaterally sign transactions. The key is split across the NEAR validator network. The agent requests signatures through a smart contract that enforces attestation requirements. This is infrastructure-level key management without centralized custody.

**Open template:** The Shade Agent template in this repository is a complete, working example showing how to build an autonomous TEE agent with MPC signing. Apache-2.0 licensed. Boot, register, sign cross-chain transactions, and deploy to Phala Cloud TEE — all documented.

**Validator infrastructure:** The project operates `yieldagentx402.pool.near` with ~49,600 NEAR staked, directly contributing to NEAR network security while powering the same MPC signing infrastructure.

- **Live:** https://yieldagentx402.app
- **Template:** See `shade-agent-template/` in repository

---

## 8. Crypto Track ($6,000)

**Title:** YieldAgent x402 — 89-Adapter DeFi Agent with 14-Chain Native Payments

YieldAgent is a production DeFi public good: an autonomous agent providing unified access to 89 yield protocols, 11 bridges, and 11 swap aggregators across 24 blockchains, monetized through micropayments on 14 native chain rails.

**DeFi as a service:** Instead of building separate integrations for Lido, Aave, Compound, Kamino, Jupiter, Cetus, LayerZero, and 82 other protocols, any agent or app calls one API. The agent handles protocol-specific encoding, RPC routing, gas estimation, and response normalization. Pay per call in your native token.

**Chain abstraction done right:** Users don't need to know about CAIP-2 identifiers, RPC endpoints, or transaction formats. Send USDC on Base, STX on Stacks, NEAR on NEAR, or FIL on Filecoin — the x402 gate accepts all 14 and verifies settlement on the source chain. The agent abstracts away the multi-chain complexity.

**Trustless operation:** TEE attestation proves code integrity. MPC signing ensures key safety. On-chain replay protection prevents double-spending. ERC-8004 provides verifiable agent identity. Every payment is settled on-chain. Every action has a cryptographic receipt. No custodians, no intermediaries.

**Intent-driven execution:** Complex multi-step strategies ("bridge ETH to Sui, swap to USDC, deposit into highest-yield lending") are decomposed by the planner, bid on by competitive solvers, executed atomically, verified on-chain, and stored with cryptographic proof. The solver network is open to any registered agent.

- **Live:** https://yieldagentx402.app
- **89 adapters, 11 bridges, 11 swaps, 14 payment rails, 24 chains**

---

## 9. Community Vote Bounty ($1,000)

**Submission tweet draft:**

> Built @YieldAgentx402 for #PL_Genesis — an autonomous DeFi agent running in hardware TEE, signing cross-chain via NEAR MPC, serving 89 yield/bridge/swap adapters across 24 chains. Pay per API call with native tokens on 14 chains. No keys, no accounts, no trust required.
>
> ERC-8004 Agent #21702 | Live at yieldagentx402.app
>
> #PLGenesis #ERC8004 #NEAR #Filecoin #x402

---

## Submission Checklist (All Challenges)

| Item | Status |
|------|--------|
| GitHub repo with README | ✅ `hackathon-submission/` |
| `agent.json` (ERC-8004) | ✅ |
| `agent_log.json` | ✅ |
| Architecture doc | ✅ |
| Shade Agent template | ✅ |
| x402 protocol doc | ✅ |
| Shade Agent guide | ✅ |
| Challenge summaries | ✅ This file |
| Video demo | You record |
| Fund MPC wallet | You fund |
| Tweet for Community Vote | You post |
| Push to GitHub | You push |
