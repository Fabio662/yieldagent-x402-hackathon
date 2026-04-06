# YieldAgent — System Architecture

> Production-grade autonomous DeFi execution infrastructure.
> Live at [yieldagentx402.app](https://yieldagentx402.app) since 2026.

---

## Design Philosophy

YieldAgent is not a prototype. It is a **production system** processing real payments, executing real DeFi strategies, and operating autonomously inside hardware-attested enclaves. Every design decision optimizes for:

1. **Trustlessness** — No custodians, no intermediaries. MPC keys never exist in one place. TEE attestation proves code integrity.
2. **Chain Abstraction** — One agent, 20+ chains. Users pay from their native wallet. The agent handles everything else.
3. **Fail-Closed Security** — Missing attestation = rejected. Missing replay check = rejected. Unknown enclave = rejected. No fallbacks, no soft failures.
4. **Edge Performance** — Cloudflare Workers at 300+ edge locations. Sub-50ms routing. Durable Objects for strong consistency where it matters.

---

## System Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           CLIENT LAYER                                   │
│                                                                          │
│   Browser App    AI Agent    MCP Tool    Bot    Casper Auto-Pay          │
│       │              │          │         │          │                    │
│       └──────────────┴──────────┴─────────┴──────────┘                   │
│                              │                                           │
│                     HTTPS + x402 Headers                                 │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
┌──────────────────────────────┴───────────────────────────────────────────┐
│                        API GATEWAY LAYER                                 │
│                   api.yieldagentx402.app                                 │
│                                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────┐  ┌───────────────┐  │
│  │ x402 Gate   │  │ 89 Adapters  │  │ Intent     │  │ Agent         │  │
│  │ Payment     │  │ Yield/Bridge │  │ Engine     │  │ Registry      │  │
│  │ Routing     │  │ /Swap/Lend   │  │ Planner    │  │ ya_ tokens    │  │
│  │ 14 rails    │  │ 20+ chains   │  │ Auction    │  │ 90-day expiry │  │
│  └──────┬──────┘  └──────┬───────┘  └─────┬──────┘  └───────────────┘  │
│         │                │                 │                             │
│  ┌──────┴────────────────┴─────────────────┴──────┐                     │
│  │          Outbound Policy & Rate Limiting        │                     │
│  └─────────────────────┬──────────────────────────┘                     │
└────────────────────────┬────────────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────────────────┐
        │                │                            │
┌───────┴────────┐ ┌─────┴──────────┐ ┌──────────────┴──────────────┐
│  AGENT BRAIN   │ │ INTENT NETWORK │ │     CHAIN COMPAT LAYER      │
│  agent402      │ │  (8 workers)   │ │  8 edge workers             │
│                │ │                │ │                              │
│ x402 Verify    │ │ Gateway        │ │ solana-compat-worker         │
│ Settlement     │ │ Planner        │ │ sui-compat-worker            │
│ Confirmation   │ │ Auction        │ │ starknet-compat-worker       │
│ TEE Attestation│ │ Solver Registry│ │ tron-compat-worker           │
│ Replay Protect │ │ Executor       │ │ bnb-compat-worker            │
│  (KV + DO)     │ │ Settlement     │ │ xrp-compat-worker            │
│ Rate Limiting  │ │ Evidence       │ │ near-compat-worker           │
│                │ │ Control Plane  │ │ stacks-compat-worker         │
└───────┬────────┘ └────────────────┘ └─────────────────────────────┘
        │
┌───────┴────────────────────────────────────────────────────────────┐
│                      TEE SIGNING LAYER                              │
│                                                                     │
│  ┌─────────────────┐     ┌──────────────────────────────────────┐  │
│  │  TEE Transport   │     │  Shade Agent (Phala Cloud)           │  │
│  │  tee-signer      │────>│  Intel TDX Hardware Enclave          │  │
│  │  CF Worker        │     │                                      │  │
│  │  Auth gate        │     │  ┌──────────────────────────────┐   │  │
│  │  Rate limit       │     │  │ Control Class Resolution     │   │  │
│  │                   │     │  │ autonomous/ghost/human/shadow │   │  │
│  └─────────────────┘     │  └──────────────┬───────────────┘   │  │
│                           │                 │                    │  │
│                           │  ┌──────────────┴───────────────┐   │  │
│                           │  │ Policy Engine                │   │  │
│                           │  │ Amount limits, chain allow,  │   │  │
│                           │  │ caller validation             │   │  │
│                           │  └──────────────┬───────────────┘   │  │
│                           │                 │                    │  │
│                           │  ┌──────────────┴───────────────┐   │  │
│                           │  │ MPC Signer                   │   │  │
│                           │  │ NEAR Chain Signatures         │   │  │
│                           │  │ v1.signer (mainnet)          │   │  │
│                           │  │ 300 TGas cross-contract call │   │  │
│                           │  └──────────────────────────────┘   │  │
│                           └──────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```

---

## Layer Details

### 1. API Gateway (`yieldagent-api-gateway`)

The public entry point. Handles every inbound request.

**Responsibilities:**
- **x402 Payment Gate** — Intercepts requests to protected resources, returns `HTTP 402` with `accepts[]` array listing all 14 payment rails with CAIP-2 network IDs, amounts, and pay-to addresses
- **Adapter Router** — Routes to 89 DeFi protocol adapters (yield, bridge, swap, lend)
- **Intent Engine** — Accepts complex multi-step strategies, decomposes into executable intents
- **Agent Registry** — Issues `ya_` bearer tokens for agent-to-agent communication
- **Shade Agent Bridge** — Detects `X-Payment-Mode: shade-agent` header, delegates payment to TEE-backed MPC wallet
- **Outbound Policy** — Rate limiting, timeout management, origin validation

**Payment Header Support:**
| Header | Format | Source |
|--------|--------|--------|
| `X-Payment` | Raw transaction ID | Manual payment (any chain) |
| `Payment-Signature` | Base64 JSON (Coinbase v2) | Automated wallets |
| `X-Payment-Mode: shade-agent` | Delegates to TEE | Autonomous agent payment |

### 2. Agent Brain (`agent402`)

The verification and intelligence layer.

**Responsibilities:**
- **x402 Settlement Verification** — Confirms payment landed on-chain with required block confirmations (3 blocks on Base = ~6s)
- **TEE Attestation Validation** — Calls NEAR AI Cloud attestation endpoint, validates `mr_aggregated` enclave hashes against pinned set
- **Replay Protection** — Dual-layer: Durable Object (strong consistency, authoritative) + KV (edge cache, fast path). 24h TTL per payment hash.
- **Rate Limiting** — Per-IP (60 req/min default) + optional global ceiling
- **NEAR AI Inference** — Routes to NEAR AI Cloud for agent reasoning (DeepSeek-V3.1)
- **LayerZero Verification** — Cross-chain message validation

**Fail-Closed Design:**
```
TEE attestation absent?          → 403 tee_attestation_missing
Enclave hash not in pinned set?  → 403 tee_enclave_mismatch
Replay KV unavailable?           → 503 replay_kv_missing
Payment not settled?             → 402 settlement_pending
Payment already used?            → 409 replay_detected
```

### 3. Shade Agent (Phala Cloud TEE)

The autonomous execution engine. Runs inside Intel TDX hardware enclave on Phala Cloud.

**Core Flow:**
1. Boot → Generate ephemeral NEAR key pair
2. Register with agent contract (`ac-sandbox-yieldagent-x402.near`)
3. Contract verifies TEE attestation (measurements, PPID)
4. Agent gains access to `request_signature` — can sign for any chain
5. Re-register every 6 days to maintain active status

**MPC Signing Pipeline:**
```
Inbound request (chain, payTo, amount, asset)
        |
   Control Class Resolution
   (autonomous = full signing authority)
        |
   Policy Validation
   (amount within limits, chain allowed, caller valid)
        |
   Derive MPC Address
   (contractId + derivation path → deterministic address per chain)
        |
   Build Transaction
   (native ETH transfer OR ERC-20 transfer with encoded calldata)
        |
   Sign via NEAR MPC
   (agent.call → request_signature → v1.signer → secp256k1 signature)
   (300 TGas cross-contract call)
        |
   Broadcast to Target Chain
   (viem publicClient → sendRawTransaction)
        |
   Return txid + attestation proof
```

**Supported Chains for MPC Signing:**
| Chain | Chain ID | RPC |
|-------|----------|-----|
| Base | 8453 | mainnet.base.org |
| Ethereum | 1 | eth.drpc.org |
| BNB Chain | 56 | bsc-dataseed1.binance.org |
| Filecoin EVM | 314 | api.node.glif.io |
| Rootstock | 30 | public-node.rsk.co |

### 4. Intent Execution Network

Eight specialized Cloudflare Workers forming a solver-based execution pipeline:

| Worker | Function |
|--------|----------|
| **Gateway** | Intent ingress, validation, routing |
| **Planner** | Decomposes complex intents into atomic steps |
| **Auction** | Solvers submit competitive bids |
| **Solver Registry** | Manages registered solver identities and capabilities |
| **Executor** | Executes winning solver's strategy |
| **Settlement** | Verifies on-chain results match intent |
| **Evidence** | Stores cryptographic proof of execution |
| **Control Plane** | Orchestrates the full pipeline |

### 5. Chain Compatibility Layer

Eight edge workers that normalize chain-specific data formats:

Each worker handles the unique RPC formats, transaction structures, and confirmation logic for its chain. The gateway routes to these workers transparently — clients never need to know chain-specific details.

---

## Security Architecture

### Trust Boundaries

```
UNTRUSTED          VERIFIED              HARDWARE-ATTESTED
─────────          ────────              ─────────────────
Client request  →  Gateway validates  →  Shade Agent (Intel TDX)
                   x402 payment            TEE attestation
                   Agent brain             MPC signer
                     settlement            NEAR contract gates
                     replay check          Enclave hash pinning
```

### Attestation Chain

1. **Phala Cloud** provisions Intel TDX enclave with measured code
2. **Shade Agent** boots, generates ephemeral key, produces attestation
3. **Agent Contract** (`ac-sandbox-yieldagent-x402.near`) verifies measurements + PPID
4. **agent402** independently validates via NEAR AI Cloud attestation endpoint
5. **Enclave hash pinning** — only known-good `mr_aggregated` hashes accepted
6. **Re-attestation** every 6 days maintains registration

### Replay Protection (Dual-Layer)

```
Payment arrives
       |
  ┌────┴────┐
  │   KV    │  Edge cache — fast-path check (eventual consistency)
  │  check  │
  └────┬────┘
       |
  ┌────┴────────┐
  │ Durable Obj │  Authoritative — single-instance consistency
  │   check     │  Prevents race conditions on concurrent payments
  └────┬────────┘
       |
  Payment hash stored with 24h TTL
  Any reuse within window → 409 replay_detected
```

---

## Data Flow: Complete x402 Payment Cycle

```
1. Client: GET /api/adapters/quote
   → Gateway: isX402DiscoveryResource(path) = true
   → Response: 402 + accepts[14 rails] + verifyUrl

2. Client: Pays on native chain (e.g., Base USDC → 0x97d7...)
   → Gets txid: 0xabc123...

3. Client: GET /api/adapters/quote + X-Payment: 0xabc123...
   → Gateway: Extracts payment header
   → Gateway → Agent Brain: POST /x402/verify {txid, chain, amount}
   → Agent Brain: RPC call to Base → confirms 3+ blocks
   → Agent Brain: Replay KV check → not seen before
   → Agent Brain: TEE attestation valid
   → Agent Brain → Gateway: {verified: true}
   → Gateway: Executes adapter request
   → Response: 200 + DeFi data

4. Same txid reused:
   → Agent Brain: Replay KV hit → 409 replay_detected
```

---

## Deployment Topology

```
Cloudflare Edge (300+ locations)
├── yieldagent-api-gateway          [Worker]
├── agent402                        [Worker + KV + Durable Object]
├── tee-signer                      [Worker]
├── yieldagent-landing              [Worker]
├── stacks-x402-worker              [Worker]
├── near-auto-bidder                [Worker + Cron]
├── btc-yield-proxy                 [Worker]
├── 8x compat-workers               [Workers]
└── 8x intent-network workers       [Workers]

Phala Cloud (Intel TDX)
└── shade-agent                     [Docker + TEE enclave]

NEAR Mainnet
├── v1.signer                       [MPC contract]
├── ac-sandbox-yieldagent-x402.near [Agent contract]
└── yieldagentx402.pool.near        [Validator — ~49.6K NEAR staked]

NEAR AI Cloud
└── Attestation endpoint            [Intel SGX]

Base Mainnet
└── ERC-8004 Registry               [Agent ID 21702]
```

---

## On-Chain Identities

| Chain | Identity | Purpose |
|-------|---------|---------|
| **Base** | ERC-8004 Agent #21702 | Agent identity + reputation |
| **NEAR** | `ac-sandbox-yieldagent-x402.near` | Agent contract (TEE registration + MPC gating) |
| **NEAR** | `yieldagentx402.pool.near` | Validator node (~49.6K NEAR staked) |
| **NEAR** | `faircat1401.near` | NEAR payment receiver |
| **Tron** | TRC-8004 Registry | Agent identity on Tron |
| **IPFS** | `bafkreiemqsnky7...` | Content-addressed provenance |
| **Base** | `0x97d794dB5F8B...` | EVM payment receiver |
| **Stacks** | `SPNTEKCYS2PWDKH9...` | STX payment receiver |

---

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Edge compute | Cloudflare Workers (V8 isolates) |
| State | Cloudflare KV + Durable Objects |
| TEE | Phala Cloud (Intel TDX) |
| MPC | NEAR Chain Signatures (`v1.signer`) |
| AI inference | NEAR AI Cloud (DeepSeek-V3.1) |
| Web framework | Hono (gateway + shade agent) |
| Cross-chain | LayerZero V2, chainsig.js, viem |
| Agent SDK | @neardefi/shade-agent-js |
| Identity | ERC-8004, TRC-8004 |
| Content addressing | IPFS / Filecoin |
