# x402 Payment Protocol — Deep Dive

## Overview

The x402 protocol enables **pay-per-call API access** using native blockchain payments. No accounts, no API keys, no staking. Clients pay from their existing wallet on any of 14 supported chains.

YieldAgent implements x402 as the monetization layer for 89 DeFi adapters, giving any AI agent, bot, or human instant access to cross-chain yield data and execution.

---

## Protocol Flow

### Step 1: Discovery

```
GET https://api.yieldagentx402.app/.well-known/x402
```

Returns all active payment rails:
- 14 chains with CAIP-2 network identifiers
- Pay-to addresses per chain
- Required amounts per chain
- Accepted assets per chain
- Payment schema versions

### Step 2: Client Calls Protected Resource

```
GET /api/adapters/quote
→ 402 Payment Required
```

The `402` response includes:
- `accepts[]` — Array of payment options (one per chain/asset)
- `verifyUrl` — Where the agent verifies payment
- `resources[]` — All 34 protected endpoints
- `extensions.bazaar` — CDP Bazaar integration metadata

### Step 3: Client Pays On-Chain

Client chooses any rail (e.g., Base USDC) and submits a standard on-chain transaction to the pay-to address for the required amount.

### Step 4: Client Retries With Payment Proof

```
GET /api/adapters/quote
X-Payment: 0xabc123...   (raw txid)
```

Or for automated wallets (Coinbase v2 format):
```
Payment-Signature: eyJ0eXBlIjoiZXhhY3QiLC...   (base64 JSON)
```

### Step 5: Verification Pipeline

```
Gateway extracts payment header
        |
Gateway → Agent Brain: POST /x402/verify
        |
Agent Brain verification steps:
   1. RPC call to source chain — confirm tx exists
   2. Block confirmation check — require 3+ confirmations (EVM)
   3. Amount validation — matches required amount
   4. Recipient validation — matches pay-to address
   5. Replay check (KV) — fast path, edge cache
   6. Replay check (DO) — strong consistency, authoritative
   7. TEE attestation — validate agent enclave integrity
   8. Store payment hash — 24h TTL in both KV and DO
        |
Agent Brain → Gateway: {verified: true}
        |
Gateway executes the original request
        |
Client receives: 200 + requested data
```

---

## Payment Header Formats

### `X-Payment` (Raw Transaction ID)
The simplest format. Client sends the raw transaction hash from any supported chain.

```
X-Payment: 0x8a7f3b2c4d5e6f...
```

Works with manual payments from any wallet on any chain.

### `Payment-Signature` (Coinbase v2)
Base64-encoded JSON containing structured payment proof. Used by automated wallets and the Coinbase Commerce SDK.

```
Payment-Signature: eyJ0eXBlIjoiZXhhY3QiLCJuZXR3b3JrIjoiZWlwMTU1Ojg0NTMi...
```

Decoded structure:
```json
{
  "type": "exact",
  "network": "eip155:8453",
  "txHash": "0x...",
  "amount": "10000",
  "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"
}
```

### `X-Payment-Mode: shade-agent` (TEE-Backed Payment)
Delegates payment to the Shade Agent's MPC-controlled wallet. The gateway calls the Shade Agent's `/api/x402-pay` endpoint, which signs and broadcasts a payment transaction autonomously.

```
X-Payment-Mode: shade-agent
```

Flow:
1. Gateway matches payment rail from `accepts[]`
2. Gateway calls Shade Agent with chain, payTo, amount, asset
3. Shade Agent resolves control class, validates policy
4. Shade Agent derives MPC address, builds tx, signs via NEAR MPC
5. Shade Agent broadcasts tx, returns txid
6. Gateway waits for block confirmations (7s on Base)
7. Gateway injects txid as `X-Payment` header for verification

---

## Verification Details

### Block Confirmations
| Chain | Required Confirmations | Approximate Time |
|-------|----------------------|-----------------|
| Base | 3 blocks | ~6 seconds |
| Ethereum | 3 blocks | ~36 seconds |
| Stacks | 1 anchor block | ~10 minutes |
| NEAR | 1 final block | ~1 second |
| Solana | 1 confirmed | ~0.4 seconds |

### Replay Protection
**Dual-layer design** prevents payment reuse:

1. **KV Edge Cache** — Cloudflare KV at 300+ edge locations. Eventual consistency but sub-millisecond reads. Fast-path rejection of known replays.

2. **Durable Object** — Single-instance strong consistency. Prevents race conditions when two requests arrive simultaneously with the same txid. Authoritative source of truth.

Both layers store payment hashes with **24-hour TTL**. Any reuse within the window returns `409 replay_detected`.

### Fail-Closed Behavior
```
Missing TEE attestation    → 403 tee_attestation_missing
Unknown enclave hash       → 403 tee_enclave_mismatch
Replay KV unavailable      → 503 replay_kv_missing
Replay DO unavailable      → 503 (no soft fallback)
Payment not yet settled    → 402 settlement_pending
Payment already used       → 409 replay_detected
Amount insufficient        → 402 amount_insufficient
Wrong recipient            → 402 recipient_mismatch
```

No fallbacks. No soft failures. Every check must pass.

---

## Supported Payment Rails

| # | Network | CAIP-2 | Asset | Contract/Address |
|---|---------|--------|-------|-----------------|
| 1 | Base | `eip155:8453` | USDC | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| 2 | Base | `eip155:8453` | ETH | native |
| 3 | Ethereum | `eip155:1` | USDC | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` |
| 4 | Stacks | `stacks:mainnet` | STX | native |
| 5 | NEAR | `near:mainnet` | NEAR | native |
| 6 | Solana | `solana:mainnet` | USDC | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` |
| 7 | BNB Chain | `eip155:56` | BNB | native |
| 8 | Sui | `sui:mainnet` | SUI | native |
| 9 | Tron | `tron:mainnet` | USDT | `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t` |
| 10 | XRP Ledger | `xrpl:mainnet` | XRP | native |
| 11 | Starknet | `starknet:mainnet` | ETH | native |
| 12 | Rootstock | `eip155:30` | RUSDT | `0xEf213441a85DF4d7acBdAe0Cf78004E1e486BB96` |
| 13 | Filecoin | `filecoin:mainnet` | FIL | native |
| 14 | Filecoin EVM | `eip155:314` | FIL | native |
