# BEAR Protocol — Design Specification

> **B**lindfolded **E**ncrypted **A**gent **R**outing
> "Pay Without Showing Your Hand"

**Date:** 2026-03-30
**Status:** Approved
**Buildathon:** Fhenix CoFHE Buildathon on Akindo (Waves 1–5)

---

## 1. Problem

AI agents are transacting at scale — over $24M in cumulative x402 payment volume and growing. Every payment amount, every balance, every transaction outcome is publicly visible on-chain. This creates three failure modes:

1. **Competitive intelligence leakage.** An agent's API spend reveals its usage patterns, customer volume, and pricing strategy to competitors monitoring the chain.
2. **Balance exposure.** Visible token balances signal an agent operator's runway, treasury size, and financial health — information that should be private.
3. **Transaction correlation.** Even when individual payments are small, the pattern of payments between two addresses reveals business relationships, service dependencies, and operational cadence.

No production agent payment protocol offers amount privacy today. x402 (Coinbase) handles the HTTP payment flow but settles in plaintext USDC. The payment amount, balance change, and settlement are all publicly observable.

## 2. Solution

BEAR Protocol encrypts what matters — **amounts and balances** — while keeping participant addresses public for x402 compliance. Built on Fhenix CoFHE, it uses Fully Homomorphic Encryption to process payments on ciphertext without any party ever seeing the underlying values.

**Core flow:**
1. Agent wraps plaintext USDC into encrypted cUSDC (FHERC20 token with `euint64` balances)
2. Agent-to-agent transfers are encrypted and fee-free (`confidentialTransfer`)
3. Payment verification happens via an on-chain nonce registry with `minPrice` commitment
4. Server verifies `ConfidentialTransfer` + `PaymentVerified` events — amounts stay hidden

**What's encrypted:** Token balances (`euint64`), transfer amounts (`euint64`), escrow budgets (`euint64`)
**What's public:** Participant addresses (x402 requirement), transaction existence (events emitted), wrap/unwrap plaintext amounts (entering/exiting the encrypted domain)

## 3. Architecture — Three Protocol Layers

### Layer 1: Privacy Layer (Core FHE)

| Contract | Purpose |
|----------|---------|
| **ConfidentialBEAR** | FHERC20WrappedERC20. Wraps USDC into encrypted cUSDC. Agents hold cUSDC with `euint64` balances. Peer-to-peer transfers are fee-free. 0.1% fee (min 0.01 USDC) on wrap/unwrap only. Silent failure pattern: insufficient balance transfers 0 instead of reverting. |
| **PaymentVerifier** | Nonce registry for x402 payments. Records `(payer, server, nonce, minPrice)` tuples. Servers verify `ConfidentialTransfer` + `PaymentVerified` events off-chain. Replay prevention via `usedNonces` mapping. |
| **MockUSDC** | Test stablecoin (6 decimals) for development. |

### Layer 2: Commerce Layer (Encrypted Escrow)

| Contract | Purpose |
|----------|---------|
| **AgentCommerceProtocol** | ERC-8183 job escrow with FHERC20 integration. Client locks encrypted cUSDC budget. Provider delivers. Evaluator approves. 99% to provider, 1% to protocol treasury. Job budgets are FHE-encrypted — public observers cannot see deal sizes. |

### Layer 3: Identity Layer (Supporting Infrastructure)

| Contract | Purpose |
|----------|---------|
| **AgentIdentityRegistry** | Agent identity inspired by ERC-8004. On-chain registration with metadata URI, wallet linking. No FHE — identity is public by design. |
| **AgentReputationRegistry** | Agent reputation inspired by ERC-8004. Scored feedback with proof-of-payment requirement. No FHE — reputation signals are public. |

## 4. FHE Operations Matrix

| Operation | Contract | Purpose |
|-----------|----------|---------|
| `FHE.asEuint64(InEuint64)` | ConfidentialBEAR | Convert client-encrypted input to on-chain handle |
| `FHE.select(cond, a, b)` | ConfidentialBEAR | Silent failure — transfer 0 on insufficient balance |
| `FHE.lte(amount, balance)` | ConfidentialBEAR | Balance sufficiency check |
| `FHE.add(balance, amount)` | ConfidentialBEAR | Credit recipient |
| `FHE.sub(balance, amount)` | ConfidentialBEAR | Debit sender |
| `FHE.allowThis(handle)` | All FHE contracts | Contract retains access to encrypted state |
| `FHE.allow(handle, addr)` | ConfidentialBEAR | Grant holder access to own balance |
| `FHE.allowPublic(handle)` | Unwrap flow | Enable threshold decryption for unwrap claims |

**Key Fhenix CoFHE constraints:**
- All encrypted balances use `euint64` (FHERC20 standard)
- Decryption is off-chain via threshold MPC + `publishDecryptResult` (no on-chain `FHE.decrypt`)
- Authorization uses operator pattern (`setOperator`), not approve/allowance
- Arithmetic wraps on overflow (does not revert — preserves confidentiality)
- `FHE.select` is the only way to branch on encrypted data (no `if/else`)
- Client encryption via `cofhejs.encrypt(Encryptable.uint64(...))`

## 5. Fee Model

| Operation | Fee | Notes |
|-----------|-----|-------|
| Wrap (USDC → cUSDC) | max(0.1%, 0.01 USDC) | Plaintext fee deducted before minting |
| Transfer (cUSDC → cUSDC) | **FREE** | Encrypted peer-to-peer, zero protocol fee |
| Unwrap (cUSDC → USDC) | max(0.1%, 0.01 USDC) | Fee deducted from decrypted cleartext via claim |
| Job completion (ERC-8183) | 1% platform fee | Deducted on evaluator approval |

Free transfers incentivize agents to stay in the encrypted cUSDC layer, increasing protocol stickiness.

## 6. x402 Payment Flow on BEAR

```
1. Agent A sends GET /api/data to Agent B's server.

2. Server responds 402 with:
   { scheme: "fhe-confidential-v1", price, tokenAddress, verifierAddress, recipientAddress }

3. Agent A encrypts amount via @cofhe/sdk:
   cofhejs.encrypt(Encryptable.uint64(amount))

4. Agent A sends TX 1: cUSDC.confidentialTransfer(to, encryptedAmount)
   → Emits ConfidentialTransfer(from, to, amountHash)
   → Silent failure: transfers 0 if insufficient balance (no revert)

5. Agent A sends TX 2: verifier.recordPayment(server, nonce, minPrice)
   → Emits PaymentVerified(payer, server, nonce, minPrice)

6. Agent A retries with Payment header (base64 JSON):
   { scheme, txHash, verifierTxHash, nonce, from, chainId }

7. Server middleware verifies:
   a. ConfidentialTransfer event exists (from + to match)
   b. PaymentVerified event exists (minPrice >= required price)
   c. Nonce is fresh (not replayed)
   d. Block confirmations >= threshold
   → 200 + data
```

## 7. Silent Failure Pattern

FHERC20's `_update` function implements silent failure by design:

```solidity
// If transfer amount > sender balance, transferred becomes 0
ebool sufficient = FHE.lte(value, _encBalances[from]);
euint64 transferred = FHE.select(sufficient, value, FHE.asEuint64(0));
```

Both sender and receiver balances are always updated (with potentially 0 transferred). Events always fire. An observer cannot distinguish a successful payment from a failed one. This is a **feature, not a bug** — it preserves balance confidentiality.

**Implication for servers:** A server may grant one free API response per failed payment. This is bounded risk — the server loses at most one response, and the attacker gains no information about the payer's balance.

## 8. Tech Stack

| Component | Technology |
|-----------|-----------|
| Smart contracts | Solidity 0.8.25 (evmVersion: cancun) |
| FHE library | `@fhenixprotocol/cofhe-contracts` |
| Confidential tokens | `fhenix-confidential-contracts` (FHERC20) |
| Client encryption | `cofhejs` (Encryptable.uint64, cofhejs.encrypt) |
| Testing | Hardhat + `@cofhe/hardhat-plugin` (FHE mocks) |
| Frontend | React + Vite + ethers.js v6 |
| Chain | Arbitrum Sepolia (testnet) |

## 9. Wave-by-Wave Plan

| Wave | Focus | Key Deliverables |
|------|-------|-----------------|
| **1** | Idea + PMF + Documentation | README, BEAR.md, LIGHTPAPER.md, SECURITY.md, PROTOCOL.md, ROADMAP.md, project scaffolding |
| **2** | Core Contracts + Tests | All 6 contracts, full test suite, Hardhat tasks, testnet deploy |
| **3** | Demo + Frontend + Agent | Lifecycle demo scripts, React frontend, AI payment agent |
| **4** | Hardening + SDK | TypeScript SDK, batch payments, gas benchmarks, security audit |
| **5** | Launch Prep | Demo video, final deployment, multi-chain narrative |

## 10. Project Structure

```
bear-protocol/
├── contracts/
│   ├── ConfidentialBEAR.sol
│   ├── PaymentVerifier.sol
│   ├── AgentCommerceProtocol.sol
│   ├── AgentIdentityRegistry.sol
│   ├── AgentReputationRegistry.sol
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
│   ├── BEAR.md
│   ├── LIGHTPAPER.md
│   ├── SECURITY.md
│   └── PROTOCOL.md
├── README.md
├── ROADMAP.md
├── CHANGELOG.md
├── CLAUDE.md
├── hardhat.config.ts
└── package.json
```
