# Shade Agent Template

A complete working example of a **Shade Agent** — an autonomous agent that runs inside a hardware-attested TEE (Intel TDX on Phala Cloud) and signs cross-chain transactions through NEAR Chain Signatures MPC.

This template implements a **price oracle agent** that fetches ETH prices from multiple sources, signs an on-chain update via MPC, and broadcasts to EVM. Use it as a starting point for any autonomous agent.

---

## What's Included

| File | Purpose |
|------|---------|
| `src/index.ts` | App bootstrap, ShadeClient init, registration loop |
| `src/routes/agentAccount.ts` | NEAR agent account info endpoint |
| `src/routes/ethAccount.ts` | Derived EVM address endpoint |
| `src/routes/transaction.ts` | Full MPC signing + broadcast example |
| `src/utils/ethereum.ts` | EVM adapter + MPC contract setup |
| `src/utils/fetch-eth-price.ts` | Multi-source price oracle |
| `deployment.yaml` | Local + TEE deployment config |
| `docker-compose.yaml` | Phala Cloud container spec |
| `.env.example` | Environment template |

---

## Quick Start

### Prerequisites
- Node.js 18+
- A NEAR testnet account with some NEAR for sponsoring
- Docker (for TEE deployment)

### 1. Install

```bash
npm install
```

### 2. Configure

Copy `.env.example` to `.env` and fill in:

```env
AGENT_CONTRACT_ID=your-contract.testnet
SPONSOR_ACCOUNT_ID=your-sponsor.testnet
SPONSOR_PRIVATE_KEY=ed25519:...
```

### 3. Deploy Contract

Edit `deployment.yaml` — set `agent_contract.contract_id` to a unique NEAR account.

```bash
npm run shade:cli auth set all testnet
npm run shade:cli deploy
```

### 4. Run

```bash
npm run dev
```

### 5. Whitelist (Local Mode)

```bash
npm run shade:cli whitelist
```

---

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Health check |
| `/api/agent-account` | GET | NEAR agent account ID + balance |
| `/api/eth-account` | GET | Derived EVM address + balance |
| `/api/transaction` | GET | Fetch price, sign via MPC, broadcast to EVM |

---

## Deploy to TEE (Production)

1. Update `deployment.yaml`:
   ```yaml
   environment: TEE
   ```

2. Set your Docker image tag in `deployment.yaml`

3. Deploy:
   ```bash
   npm run shade:cli deploy
   ```

This builds `linux/amd64` Docker image, pushes to registry, calculates TEE measurements, approves them on-chain, and deploys to Phala Cloud.

---

## How MPC Signing Works

```
Your Agent → agent.call({methodName: "request_signature", args: {path, payload, key_type}})
         → Agent Contract (verifies TEE attestation)
         → NEAR MPC (v1.signer) — threshold signing
         → Returns secp256k1 signature
         → Your Agent finalizes + broadcasts to target chain
```

The same contract can derive addresses on **any chain** by varying the derivation path:
- `"ethereum-1"` → Ethereum address
- `"base-payments"` → Base address
- `"bitcoin-1"` → Bitcoin address

---

## From Template to Production

YieldAgent extends this template into a production system with:
- 6 EVM chains for MPC signing (Base, Ethereum, BNB, Filecoin EVM, Rootstock)
- x402 payment route for autonomous payments
- Control class system (autonomous/ghost/human/shadow)
- Policy engine for amount limits and chain allowlists
- 89 DeFi adapters across 20+ chains

See the [Shade Agent Guide](../docs/shade-agent-guide.md) for the full deep-dive.

---

## License

Apache-2.0
