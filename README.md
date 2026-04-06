# YieldAgent — Autonomous DeFi Execution Agent

> PL_Genesis: Frontiers of Collaboration Hackathon Submission

**Live:** [yieldagentx402.app](https://yieldagentx402.app) | **ERC-8004 ID:** `21702` on Base | **IPFS:** `bafkreiemqsnky7zpsxvgfm5nu5y6zp2jf7z62bssxkznnxzw37isr3ap64`

---

## What It Does

YieldAgent is an **autonomous AI agent** that discovers, evaluates, and executes DeFi strategies across 20+ blockchains — yield farming, bridging, swapping, lending, staking, and liquid restaking — all from a single unified interface. It runs inside a **hardware-attested TEE** (Intel TDX via Phala Cloud), signs cross-chain transactions through **NEAR Chain Signatures MPC**, and settles everything on-chain with cryptographic proof.

**89 live DeFi adapters. 11 cross-chain bridges. 11 swap aggregators. 14 native payment rails. Zero human intervention required.**

---

## Core Capabilities

### Yield Discovery & Execution
The agent continuously scans DeFi protocols across every major chain, compares APYs, evaluates risk, and executes optimal yield strategies autonomously. It doesn't just find rates — it builds the full transaction pipeline: quote, approve, deposit, monitor, rebalance.

### Cross-Chain Bridging (11 Live Bridges)
| Bridge | Protocol | Chains |
|--------|----------|--------|
| **LayerZero V2** | Omnichain messaging | ETH, Base, Arbitrum, Optimism, Polygon, BNB, Avalanche, Solana, Filecoin |
| **BitcoinOS** | Bitcoin zk-rollup | BTC <> EVM — trustless zero-knowledge proofs |
| **Charms** | Bitcoin 1-click bridge | BTC <> multi-chain |
| **NEAR Intents** | Defuse 1-Click relay | Multi-chain swap/bridge via solver network |
| **Relay** | Cross-chain relayer | ETH, Base, Arbitrum, Optimism, Polygon, Zora + EVM L2s |
| **Gas.zip** | Gas refuel | 130+ chains — fund gas on any destination |
| **Axelar** | GMP bridge | ETH, Base, Arbitrum, Optimism, Polygon, Avalanche, BNB |
| **Rubic** | Aggregator bridge | Multi — routes via LayerZero, Stargate, etc. |
| **Secured Finance** | Filecoin bridge/lend | Filecoin <> EVM |
| **Navi** | Sui liquidity bridge | Sui ecosystem |
| **Rhea Finance** | NEAR bridge routes | Rainbow Bridge, Allbridge |

### Swap Aggregation (11 Live Aggregators)
AllBridge, Jupiter (Solana), Cetus (Sui), Rubic (Multi), OpenOcean (EVM), SunSwap (Tron), ALEX (Stacks), Bitflow sBTC (Stacks), Ekubo (Starknet), XRPL Native DEX, Hermetica (Stacks)

### Yield Protocols (67 Live Adapters)

| Chain | Protocols |
|-------|----------|
| **Ethereum** | Lido, Rocket Pool, Mantle, FraxETH, Swell, Renzo, EtherFi, EigenLayer, bETH |
| **EVM / Multi** | Aave, Compound V3, Euler, Silo, Pendle, Yearn, Beefy, Curve, Convex, Ethena, Usual, Bedrock, Solv, Katana, TheVault |
| **Stacks** | Zest, Hermetica, LISA, StackingDAO, ALEX, Velar, Arkadiko |
| **Solana** | Kamino, Jupiter, Marinade, Jito |
| **Sui** | Suilend, Navi, Scallop, Volo, Haedal, Cetus |
| **NEAR** | Rhea, Metapool, Linear |
| **Bitcoin L2** | Babylon, BitcoinOS, Charms, BOB, Citrea, Bitlayer, Bouncebit, Rootstock, Sovryn |
| **Starknet** | Endur, Vesu, Troves |
| **Injective** | Injective Lending, Hydro, Mito, Helix |
| **Cosmos** | Osmosis, Stride |
| **Tron** | JustLend, SunSwap |
| **BNB/BSC** | Venus, PancakeSwap |
| **XRP** | Sologenic, XRPL AMM |
| **Flare** | Firelight, EarnXRP, Morpho Flare |
| **Sei** | Clovis, YEI, Rubicon |
| **Filecoin** | GLIF, Secured (Axelar) |
| **Avalanche** | BENQI |
| **Aptos** | Amnis |
| **TON** | TONYield |
| **Hyperliquid** | Hyperliquid Vaults |

**Live count:** `GET https://api.yieldagentx402.app/health` -> `summary.adapters.total`

### Intent Execution Network
Beyond individual adapters, YieldAgent runs a full **intent execution network** — a pipeline of specialized workers that decompose complex multi-step DeFi strategies into executable intents:

```
User Intent: "Move 1 ETH from Ethereum to Sui and deposit into highest-yield lending"
        |
   ┌────┴────┐
   | Planner  |  Decomposes intent into steps
   └────┬────┘
        |
   ┌────┴────┐
   | Auction  |  Solvers bid on execution
   └────┬────┘
        |
   ┌────┴────────┐
   | Solver Reg.  |  Registered solvers compete
   └────┬────────┘
        |
   ┌────┴────┐
   | Executor |  Executes winning strategy
   └────┬────┘
        |
   ┌────┴──────┐
   | Settlement |  Verifies on-chain results
   └────┬──────┘
        |
   ┌────┴────┐
   | Evidence  |  Stores proof of execution
   └─────────┘
```

### x402 Payment Protocol (14 Native Chains)
All API access is gated by the **x402 HTTP payment protocol** — pay-per-call in native tokens from any chain. No accounts, no API keys, no staking.

| Network | Asset | CAIP-2 |
|---------|-------|--------|
| **Base** | USDC + ETH | `eip155:8453` |
| **Ethereum** | USDC | `eip155:1` |
| **Stacks** | STX | `stacks:mainnet` |
| **NEAR** | NEAR | `near:mainnet` |
| **Solana** | USDC | `solana:mainnet` |
| **BNB Chain** | BNB | `eip155:56` |
| **Sui** | SUI | `sui:mainnet` |
| **Tron** | USDT | `tron:mainnet` |
| **XRP Ledger** | XRP | `xrpl:mainnet` |
| **Starknet** | ETH | `starknet:mainnet` |
| **Rootstock** | RUSDT | `eip155:30` |
| **Filecoin** | FIL | `filecoin:mainnet` |
| **Filecoin EVM** | FIL | `eip155:314` |

**Discovery:** `GET https://api.yieldagentx402.app/.well-known/x402`

---

## Architecture

```
                         Client (browser / AI agent / bot)
                                    |
                    ┌───────────────┴───────────────┐
                    |       API Gateway              |
                    |   89 adapters · x402 gate      |
                    |   intent engine · agent reg     |
                    └───────────────┬───────────────┘
                                    |
          ┌─────────────────────────┼─────────────────────────┐
          |                         |                         |
   ┌──────┴──────┐         ┌───────┴───────┐         ┌───────┴───────┐
   | Agent Brain  |         | Intent Network |         | Compat Workers|
   | (agent402)   |         | (8 workers)    |         | (8 chains)    |
   | x402 verify  |         | planner/auction|         | edge adapters |
   | settlement   |         | solver/executor|         | chain-specific|
   | TEE attest   |         | settlement     |         | transforms    |
   | replay prot. |         | evidence       |         |               |
   └──────┬──────┘         └───────────────┘         └───────────────┘
          |
   ┌──────┴──────┐
   | Shade Agent  |
   | (Phala TEE)  |
   | Intel TDX    |
   | MPC signing  |
   | control class|
   └──────┬──────┘
          |
   NEAR MPC (v1.signer)
   key never leaves MPC network
```

### Worker Fleet

**Public Fleet (yieldagentx402.app)**

| Worker | Domain | Role |
|--------|--------|------|
| yieldagent-api-gateway | api.yieldagentx402.app | Public API, 89 adapters, x402 gate, intents |
| agent402 | agent.yieldagentx402.app | Payment verification, TEE attestation, settlement |
| shade-agent | Phala Cloud TEE | Autonomous signing, MPC, policy enforcement |
| tee-signer | tee-signer.yieldagentx402.app | TEE transport + auth gate |
| yieldagent-landing | yieldagentx402.app | Landing page + docs |
| stacks-x402-worker | stacks.yieldagentx402.app | Stacks-native x402 |
| near-auto-bidder | cron (15 min) | NEAR intent auto-bidder |
| 8x compat-workers | {chain}-compat.yieldagentx402.app | Solana, Sui, Starknet, Tron, BNB, XRPL, NEAR, Stacks |

**Intent Execution Network**

| Worker | Role |
|--------|------|
| yieldagent-gateway | Intent ingress + routing |
| yieldagent-planner | Strategy decomposition |
| yieldagent-auction | Solver bidding |
| yieldagent-solver-registry | Solver management |
| yieldagent-executor | Strategy execution |
| yieldagent-settlement | On-chain verification |
| yieldagent-evidence | Proof storage |
| yieldagent-control-plane | Orchestration |

---

## TEE & Security

### Hardware Attestation
- **Platform:** Phala Cloud (Intel TDX hardware enclave)
- **Enclave pinning:** `mr_aggregated` hash verification — rejects unknown enclaves
- **NEAR AI Cloud:** Independent attestation layer validates agent code integrity
- **Re-attestation:** Automatic every 6 days

### Control Class System
| Mode | Behavior | Use Case |
|------|----------|----------|
| `autonomous` | Full MPC signing, no human | Production |
| `ghost` | Read-only, no transactions | Monitoring |
| `human` | Requires approval per action | Development |
| `shadow` | Simulated execution, dry run | Testing |

### Replay Protection
Dual-layer: **Durable Object** (strong consistency) + **KV** (edge cache). 24h TTL. Per-IP rate limiting + optional global ceiling.

---

## ERC-8004 Agent Identity

Registered on the [ERC-8004 Agent Registry](https://basescan.org/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432) on Base:

- **Agent ID:** 21702
- **Manifest:** [`agent.json`](./agent.json)
- **Execution Log:** [`agent_log.json`](./agent_log.json)

---

## Quick Start

```bash
# Discover payment options
curl -s https://api.yieldagentx402.app/.well-known/x402 | jq '.accepts'

# Check live adapter count
curl -s https://api.yieldagentx402.app/health | jq '.summary.adapters'

# Register as an agent (no staking, no NEAR account needed)
curl -s -X POST https://api.yieldagentx402.app/api/agents/register \
  -H "Content-Type: application/json" \
  -d '{"name":"my-agent"}' | jq '.'
```

### Build Your Own Shade Agent
See [`shade-agent-template/`](./shade-agent-template/) for a complete working example with TEE attestation, MPC signing, and cross-chain execution.

---

## Provenance

| Registry | Identifier |
|----------|-----------|
| **Base (ERC-8004)** | Agent ID `21702` at `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` |
| **IPFS** | `bafkreiemqsnky7zpsxvgfm5nu5y6zp2jf7z62bssxkznnxzw37isr3ap64` |
| **NEAR Validator** | `yieldagentx402.pool.near` (~49,600 NEAR staked) |
| **Agent Contract** | `ac-sandbox-yieldagent-x402.near` |
| **Tron (TRC-8004)** | Registry `TYmmnmgkxteBvH8u8LAfb8sCcs1Eph2tk2` |

---

## Sponsor Technology

| Sponsor | How We Use It |
|---------|--------------|
| **NEAR Protocol** | Chain Signatures MPC signing, NEAR AI Cloud TEE attestation, NEAR payment rail, agent contract, validator node (~49.6K staked), NEAR Intents bridge |
| **Filecoin** | Filecoin + Filecoin EVM payment rails, IPFS content addressing, GLIF + Secured Finance yield adapters |
| **Protocol Labs** | IPFS provenance, decentralized infrastructure |
| **ERC-8004** | On-chain agent identity, capability manifest, execution logging |
| **Phala Network** | Intel TDX TEE, hardware attestation, CVM deployment |

---

## Repository Structure

```
.
├── README.md                       # This file
├── ARCHITECTURE.md                 # Full system architecture
├── agent.json                      # ERC-8004 agent capability manifest
├── agent_log.json                  # Autonomous execution traces
├── docs/
│   ├── x402-payment-flow.md        # x402 protocol deep-dive
│   └── shade-agent-guide.md        # Building with Shade Agent Framework
└── shade-agent-template/           # Working Shade Agent example
    ├── README.md
    ├── package.json
    ├── tsconfig.json
    ├── deployment.yaml
    ├── docker-compose.yaml
    ├── .env.example
    └── src/
        ├── index.ts
        ├── routes/
        │   ├── agentAccount.ts
        │   ├── ethAccount.ts
        │   └── transaction.ts
        └── utils/
            ├── ethereum.ts
            └── fetch-eth-price.ts
```

---

## License

Apache-2.0

---

Built with NEAR Chain Signatures, Shade Agent Framework, Phala Cloud TEE, and Cloudflare Workers.
