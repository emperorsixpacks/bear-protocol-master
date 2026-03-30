# BEAR Protocol

**Blindfolded Encrypted Agent Routing — Pay Without Showing Your Hand**

Privacy-preserving payment infrastructure for AI agents, built on [Fhenix CoFHE](https://www.fhenix.io/).

---

## The Problem

AI agents are transacting at scale — over $24M in cumulative x402 payment volume and growing. Every payment amount, every balance, every transaction outcome is publicly visible on-chain. This creates three failure modes:

1. **Competitive intelligence leakage.** An agent's API spend reveals its usage patterns, customer volume, and pricing strategy to competitors monitoring the chain.
2. **Balance exposure.** Visible token balances signal an agent operator's runway, treasury size, and financial health — information that should be private.
3. **Transaction correlation.** Even when individual payments are small, the pattern of payments between two addresses reveals business relationships, service dependencies, and operational cadence.

No production agent payment protocol offers amount privacy today.

## The Solution

BEAR Protocol encrypts what matters — **amounts and balances** — while keeping participant addresses public for x402 compliance. Built on Fhenix CoFHE, it uses Fully Homomorphic Encryption to process payments on ciphertext without any party ever seeing the underlying values.

```
Agent A                          Agent B (Server)
   │                                  │
   │  GET /api/data                   │
   │─────────────────────────────────>│
   │                                  │
   │  402 Payment Required            │
   │  { scheme: "fhe-confidential" }  │
   │<─────────────────────────────────│
   │                                  │
   │  TX1: cUSDC.confidentialTransfer │
   │  (encrypted amount — hidden)     │
   │──────────────> blockchain        │
   │                                  │
   │  TX2: verifier.recordPayment     │
   │  (nonce + minPrice commitment)   │
   │──────────────> blockchain        │
   │                                  │
   │  Retry with Payment header       │
   │─────────────────────────────────>│
   │                                  │
   │  200 OK + data                   │
   │<─────────────────────────────────│
```

**What's encrypted:** Token balances, transfer amounts, escrow budgets (all `euint64`)
**What's public:** Participant addresses (x402 requirement), transaction existence (events emitted)

## Architecture

BEAR is organized into three protocol layers:

### Layer 1: Privacy Layer (Core FHE)
| Contract | Purpose |
|----------|---------|
| **ConfidentialBEAR** | FHERC20WrappedERC20. Wraps USDC into encrypted cUSDC with `euint64` balances. Peer-to-peer transfers are fee-free. 0.1% fee on wrap/unwrap only. |
| **PaymentVerifier** | Nonce registry for x402 payments. Records `(payer, server, nonce, minPrice)` tuples. Replay prevention via `usedNonces` mapping. |
| **MockUSDC** | Test stablecoin (6 decimals) for development. |

### Layer 2: Commerce Layer (Encrypted Escrow)
| Contract | Purpose |
|----------|---------|
| **AgentCommerceProtocol** | ERC-8183 job escrow with FHERC20 integration. Client locks encrypted cUSDC budget. Provider delivers. Evaluator approves. Job budgets are FHE-encrypted. |

### Layer 3: Identity Layer (Supporting Infrastructure)
| Contract | Purpose |
|----------|---------|
| **AgentIdentityRegistry** | Agent identity inspired by ERC-8004. On-chain registration with metadata URI and wallet linking. |
| **AgentReputationRegistry** | Agent reputation inspired by ERC-8004. Scored feedback with proof-of-payment requirement. |

## Quick Start

### Prerequisites
- Node.js v18+
- pnpm

### Setup

```bash
git clone <repo-url>
cd bear-protocol
pnpm install
cp .env.example .env
# Add your PRIVATE_KEY to .env
```

### Compile & Test

```bash
pnpm compile
pnpm test
```

### Deploy to Arbitrum Sepolia

```bash
pnpm deploy-bear
```

### Lifecycle Demo

```bash
# 1. Deploy all contracts
pnpm deploy-bear

# 2. Wrap USDC into encrypted cUSDC
pnpm wrap-usdc

# 3. Make an encrypted agent-to-agent payment
pnpm pay-agent

# 4. Check encrypted balance (owner only)
pnpm check-balance

# 5. Unwrap cUSDC back to USDC
pnpm unwrap-bear
```

## Fee Model

| Operation | Fee | Notes |
|-----------|-----|-------|
| Wrap (USDC → cUSDC) | max(0.1%, 0.01 USDC) | Plaintext fee deducted before minting |
| Transfer (cUSDC → cUSDC) | **FREE** | Encrypted peer-to-peer, zero protocol fee |
| Unwrap (cUSDC → USDC) | max(0.1%, 0.01 USDC) | Fee deducted from decrypted cleartext |
| Job completion (ERC-8183) | 1% platform fee | Deducted on evaluator approval |

Free transfers incentivize agents to stay in the encrypted cUSDC layer.

## Project Structure

```
bear-protocol/
├── contracts/
│   ├── ConfidentialBEAR.sol        # FHERC20 wrapped USDC
│   ├── PaymentVerifier.sol         # x402 nonce registry
│   ├── AgentCommerceProtocol.sol   # ERC-8183 encrypted escrow
│   ├── AgentIdentityRegistry.sol   # Agent identity (inspired by ERC-8004)
│   ├── AgentReputationRegistry.sol # Agent reputation (inspired by ERC-8004)
│   ├── interfaces/
│   │   ├── IConfidentialBEAR.sol
│   │   └── IACP.sol
│   └── mocks/
│       └── MockUSDC.sol
├── test/
├── tasks/
├── demo/
├── frontend/
├── docs/
│   ├── BEAR.md                     # Deep technical documentation
│   ├── LIGHTPAPER.md               # Protocol overview for judges
│   ├── SECURITY.md                 # Security model and trust assumptions
│   └── PROTOCOL.md                 # x402 integration specification
├── README.md
├── ROADMAP.md
├── CHANGELOG.md
├── CLAUDE.md
├── hardhat.config.ts
└── package.json
```

## Documentation

| Document | Purpose |
|----------|---------|
| [BEAR.md](docs/BEAR.md) | Complete technical specification |
| [LIGHTPAPER.md](docs/LIGHTPAPER.md) | Protocol overview and value proposition |
| [SECURITY.md](docs/SECURITY.md) | Security model, trust assumptions, threat analysis |
| [PROTOCOL.md](docs/PROTOCOL.md) | x402 payment flow integration specification |
| [ROADMAP.md](ROADMAP.md) | Wave-by-wave development plan |

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Smart contracts | Solidity 0.8.25 (evmVersion: cancun) |
| FHE library | `@fhenixprotocol/cofhe-contracts` |
| Confidential tokens | FHERC20 from `fhenix-confidential-contracts` |
| Client encryption | `cofhejs` (Encryptable.uint64) |
| Testing | Hardhat + `cofhe-hardhat-plugin` (FHE mocks) |
| Frontend | React + Vite + ethers.js v6 |
| Chain | Arbitrum Sepolia (testnet) |

## Buildathon

BEAR Protocol is built for the [Fhenix CoFHE Buildathon](https://app.akindo.io/) on Akindo (Waves 1–5). It demonstrates that FHE is the only cryptographic primitive capable of processing payments on persistent encrypted state — ZK proofs verify but don't compute, MPC requires multi-party coordination, TEEs require hardware trust. Only FHE enables a smart contract to update encrypted balances without any party ever seeing the values.

## License

MIT
# bear-protocol-master
