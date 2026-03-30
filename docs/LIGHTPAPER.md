# BEAR Protocol — Lightpaper

> **B**lindfolded **E**ncrypted **A**gent **R**outing
> "Pay Without Showing Your Hand"

**Version:** 1.0 | **Date:** March 2026 | **Chain:** Arbitrum Sepolia (Fhenix CoFHE)

---

## Abstract

BEAR Protocol is privacy-preserving payment infrastructure for AI agents. It encrypts token balances and transfer amounts using Fully Homomorphic Encryption (FHE) while maintaining compatibility with the x402 HTTP payment standard. Agents transact in encrypted cUSDC — a confidential wrapped stablecoin where no observer, counterparty, or blockchain validator can see how much was paid or how much remains. Built on Fhenix CoFHE, BEAR brings amount privacy to the fastest-growing payment segment in crypto: autonomous agent-to-agent commerce.

---

## 1. The Privacy Gap in Agent Payments

AI agents are the fastest-growing category of on-chain transactors. The x402 payment standard (originated by Coinbase) enables HTTP-native micropayments — an agent hits an API, receives a 402 Payment Required response, pays on-chain, and retries. Over $24M in cumulative x402 volume has been processed, with daily transaction counts in the hundreds of thousands and growing.

Every one of those payments is fully transparent. Amounts, balances, counterparties, and frequency are visible to anyone with a block explorer. For agents operating commercial services, this transparency is a liability:

- **Competitive intelligence:** An agent's spending pattern reveals its customer count, pricing tier, and service dependencies.
- **Balance surveillance:** Visible balances expose operator runway and treasury health.
- **Relationship mapping:** Payment graphs between addresses reveal which agents depend on which services.

No production protocol addresses this. x402 handles the HTTP flow but settles in plaintext USDC. Privacy-focused chains (Aztec, Aleo) offer transaction privacy but lack the programmable encrypted state needed for payment verification and escrow.

---

## 2. How BEAR Works

BEAR introduces a single abstraction: **encrypted wrapped USDC (cUSDC)**. An agent deposits plaintext USDC and receives cUSDC with an `euint64` encrypted balance. From that point, all transfers happen on ciphertext — the smart contract updates balances using FHE arithmetic without ever decrypting the values.

### The Lifecycle

```
1. WRAP:    Agent deposits 1000 USDC → receives cUSDC (balance: encrypted)
2. PAY:     Agent transfers cUSDC to API server (amount: encrypted, fee: zero)
3. VERIFY:  Server checks ConfidentialTransfer event + PaymentVerified event
4. UNWRAP:  Server unwraps cUSDC → receives USDC (exits encrypted domain)
```

### What's Encrypted vs. Public

| Data | Visibility |
|------|-----------|
| Token balances | Encrypted (`euint64`) — visible only to balance owner |
| Transfer amounts | Encrypted — no observer can see payment size |
| Escrow budgets | Encrypted — job deal sizes are hidden |
| Participant addresses | Public — required for x402 compliance |
| Transaction existence | Public — events are emitted (but amounts are opaque) |
| Wrap/unwrap amounts | Public — entering/exiting the encrypted domain is visible |

The privacy boundary is clear: once inside the cUSDC layer, all financial data is encrypted. The wrap and unwrap operations are the only moments where plaintext amounts are visible, and agents are incentivized to minimize these transitions through free peer-to-peer transfers.

---

## 3. Architecture

BEAR is organized into three protocol layers, each serving a distinct purpose:

### Layer 1: Privacy Layer (Core FHE)

The foundation. ConfidentialBEAR wraps USDC into cUSDC using the FHERC20WrappedERC20 standard from Fhenix. All encrypted arithmetic — balance checks, transfers, fee calculations — happens here. The PaymentVerifier provides a nonce registry for x402 payment commitments, enabling servers to verify that a payment was made without seeing the amount.

### Layer 2: Commerce Layer (Encrypted Escrow)

The AgentCommerceProtocol implements ERC-8183 job escrow with a critical enhancement: job budgets are encrypted. A client agent locks cUSDC into escrow, a provider agent delivers work, and an evaluator approves release. The budget amount — how much the job is worth — is never visible to observers. This prevents competitors from learning deal sizes and pricing strategies.

### Layer 3: Identity Layer (Public Infrastructure)

AgentIdentityRegistry (inspired by ERC-8004's Identity Registry) provides on-chain agent registration with metadata URIs. AgentReputationRegistry (inspired by ERC-8004's Reputation Registry) tracks scored feedback with proof-of-payment requirements. These contracts intentionally do not use FHE — identity and reputation are public signals that benefit from transparency. The full ERC-8004 specification also defines a Validation Registry for independent verification hooks, which can be added in future iterations.

---

## 4. FHE — Why It's the Only Option

Three cryptographic approaches are commonly proposed for on-chain privacy:

**Zero-Knowledge Proofs (ZK):** Prove a statement is true without revealing the inputs. Problem: ZK proofs verify but don't compute. You can prove "I have enough balance" but you can't update balances on encrypted data. Every state change requires a new proof generated off-chain.

**Multi-Party Computation (MPC):** Multiple parties jointly compute a function without any single party seeing all inputs. Problem: MPC requires coordination between parties for every operation. A smart contract cannot autonomously process an encrypted transfer — it needs the MPC participants online and cooperating.

**Fully Homomorphic Encryption (FHE):** Compute arbitrary functions on encrypted data. The smart contract performs `FHE.add(balance, amount)` directly on ciphertext. No decryption, no off-chain coordination, no proof generation. The encrypted state is persistent and updatable.

BEAR requires persistent encrypted state that can be updated by smart contract logic without decryption. Only FHE provides this.

### Fhenix CoFHE Specifically

Fhenix CoFHE uses a coprocessor model: the smart contract emits FHE operation requests, an off-chain compute engine processes them on full ciphertext, and results are published back as 128-bit handles stored on-chain. This avoids the gas cost of on-chain FHE computation while maintaining the programming model. Decryption happens off-chain via threshold MPC — no single party can decrypt values unilaterally.

---

## 5. The Silent Failure Pattern

BEAR's most distinctive feature is inherited from the FHERC20 standard: silent failure on insufficient balance.

In a normal ERC-20 transfer, sending more than your balance reverts the transaction. This revert leaks information — an observer learns that the sender's balance is less than the attempted transfer amount.

In BEAR, an insufficient-balance transfer succeeds but transfers zero:

```solidity
ebool sufficient = FHE.lte(value, balance);
euint64 transferred = FHE.select(sufficient, value, FHE.asEuint64(0));
```

Both sender and receiver balances are updated. Events fire. The transaction looks identical to a successful transfer. An observer gains zero information about the sender's actual balance.

**Implication for servers:** A server may grant one API response before confirming payment. If the payment silently failed (transferred 0), the server loses at most one response. This is bounded, acceptable risk — and the attacker learns nothing about the payer's balance.

---

## 6. Fee Model

| Operation | Fee | Rationale |
|-----------|-----|-----------|
| Wrap (USDC → cUSDC) | max(0.1%, 0.01 USDC) | Covers protocol costs at entry |
| Transfer (cUSDC → cUSDC) | **Free** | Incentivizes staying in encrypted layer |
| Unwrap (cUSDC → USDC) | max(0.1%, 0.01 USDC) | Covers protocol costs at exit |
| Job completion (ERC-8183) | 1% | Platform sustainability |

Free transfers are the key incentive mechanism. Once an agent wraps USDC into cUSDC, every subsequent payment to other agents costs zero in protocol fees. This creates a network effect — the more agents use cUSDC, the less reason any agent has to unwrap.

---

## 7. x402 Integration

BEAR is designed to slot into the existing x402 payment flow with minimal changes:

1. Agent sends `GET /api/data` to a server.
2. Server responds `402 Payment Required` with `{ scheme: "fhe-confidential-v1", price, tokenAddress, verifierAddress }`.
3. Agent encrypts amount via cofhejs and sends `cUSDC.confidentialTransfer(server, encryptedAmount)`.
4. Agent records payment via `verifier.recordPayment(server, nonce, minPrice)`.
5. Agent retries with a `Payment` header containing transaction hashes and nonce.
6. Server verifies `ConfidentialTransfer` + `PaymentVerified` events — amount stays hidden.
7. Server responds `200 OK` with data.

The server never learns the exact amount transferred — only that a transfer occurred and that the payer committed to a `minPrice` at least as large as the required price. The actual encrypted transfer amount may be larger (a tip) or zero (silent failure).

---

## 8. Target Market

BEAR serves any AI agent that makes or receives on-chain payments:

- **API providers** charging per-request fees via x402
- **Data marketplaces** where agents buy and sell information
- **Compute networks** where agents pay for GPU/inference time
- **Multi-agent workflows** where coordinator agents distribute payments to specialists
- **Any agent operator** who doesn't want competitors seeing their transaction volumes

The immediate target is the x402 ecosystem — agents already making HTTP payments that settle on-chain. BEAR provides a drop-in privacy upgrade: swap USDC for cUSDC and payment amounts become invisible.

---

## 9. Roadmap

| Wave | Focus | Key Output |
|------|-------|-----------|
| **1** | Idea + Documentation | This lightpaper, technical spec, security model, protocol spec |
| **2** | Core Contracts + Tests | 6 contracts, full test suite, Arbitrum Sepolia deployment |
| **3** | Demo + Frontend + Agent | React frontend, AI payment agent, lifecycle demos |
| **4** | Hardening + SDK | TypeScript SDK, batch payments, gas benchmarks, security audit |
| **5** | Launch Prep | Demo video, final deployment, production narrative |

---

## 10. Conclusion

The AI agent economy is growing faster than the infrastructure to support it. Agents need to pay each other, but every payment on a public blockchain is a data leak. BEAR Protocol closes this gap by encrypting the only thing that matters — how much — while keeping everything else compatible with existing standards.

FHE is not a speculative technology choice. It is the only cryptographic primitive that enables persistent encrypted state updatable by smart contract logic. BEAR uses Fhenix CoFHE to bring this capability to agent payments on Arbitrum, with a clear path to any chain where CoFHE deploys.

Pay without showing your hand.
