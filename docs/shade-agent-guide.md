# Building with Shade Agent Framework

## What is Shade Agent?

Shade Agent is a framework for building **autonomous agents** that run inside hardware-attested Trusted Execution Environments (Intel TDX on Phala Cloud) and sign cross-chain transactions through **NEAR Chain Signatures MPC**.

Your agent's private keys never exist in one place. The MPC network produces threshold signatures — your agent requests a signature, the NEAR MPC contract coordinates the signing, and the result is a valid secp256k1 or ed25519 signature for any target chain.

---

## Architecture

```
Your Agent Code (TypeScript/Hono)
        |
   ShadeClient (@neardefi/shade-agent-js)
        |
   Agent Contract (NEAR smart contract)
        |  Verifies TEE attestation
        |  Gates request_signature access
        |
   NEAR MPC (v1.signer)
        |  Threshold signing
        |  Key never exists in one place
        |
   Any Target Chain
   (Ethereum, Base, BNB, Solana, Bitcoin, Sui, ...)
```

### Key Components

1. **Your Agent** — TypeScript app using Hono web framework. Runs locally for development or in Phala Cloud TEE for production.

2. **ShadeClient** — The SDK. Handles NEAR account creation, registration, attestation, and contract calls.

3. **Agent Contract** — NEAR smart contract that verifies your TEE attestation and gates access to MPC signing. One contract can have many registered agents.

4. **NEAR MPC** — `v1.signer` on mainnet (or `v1.signer-prod.testnet`). Produces signatures for any chain without the key ever existing in one place.

---

## Quick Start

### 1. Install Dependencies

```bash
cd shade-agent-template
npm install
```

### 2. Configure Environment

Copy `.env.example` to `.env`:

```env
AGENT_CONTRACT_ID=your-contract.testnet
SPONSOR_ACCOUNT_ID=your-sponsor.testnet
SPONSOR_PRIVATE_KEY=ed25519:...
```

- **AGENT_CONTRACT_ID** — The NEAR account where your agent contract is deployed
- **SPONSOR_ACCOUNT_ID** — A funded NEAR account that will pay for your agent's transactions
- **SPONSOR_PRIVATE_KEY** — Private key for the sponsor account

### 3. Deploy Contract (First Time)

Edit `deployment.yaml`:
- Set `agent_contract.contract_id` to a unique NEAR account
- Set `build_docker_image.tag` to your Docker Hub username/image

```bash
npm run shade:cli auth set all testnet
npm run shade:cli deploy
```

### 4. Run Locally

```bash
npm run dev
```

### 5. Whitelist Your Agent (Local Mode)

In another terminal:
```bash
npm run shade:cli whitelist
```

---

## How It Works

### Boot Sequence

```typescript
// 1. Create ShadeClient
const agent = await ShadeClient.create({
  networkId: "testnet",
  agentContractId: "your-contract.testnet",
  sponsor: {
    accountId: "your-sponsor.testnet",
    privateKey: "ed25519:...",
  },
  derivationPath: "your-secret-string",  // Determines derived addresses
});

// 2. Fund agent if needed
const balance = await agent.balance();
if (balance < 0.2) await agent.fund(0.3);

// 3. Register with contract
await agent.register();
// In TEE: sends attestation proof
// In local: requires whitelist

// 4. Re-register every 6 days
setInterval(() => agent.register(), 6 * 24 * 60 * 60 * 1000);
```

### Signing Cross-Chain Transactions

```typescript
import { contracts, chainAdapters, utils } from "chainsig.js";

// Set up MPC contract reference
const MPC_CONTRACT = new contracts.ChainSignatureContract({
  networkId: "testnet",
  contractId: "v1.signer-prod.testnet",
});

// Create EVM adapter
const Evm = new chainAdapters.evm.EVM({
  publicClient: createPublicClient({ transport: http(rpcUrl) }),
  contract: MPC_CONTRACT,
});

// Derive your agent's address on any EVM chain
const { address } = await Evm.deriveAddressAndPublicKey(
  agentContractId,
  "ethereum-1"  // derivation path
);

// Prepare transaction
const { transaction, hashesToSign } = await Evm.prepareTransactionForSigning({
  from: address,
  to: recipientAddress,
  value: parseEther("0.01"),
});

// Sign via MPC (through your agent contract)
const signature = await agent.call({
  methodName: "request_signature",
  args: {
    path: "ethereum-1",
    payload: uint8ArrayToHex(hashesToSign[0]),
    key_type: "Ecdsa",
  },
});

// Finalize and broadcast
const signedTx = Evm.finalizeTransactionSigning({
  transaction,
  rsvSignatures: [toRSV(signature)],
});
const txHash = await Evm.broadcastTx(signedTx);
```

### Derivation Paths

The same agent contract can derive **unlimited addresses** across chains by varying the derivation path:

```
contractId + "ethereum-1"  → 0xABC... (first ETH address)
contractId + "ethereum-2"  → 0xDEF... (second ETH address)
contractId + "bitcoin-1"   → bc1q...  (Bitcoin address)
contractId + "base-ops"    → 0x123... (Base operations address)
```

Each path deterministically produces a unique address. The MPC network will only sign for paths your agent contract authorizes.

---

## Local vs TEE Deployment

| Aspect | Local | TEE (Phala Cloud) |
|--------|-------|-------------------|
| Attestation | None (uses whitelist) | Intel TDX hardware proof |
| Security | Trust the operator | Trust the hardware |
| Registration | Manual whitelist | Automatic via attestation |
| Use case | Development, testing | Production |
| Setup | `npm run dev` | `npm run shade:cli deploy` |

### Deploy to TEE

1. Update `deployment.yaml`:
   ```yaml
   environment: TEE
   ```

2. Build and deploy:
   ```bash
   npm run shade:cli deploy
   ```

   This will:
   - Build Docker image (`docker buildx --platform linux/amd64`)
   - Push to Docker Hub
   - Update `docker-compose.yaml` with new image digest
   - Calculate TEE measurements from the image
   - Approve measurements on your agent contract
   - Deploy to Phala Cloud

3. Your agent boots in the TEE, self-registers, and starts serving.

---

## Template Structure

```
shade-agent-template/
├── src/
│   ├── index.ts              # App bootstrap + registration
│   ├── routes/
│   │   ├── agentAccount.ts   # NEAR agent info endpoint
│   │   ├── ethAccount.ts     # Derived EVM address endpoint
│   │   └── transaction.ts    # Cross-chain signing example
│   └── utils/
│       ├── ethereum.ts       # EVM adapter setup
│       └── fetch-eth-price.ts # Price oracle example
├── deployment.yaml           # Deployment configuration
├── docker-compose.yaml       # Container spec for Phala Cloud
├── .env.example              # Environment template
├── package.json
└── tsconfig.json
```

### Route Examples

**`/api/agent-account`** — Returns the agent's ephemeral NEAR account and balance.

**`/api/eth-account`** — Derives an EVM address from the agent's MPC key and returns its balance.

**`/api/transaction`** — Full signing flow: fetches ETH price, encodes a contract call, signs via MPC, broadcasts to EVM, returns txid.

---

## TEE Measurements

Six measurements uniquely identify code running in the TEE:

| Measurement | What It Proves |
|-------------|---------------|
| **MRTD** | Initial domain configuration |
| **RTMR0** | Virtual hardware setup |
| **RTMR1** | Kernel integrity |
| **RTMR2** | dstack image version |
| **Key Provider Digest** | TEE key provider code |
| **App Compose Hash** | Your Docker Compose + app config |

Your agent contract only allows registration from agents whose measurements match the approved set. This ensures only your exact code can sign transactions.

---

## Security Model

1. **Key isolation** — MPC key shares distributed across NEAR validators. No single party (including your agent) ever holds the full key.

2. **TEE attestation** — Hardware proves your code hasn't been tampered with. Measurements are checked on every registration.

3. **Contract gating** — The NEAR smart contract is the gatekeeper. Even if someone compromises the network layer, they can't sign without valid attestation.

4. **Ephemeral keys** — Agent generates a fresh NEAR key pair on every boot. Compromise of one session doesn't affect others.

5. **Derivation path control** — Different paths produce different addresses. Your agent contract controls which paths are allowed.

---

## YieldAgent's Production Implementation

YieldAgent extends the template with:

- **x402 payment route** (`/api/x402-pay`) — Builds, signs, and broadcasts payments autonomously
- **Multi-chain registry** — 6 EVM chains with per-chain adapter caching
- **Control class system** — autonomous/ghost/human/shadow modes
- **Policy engine** — Amount limits, chain allowlists, caller validation
- **Agent contract** — `ac-sandbox-yieldagent-x402.near` on mainnet
- **MPC contract** — `v1.signer` on mainnet (production MPC network)

Live at: `shade-agent.yieldagentx402.app`
