# BEAR Protocol

**Blindfolded Encrypted Agent Routing — Pay Without Showing Your Hand**

---

## Table of Contents

1. [Overview](#overview)
2. [Problem](#problem)
3. [Solution](#solution)
4. [Why FHE](#why-fhe)
5. [Fhenix CoFHE Integration](#fhenix-cofhe-integration)
6. [Architecture](#architecture)
7. [Smart Contracts](#smart-contracts)
8. [Silent Failure Pattern](#silent-failure-pattern)
9. [x402 Payment Flow](#x402-payment-flow)
10. [FHE Operations Matrix](#fhe-operations-matrix)
11. [Fee Model](#fee-model)
12. [Access Control](#access-control)
13. [Frontend](#frontend)
14. [AI Payment Agent](#ai-payment-agent)
15. [TypeScript SDK](#typescript-sdk)
16. [Testing](#testing)
17. [Deployment](#deployment)
18. [Project Structure](#project-structure)
19. [Roadmap](#roadmap)
20. [Existing Alternatives](#existing-alternatives)
21. [Technical Specifications](#technical-specifications)
22. [References](#references)

---

## Overview

BEAR Protocol is privacy-preserving payment infrastructure for AI agents built on Fhenix CoFHE. It solves a specific, real, and currently unsolved problem: AI agents transacting at scale on public blockchains leak competitive intelligence through visible payment amounts, balances, and transaction patterns.

The protocol's core mechanic is straightforward. An agent wraps plaintext USDC into encrypted cUSDC — an FHERC20 token where balances are stored as `euint64` ciphertext. From that point forward, all transfers between agents operate on encrypted data. The smart contract updates sender and receiver balances using FHE arithmetic (`FHE.add`, `FHE.sub`, `FHE.select`) without any party — including the contract itself, validators, or observers — ever seeing the underlying values.

Think of it as a payment rail where the rail itself is blindfolded. It moves money from A to B, deducts from one balance and adds to another, but at no point does it see the numbers. The rail only knows "move this opaque thing from here to there" — and the FHE operations ensure the opaque thing is a valid, correctly-computed balance update.

An x402-compatible payment verification layer sits on top: servers can confirm that a payment was made (events exist, nonce is fresh, minPrice commitment meets requirements) without ever learning the actual transfer amount. A commerce escrow layer enables multi-agent job workflows with encrypted budgets — competitors cannot see deal sizes.

**Stack**: Solidity 0.8.25 | Fhenix CoFHE | FHERC20 | Hardhat | React + Vite | ethers.js v6

---

## Problem

### The Transparency Tax on Agent Commerce

Public blockchains are transparent by design. Every state variable, every token transfer, every balance change is readable by anyone with a block explorer. For simple peer-to-peer transfers, this transparency is a feature — it enables verification. For commercial AI agents, it is a competitive liability.

### A Concrete Scenario

Agent A operates an AI research service. It pays Agent B (a data provider) 50 cUSDC per API call, Agent C (a compute provider) 200 cUSDC per inference job, and Agent D (a verification service) 10 cUSDC per check. On a transparent chain:

- **Competitor analysis:** Agent A's competitor can see exactly how many API calls Agent A makes to Agent B, calculate Agent A's data costs, and estimate its customer volume.
- **Pricing intelligence:** Agent B can see how much Agent A pays Agent C, and raise its own prices to match.
- **Runway exposure:** Anyone can see Agent A's cUSDC balance dropping, calculate its burn rate, and estimate how many weeks of runway remain.
- **Relationship mapping:** The pattern of payments between A, B, C, and D reveals Agent A's entire supply chain — which services it depends on, how frequently, and at what cost.

None of this information should be public. In traditional finance, payment amounts between businesses are confidential. The shift to on-chain payments should not require surrendering financial privacy.

### Scale of the Problem

The x402 payment standard (originated by Coinbase) has processed over $24M in cumulative agent payment volume, with daily volumes growing as more agents come online. Every one of those payments settled in plaintext USDC with full amount visibility. As agent commerce grows, the competitive intelligence leakage grows proportionally.

### Why Existing Solutions Fail

- **x402 (Coinbase):** Handles the HTTP payment flow beautifully. Settles in plaintext USDC. Zero privacy.
- **Privacy chains (Aztec, Aleo):** Offer transaction privacy but lack programmable encrypted state. You can hide a transfer, but you can't run escrow logic on encrypted balances.
- **Mixers/tumblers:** Obscure the link between sender and receiver, but BEAR's use case requires known participants (x402 needs addresses). What needs hiding is the amount, not the identity.
- **ZK-based approaches:** Can prove "I have enough balance" but cannot update balances on encrypted data. Every state change requires a new proof generated off-chain.

---

## Solution

BEAR Protocol encrypts what matters — **amounts and balances** — while keeping participant addresses public for x402 compliance.

### Core Flow

```
1. Agent wraps plaintext USDC into encrypted cUSDC (FHERC20 with euint64 balances)
2. Agent-to-agent transfers are encrypted and fee-free (confidentialTransfer)
3. Payment verification via on-chain nonce registry with minPrice commitment
4. Server verifies ConfidentialTransfer + PaymentVerified events — amounts stay hidden
5. Agent unwraps cUSDC back to USDC when exiting the encrypted domain
```

### What's Encrypted

| Data | Type | Visibility |
|------|------|-----------|
| Token balances | `euint64` | Owner only (via unseal) |
| Transfer amounts | `euint64` | No one — not even the contract |
| Escrow budgets | `euint64` | Job participants only |
| Fee accumulations | `euint64` | Treasury admin only |

### What's Public

| Data | Reason |
|------|--------|
| Participant addresses | x402 requires knowing sender/receiver |
| Transaction existence | Events emitted for all operations |
| Wrap/unwrap amounts | Entering/exiting encrypted domain |
| Agent identities | Identity layer is intentionally public |
| Reputation scores | Reputation layer is intentionally public |

### The Privacy Boundary

```
  PLAINTEXT           ENCRYPTED DOMAIN              PLAINTEXT
────────────── wrap() ──────────────────── unwrap() ──────────────
 USDC deposit         cUSDC balances                USDC claim
 (visible)            cUSDC transfers               (visible)
                      cUSDC escrow budgets
                      (all hidden from observers)
```

Once inside the encrypted domain, all financial data is hidden. The incentive design (free transfers, fees only on wrap/unwrap) encourages agents to stay in the encrypted domain as long as possible.

---

## Why FHE

Three cryptographic approaches are commonly proposed for on-chain financial privacy. Only one works for BEAR's requirements.

### Zero-Knowledge Proofs (ZK)

ZK proofs let you prove a statement without revealing the inputs. "I have at least 100 USDC" can be proven without showing the balance. But ZK proofs **verify — they don't compute**. You cannot update a balance on encrypted data using ZK. Every state change requires generating a new proof off-chain, submitting it on-chain, and verifying it. For high-frequency agent payments, this creates an unacceptable bottleneck.

### Multi-Party Computation (MPC)

MPC enables multiple parties to jointly compute a function without any party seeing all inputs. But MPC **requires coordination** — every operation needs the MPC participants online and cooperating. A smart contract cannot autonomously process an encrypted transfer. Agent payments happen 24/7 at millisecond cadence. Waiting for MPC participants to come online is a non-starter.

### Fully Homomorphic Encryption (FHE)

FHE allows computation directly on encrypted data. The smart contract calls `FHE.add(encryptedBalance, encryptedAmount)` and gets an encrypted result — without ever decrypting either input. The encrypted state is **persistent** (stored on-chain as ciphertext handles), **updatable** (any authorized contract can operate on it), and **autonomous** (no off-chain coordination required for computation).

BEAR requires all three properties: persistent encrypted balances, autonomous balance updates on every transfer, and no per-operation coordination. Only FHE provides this combination.

### Why Fhenix CoFHE Specifically

Fhenix CoFHE uses a **coprocessor model**: the smart contract emits FHE operation handles, an off-chain compute engine processes them on full ciphertext, and results are published back as 128-bit handles stored on-chain. This architecture provides:

- **Lower gas costs** than on-chain FHE (computation happens off-chain).
- **Standard Solidity** programming model (no custom VM or language).
- **EVM compatibility** — deploys to any EVM chain where CoFHE is available.
- **Threshold decryption** — no single party can decrypt values. Decryption requires threshold agreement among MPC participants.

The actual ciphertext is stored in the Data Availability layer, not on-chain. On-chain, only 128-bit handles are stored — pointers to the encrypted data. This minimizes on-chain storage costs while maintaining the full FHE programming model.

---

## Fhenix CoFHE Integration

### FHE Types

BEAR uses the following encrypted types from `@fhenixprotocol/cofhe-contracts/FHE.sol`:

| Type | Usage |
|------|-------|
| `euint64` | All token balances, transfer amounts, escrow budgets, fee accumulators |
| `ebool` | Balance sufficiency checks, condition results |
| `InEuint64` | Client-encrypted input (passed to contract functions) |

All monetary values in BEAR use `euint64`. While Fhenix CoFHE supports `euint8`, `euint16`, `euint32`, `euint64`, `euint128`, `euint256`, `ebool`, and `eaddress`, the FHERC20 token standard uses `euint64` for balances in the version BEAR targets.

### FHE Operations Used

```solidity
// Convert client-encrypted input to on-chain handle
euint64 amount = FHE.asEuint64(encryptedInput);

// Balance sufficiency check
ebool sufficient = FHE.lte(amount, _encBalances[sender]);

// Silent failure: transfer 0 if insufficient
euint64 transferred = FHE.select(sufficient, amount, FHE.asEuint64(0));

// Debit sender
_encBalances[sender] = FHE.sub(_encBalances[sender], transferred);

// Credit recipient
_encBalances[recipient] = FHE.add(_encBalances[recipient], transferred);

// Retain contract access to stored values
FHE.allowThis(_encBalances[sender]);
FHE.allowThis(_encBalances[recipient]);

// Grant owner access to their own balance
FHE.allow(_encBalances[sender], sender);
FHE.allow(_encBalances[recipient], recipient);
```

### Access Control Pattern

FHE values have an access control list. Only addresses explicitly granted access can read (unseal) or operate on a value:

- `FHE.allowThis(handle)` — the contract retains access to the value in storage.
- `FHE.allow(handle, addr)` — grants `addr` the ability to unseal the value.
- `FHE.allowSender(handle)` — grants `msg.sender` access.

**Critical rule:** Only call `allowThis` on values stored in contract state. Calling `allowThis` on intermediate computation values wastes gas — those values are used and discarded in the same transaction.

### Client-Side Encryption

Agents encrypt values before submitting them to contracts using cofhejs:

```typescript
import { cofhejs, Encryptable } from 'cofhejs/node';

// Encrypt a payment amount
const encryptedAmount = await cofhejs.encrypt(
  Encryptable.uint64(1000000n) // 1 USDC (6 decimals)
);

// Pass to contract function
await bearToken.confidentialTransfer(recipient, encryptedAmount);
```

Multiple values can be encrypted in a single batch by passing an array to `cofhejs.encrypt([...])`. See the [cofhejs documentation](https://github.com/FhenixProtocol/cofhejs) for details.

### Decryption (Async)

Decryption in CoFHE is asynchronous — it requires threshold MPC agreement:

1. Contract calls `FHE.decrypt(handle)` to request decryption.
2. Off-chain threshold MPC network processes the request.
3. Result is published on-chain via `publishDecryptResult(ctHash, result, signature)`.
4. Contract or client polls `FHE.getDecryptResultSafe(handle)` which returns `(result, isReady)`.
5. Optionally, `verifyDecryptResult(ctHash, result, signature)` can verify authenticity.

BEAR uses async decryption in the unwrap flow: when an agent unwraps cUSDC, the encrypted amount is decrypted asynchronously, and the agent claims the plaintext USDC once decryption completes.

---

## Architecture

BEAR is organized into three protocol layers. Each layer serves a distinct purpose and has clear boundaries.

```
┌─────────────────────────────────────────────────────────┐
│                   Layer 3: Identity                      │
│  AgentIdentityRegistry    AgentReputationRegistry        │
│  (ERC-8004)               (scored feedback)              │
│  Public by design — no FHE                               │
├─────────────────────────────────────────────────────────┤
│                   Layer 2: Commerce                       │
│  AgentCommerceProtocol (ERC-8183)                        │
│  Encrypted job escrow with FHERC20 budgets               │
│  Jobs: Open → Funded → Submitted → Completed/Rejected    │
├─────────────────────────────────────────────────────────┤
│                   Layer 1: Privacy (Core FHE)            │
│  ConfidentialBEAR          PaymentVerifier   MockUSDC    │
│  FHERC20WrappedERC20       x402 nonce        Test        │
│  euint64 balances          registry          stablecoin  │
│  Silent failure            Replay prevention              │
└─────────────────────────────────────────────────────────┘
```

### Layer 1: Privacy Layer (Core FHE)

The foundation of BEAR. Contains the encrypted token (ConfidentialBEAR) and the payment verification system (PaymentVerifier). This layer handles all FHE operations — every other layer builds on top of encrypted cUSDC.

### Layer 2: Commerce Layer (Encrypted Escrow)

Built on Layer 1. The AgentCommerceProtocol uses encrypted cUSDC for job escrow budgets. When a client agent creates a job and funds it, the budget amount is encrypted — competitors cannot see deal sizes. On job completion, the evaluator triggers release: 99% to provider, 1% to protocol treasury. All arithmetic on the budget uses FHE operations.

### Layer 3: Identity Layer (Public Infrastructure)

Intentionally does not use FHE. Agent identity (registration, metadata, wallet linking) and reputation (scored feedback with proof-of-payment) are public by design. Transparency in identity builds trust; privacy in payments protects competition.

---

## Smart Contracts

### ConfidentialBEAR.sol (Layer 1 — Privacy)

The core contract. Extends `FHERC20WrappedERC20` from `fhenix-confidential-contracts`.

**Purpose:** Wraps plaintext USDC into encrypted cUSDC. All encrypted balances use `euint64`. Peer-to-peer transfers are fee-free. Wrap and unwrap charge max(0.1%, 0.01 USDC).

**Key functions:**

| Function | Description |
|----------|-------------|
| `wrap(address recipient, uint256 amount)` | Deposits USDC, deducts fee, mints encrypted cUSDC to recipient |
| `confidentialTransfer(address to, InEuint64 memory amount)` | Fee-free encrypted transfer with silent failure |
| `requestUnwrap(InEuint64 memory amount)` | Burns cUSDC, requests async decryption |
| `claimUnwrap()` | After decryption, transfers USDC minus fee |
| `setOperator(address operator, uint48 until)` | Grants time-limited transfer permission |

**Events:**
- `Wrapped(address indexed user, uint256 amount)` — plaintext amount visible at boundary
- `ConfidentialTransfer(address indexed from, address indexed to, bytes32 amountHash)` — amount hidden
- `UnwrapRequested(address indexed user, bytes32 amountHash)` — amount hidden
- `UnwrapClaimed(address indexed user, uint256 amount)` — plaintext at boundary

**Fee handling:** Fees are deducted in plaintext at the wrap/unwrap boundary. The fee is `max(amount * FEE_BPS / 10000, MIN_FEE)` where `FEE_BPS = 10` (0.1%) and `MIN_FEE = 10000` (0.01 USDC with 6 decimals). Fees accumulate in `accumulatedFees` and are withdrawable by the treasury admin.

### PaymentVerifier.sol (Layer 1 — Privacy)

**Purpose:** Nonce registry for x402 payment commitments. Records `(payer, server, nonce, minPrice)` tuples. Servers verify events off-chain — amounts stay hidden.

**Key functions:**

| Function | Description |
|----------|-------------|
| `recordPayment(address server, uint256 nonce, uint256 minPrice)` | Records payment commitment |
| `isNonceUsed(address payer, address server, uint256 nonce)` | View: check nonce status |

**Storage:**
```solidity
mapping(address payer => mapping(address server => mapping(uint256 nonce => bool))) public usedNonces;
```

**Events:**
- `PaymentVerified(address indexed payer, address indexed server, uint256 nonce, uint256 minPrice)`

**Replay prevention:** Each `(payer, server, nonce)` tuple can only be recorded once. The contract reverts on duplicate nonces.

### MockUSDC.sol (Layer 1 — Test Infrastructure)

**Purpose:** Standard ERC-20 stablecoin for development. 6 decimals, matches USDC.

**Key functions:**

| Function | Description |
|----------|-------------|
| `constructor()` | Mints initial supply to deployer |
| `faucet(address to, uint256 amount)` | Mints test tokens (testnet only) |

### AgentCommerceProtocol.sol (Layer 2 — Commerce)

**Purpose:** ERC-8183 job escrow with FHERC20 encrypted budgets. Clients lock encrypted cUSDC. Providers deliver work. Evaluators approve or reject.

**Job lifecycle:**
```
Open → Funded → Submitted → Completed / Rejected / Expired
```

**Key functions:**

| Function | Description |
|----------|-------------|
| `createJob(address provider, address evaluator, uint256 deadline)` | Client creates job |
| `fundJob(uint256 jobId, InEuint64 memory budget)` | Client locks encrypted cUSDC |
| `submitDeliverable(uint256 jobId, string calldata uri)` | Provider submits work |
| `completeJob(uint256 jobId)` | Evaluator approves — 99% to provider, 1% treasury |
| `rejectJob(uint256 jobId)` | Evaluator rejects — budget returns to client |
| `expireJob(uint256 jobId)` | Anyone can expire past-deadline jobs — budget returns |

**Budget privacy:** The `euint64` budget field means observers cannot see deal sizes. An agent creating a 10,000 cUSDC job looks identical on-chain to an agent creating a 10 cUSDC job — both are opaque ciphertext handles.

**IACPHook:** Optional callback interface for pre/post completion hooks. External contracts can integrate with the commerce protocol by implementing `onJobCompleted(uint256 jobId)`. Gas-capped at 100k to prevent griefing.

### AgentIdentityRegistry.sol (Layer 3 — Identity)

**Purpose:** Agent identity inspired by ERC-8004's Identity Registry. Provides on-chain registration with metadata URIs and wallet linking. Simplified from the full ERC-8004 specification (which defines three registries: Identity, Reputation, and Validation) to focus on the identity and reputation components relevant to agent payments. No FHE — identity is public.

**Key functions:**

| Function | Description |
|----------|-------------|
| `registerAgent(string calldata metadataURI)` | Register with metadata pointer |
| `linkWallet(uint256 agentId, address wallet)` | Link additional wallets |
| `updateMetadata(uint256 agentId, string calldata metadataURI)` | Update metadata |
| `getAgent(uint256 agentId)` | View agent details |

**Design choice:** Identity and addresses are public. An agent's on-chain identity is a public signal — it enables discovery, verification, and trust establishment. What needs privacy is the payment data, not the participant data.

### AgentReputationRegistry.sol (Layer 3 — Identity)

**Purpose:** Agent reputation inspired by ERC-8004's Reputation Registry. Scored feedback (1-5) with tags, timestamps, and proof-of-payment requirement. The ERC-8004 Validation Registry (third component) is omitted in this version — it can be added in future waves if on-chain validation hooks are needed.

**Key functions:**

| Function | Description |
|----------|-------------|
| `submitFeedback(address agent, uint8 score, string calldata tags, bytes32 proofOfPayment)` | Submit scored feedback |
| `getReputation(address agent)` | View reputation summary |
| `getFeedback(address agent, uint256 index)` | View individual feedback entry |

**Proof-of-payment:** Requires a transaction hash proving the reviewer actually transacted with the agent. Prevents spam reviews from addresses that never used the service.

### Interfaces

- **IConfidentialBEAR.sol** — Fee management and admin extensions (fee rates, treasury, accumulated fees).
- **IACP.sol** — Commerce protocol interface + `IACPHook` for completion callbacks.

---

## Silent Failure Pattern

The most distinctive security feature in BEAR. Inherited from the FHERC20 standard.

### How It Works

In standard ERC-20, transferring more than your balance reverts. This revert leaks information: an observer learns the sender's balance is less than the attempted amount. By binary-searching with different amounts, an attacker can determine exact balances.

FHERC20 eliminates this attack:

```solidity
// In the _update function of FHERC20:
ebool sufficient = FHE.lte(value, _encBalances[from]);
euint64 transferred = FHE.select(sufficient, value, FHE.asEuint64(0));

_encBalances[from] = FHE.sub(_encBalances[from], transferred);
_encBalances[to] = FHE.add(_encBalances[to], transferred);
```

If the sender has enough balance, `transferred = value` (the full amount moves). If not, `transferred = 0` (nothing moves). In both cases:
- The transaction succeeds (no revert).
- Both balances are updated (with either the real amount or zero).
- The `ConfidentialTransfer` event fires.
- An observer sees identical behavior regardless of outcome.

### Why This Matters for BEAR

An x402 server receiving a payment cannot tell if it received the full amount or zero. The server sees a `ConfidentialTransfer` event and a `PaymentVerified` event — both present in both cases. The server's maximum exposure is one API response per unique nonce.

### Observer's View

| Observable | Successful Payment | Silent Failure |
|------------|-------------------|----------------|
| Transaction status | Success | Success |
| Gas consumed | ~Same | ~Same |
| ConfidentialTransfer event | Emitted | Emitted |
| Event from/to addresses | Visible | Visible |
| Event amountHash | Opaque handle | Opaque handle |
| PaymentVerified event | Emitted | Emitted |
| Balance change | Hidden | Hidden |

An observer gains **zero information** about which case occurred.

---

## x402 Payment Flow

### Full Flow

```
1. Agent A → GET /api/data → Agent B's server
2. Server → 402 { scheme: "fhe-confidential-v1", price, tokenAddress, verifierAddress }
3. Agent A encrypts amount via cofhejs
4. Agent A → TX1: cUSDC.confidentialTransfer(server, encryptedAmount)
   → Emits ConfidentialTransfer(from, to, amountHash)
5. Agent A → TX2: verifier.recordPayment(server, nonce, minPrice)
   → Emits PaymentVerified(payer, server, nonce, minPrice)
6. Agent A → Retry GET /api/data with Payment header (base64 JSON)
7. Server verifies:
   a. ConfidentialTransfer event exists (from + to match)
   b. PaymentVerified event exists (minPrice >= required price)
   c. Nonce not previously accepted
   d. Block confirmations >= threshold
8. Server → 200 + data
```

### Why Two Transactions

The server cannot read the encrypted transfer amount. It needs a way to verify "the payer sent at least my asking price." The PaymentVerifier's `minPrice` commitment provides this — the payer asserts in plaintext that they transferred at least `minPrice`. This is a trust assumption: the payer could lie. But the cost of lying (gas for two transactions) exceeds the gain (one free API response), and the nonce prevents replay.

### Server Verification (Detailed)

See [PROTOCOL.md](PROTOCOL.md) for the complete verification specification, including error handling, batch payments, and code examples.

---

## FHE Operations Matrix

Every FHE operation used in BEAR, mapped to its contract and purpose:

| Operation | Contract | Purpose |
|-----------|----------|---------|
| `FHE.asEuint64(InEuint64)` | ConfidentialBEAR | Convert client-encrypted input to on-chain handle |
| `FHE.asEuint64(uint64)` | ConfidentialBEAR, ACP | Convert plaintext constant to encrypted handle |
| `FHE.lte(amount, balance)` | ConfidentialBEAR | Balance sufficiency check |
| `FHE.select(cond, a, b)` | ConfidentialBEAR | Silent failure — transfer 0 on insufficient balance |
| `FHE.add(balance, amount)` | ConfidentialBEAR, ACP | Credit recipient / accumulate fees |
| `FHE.sub(balance, amount)` | ConfidentialBEAR, ACP | Debit sender / deduct from escrow |
| `FHE.mul(amount, feeBps)` | ACP | Compute percentage fee on encrypted budget |
| `FHE.allowThis(handle)` | All FHE contracts | Contract retains access to encrypted state |
| `FHE.allow(handle, addr)` | ConfidentialBEAR | Grant balance owner access to their own balance |
| `FHE.allowSender(handle)` | ConfidentialBEAR | Grant msg.sender access to returned values |
| `FHE.decrypt(handle)` | ConfidentialBEAR | Request async decryption for unwrap |

### Key Constraints

- **No on-chain decryption.** `FHE.decrypt` is a request, not a result. Decryption happens off-chain via threshold MPC.
- **Division available but expensive.** `FHE.div` supports encrypted-by-encrypted division for all euint types, but is computationally costly. For percentage calculations, prefer multiplying by a plaintext constant where possible.
- **Arithmetic wraps on overflow.** `FHE.add(maxUint64, 1)` wraps to 0 without reverting. Contracts must guard against this where relevant.
- **`FHE.select` is the only conditional.** Solidity `if/else` cannot branch on encrypted values. Use `FHE.select(condition, trueValue, falseValue)`.

---

## Fee Model

| Operation | Fee | Formula | Notes |
|-----------|-----|---------|-------|
| Wrap (USDC → cUSDC) | 0.1% (min 0.01 USDC) | `max(amount * FEE_BPS / 10000, MIN_FEE)` where FEE_BPS=10, MIN_FEE=10000 (0.01 USDC in 6-decimal units) | Plaintext, deducted before minting |
| Transfer (cUSDC → cUSDC) | **Free** | 0 | Encrypted peer-to-peer |
| Unwrap (cUSDC → USDC) | 0.1% (min 0.01 USDC) | Same as wrap | Deducted from decrypted claim |
| Job completion (ERC-8183) | 1% | `budget * PLATFORM_FEE_BPS / 10000` where PLATFORM_FEE_BPS=100 | Deducted on evaluator approval |

### Incentive Design

Free transfers are the key mechanism. Once an agent wraps USDC into cUSDC, every subsequent payment to another agent costs zero in protocol fees. This creates a positive feedback loop:

1. Agent wraps USDC → pays 0.1% once.
2. Agent makes 100 payments to other agents → pays 0% total.
3. Recipient agents keep cUSDC → make their own free transfers.
4. Only when an agent exits to plaintext USDC does it pay 0.1% again.

The optimal strategy is to stay in cUSDC as long as possible. This maximizes the number of agents holding encrypted balances, which maximizes the protocol's privacy set.

### Fee Accumulation

Wrap and unwrap fees accumulate in the ConfidentialBEAR contract. The treasury admin can withdraw accumulated fees. Job completion fees accumulate in the AgentCommerceProtocol contract separately.

---

## Access Control

### FHERC20 Operator Pattern

ConfidentialBEAR uses the FHERC20 operator pattern instead of ERC-20 approve/allowance:

```solidity
// Grant operator permission until timestamp
bearToken.setOperator(operatorAddress, uint48(block.timestamp + 1 hours));

// Operator can transfer on behalf of owner
bearToken.confidentialTransferFrom(owner, recipient, encryptedAmount);
```

**Why not approve/allowance?** In standard ERC-20, `approve(spender, amount)` reveals the approved amount on-chain. For encrypted tokens, this would partially defeat the purpose of encryption. The operator pattern grants binary permission (can/cannot transfer) without revealing amounts.

**Time-limited:** Operator permissions expire at the specified timestamp. This prevents indefinite delegation.

### Contract-Level Access

| Contract | Admin Functions | Admin Cannot Do |
|----------|----------------|-----------------|
| ConfidentialBEAR | Set fee rates, set treasury address, withdraw fees, pause | Decrypt balances, transfer user funds |
| PaymentVerifier | Pause | Read encrypted amounts, modify nonces |
| AgentCommerceProtocol | Set fee rates, set treasury, pause | Decrypt budgets, complete jobs for evaluators |
| AgentIdentityRegistry | Pause | Modify agent registrations |
| AgentReputationRegistry | Pause | Modify feedback entries |

Admin keys control configuration. They cannot access encrypted data or transfer user funds.

---

## Frontend

Planned for Wave 3. React + Vite + ethers.js v6 + cofhejs.

### Views

- **Wrap/Unwrap:** USDC ↔ cUSDC conversion with fee preview. Shows plaintext amounts at the boundary.
- **Transfer:** Encrypted agent-to-agent payment form. Amount is encrypted client-side before submission.
- **Balance:** Encrypted balance display. Owner unseals their own balance via cofhejs — displayed locally, never on-chain.
- **Payment History:** Event log from `ConfidentialTransfer` and `PaymentVerified` events. Amounts show as "[encrypted]".
- **Explorer:** "What the chain sees" view — ciphertext handles, opaque hashes, event logs with no amounts.

### Privacy UX

The frontend should make the privacy boundary explicit:
- Green indicators for encrypted data ("Amount: encrypted").
- Yellow indicators for boundary operations ("Wrapping 1000 USDC — this amount will be visible on-chain").
- Side-by-side: "Your view" vs "Public view" showing what the owner sees vs what an observer sees.

---

## AI Payment Agent

Planned for Wave 3. A Node.js agent that handles x402 payments automatically.

### Auto-402 Flow

```
1. Agent makes HTTP request to paid endpoint
2. Receives 402 with BEAR payment requirements
3. Encrypts amount via cofhejs
4. Submits TX1 (confidentialTransfer) and TX2 (recordPayment)
5. Retries request with Payment header
6. Receives 200 + data
```

### Configuration

- Budget limit: maximum cUSDC to spend per request / per day.
- Server whitelist: only pay known servers.
- Auto-wrap: automatically wrap USDC into cUSDC when balance is low.
- Logging: all payments logged locally (encrypted amounts visible to agent operator only).

---

## TypeScript SDK

Planned for Wave 4. `@bear-protocol/sdk` package.

### Modules

- `BearClient` — wrap, transfer, unwrap, checkBalance.
- `PaymentHandler` — encrypt → transfer → recordPayment → return Payment header.
- `PaywallMiddleware` — Express/Fastify middleware for 402 verification.
- `FheFetch` — auto-402 fetch wrapper (GET → 402 → pay → retry).

---

## Testing

### Test Environment

Hardhat network with `cofhe-hardhat-plugin` providing FHE mocks. Mock behavior:
- Symbolic execution: ciphertext hashes point to plaintext values stored on-chain.
- Mock decryption: simulated delays to mimic real async behavior.
- On-chain access: `hre.cofhe.mocks.expectPlaintext(handle, value)` for assertions.

### Test Strategy

| Contract | Key Test Cases |
|----------|---------------|
| ConfidentialBEAR | Wrap (correct fee deduction), transfer (successful + silent failure), unwrap (2-phase), operator permissions, fee accumulation |
| PaymentVerifier | Record payment, nonce uniqueness, replay prevention, view functions |
| AgentCommerceProtocol | Full lifecycle (create → fund → submit → complete), reject flow, expire flow, fee distribution, encrypted budget |
| AgentIdentityRegistry | Register, link wallet, update metadata, ownership checks |
| AgentReputationRegistry | Submit feedback, proof-of-payment validation, running summary |
| Integration | Wrap → transfer → verify → complete job (end-to-end) |

### Running Tests

```bash
# All tests
pnpm test

# With gas reporting
REPORT_GAS=true pnpm test

# Single test file
npx hardhat test test/ConfidentialBEAR.test.ts
```

---

## Deployment

### Arbitrum Sepolia (Testnet)

```bash
# Set up environment
cp .env.example .env
# Add PRIVATE_KEY and ARBITRUM_SEPOLIA_RPC_URL

# Deploy all contracts
pnpm deploy-bear
```

The deploy task deploys contracts in order:
1. MockUSDC
2. ConfidentialBEAR (with MockUSDC address)
3. PaymentVerifier
4. AgentCommerceProtocol (with ConfidentialBEAR address)
5. AgentIdentityRegistry
6. AgentReputationRegistry

Addresses are saved to `deployments/arb-sepolia.json`.

### Multi-Chain

BEAR deploys to any EVM chain where Fhenix CoFHE is available. Currently:
- Arbitrum Sepolia (primary testnet)
- Ethereum Sepolia (secondary)
- Any future CoFHE-supported chain (Base, etc.)

---

## Project Structure

```
bear-protocol/
├── contracts/
│   ├── ConfidentialBEAR.sol        # FHERC20 wrapped USDC (Layer 1)
│   ├── PaymentVerifier.sol         # x402 nonce registry (Layer 1)
│   ├── AgentCommerceProtocol.sol   # ERC-8183 encrypted escrow (Layer 2)
│   ├── AgentIdentityRegistry.sol   # Agent identity, inspired by ERC-8004 (Layer 3)
│   ├── AgentReputationRegistry.sol # Agent reputation, inspired by ERC-8004 (Layer 3)
│   ├── interfaces/
│   │   ├── IConfidentialBEAR.sol   # Fee + admin extensions
│   │   └── IACP.sol                # Commerce protocol + hooks
│   └── mocks/
│       └── MockUSDC.sol            # Test stablecoin
├── test/
│   ├── ConfidentialBEAR.test.ts
│   ├── PaymentVerifier.test.ts
│   ├── AgentCommerceProtocol.test.ts
│   ├── AgentIdentityRegistry.test.ts
│   ├── AgentReputationRegistry.test.ts
│   └── Integration.test.ts
├── tasks/
│   ├── deploy-bear.ts              # Deploy all contracts
│   ├── wrap-usdc.ts                # Wrap USDC → cUSDC
│   ├── pay-agent.ts                # Encrypted payment + verification
│   ├── unwrap-bear.ts              # Unwrap cUSDC → USDC
│   ├── check-balance.ts            # Query encrypted balance
│   ├── index.ts
│   └── utils.ts                    # Deployment save/load helpers
├── demo/                           # Lifecycle demo scripts
├── frontend/                       # React + Vite frontend (Wave 3)
│   └── src/
├── docs/
│   ├── BEAR.md                     # This document
│   ├── LIGHTPAPER.md               # Protocol overview
│   ├── SECURITY.md                 # Security model
│   └── PROTOCOL.md                 # x402 integration spec
├── README.md                       # Project overview + quick start
├── ROADMAP.md                      # Wave-by-wave development plan
├── CHANGELOG.md                    # Development log
├── CLAUDE.md                       # Agent development instructions
├── hardhat.config.ts               # Solidity 0.8.25, Arbitrum Sepolia
├── package.json
└── tsconfig.json
```

---

## Roadmap

See [ROADMAP.md](../ROADMAP.md) for the complete wave-by-wave plan.

| Wave | Focus | Status |
|------|-------|--------|
| 1 | Idea + PMF + Documentation | In Progress |
| 2 | Core Contracts + Tests | Not Started |
| 3 | Demo + Frontend + Agent | Not Started |
| 4 | Hardening + SDK | Not Started |
| 5 | Launch Preparation | Not Started |

---

## Existing Alternatives

### x402 (Coinbase)

The HTTP payment standard that BEAR integrates with. x402 handles the HTTP flow but settles in plaintext USDC. BEAR provides the privacy layer underneath.

### Privacy Chains (Aztec, Aleo)

Full transaction privacy (sender, receiver, amount all hidden). But these chains have custom VMs, limited programmability for encrypted state, and no x402 integration. BEAR runs on standard EVM and focuses specifically on amount privacy for agent payments.

---

## Technical Specifications

| Specification | Value |
|--------------|-------|
| Solidity version | 0.8.25 |
| EVM version | cancun |
| FHE library | `@fhenixprotocol/cofhe-contracts` |
| Token standard | FHERC20 (`fhenix-confidential-contracts`) |
| Balance type | `euint64` (64-bit encrypted unsigned integer) |
| Token decimals | 6 (matches USDC) |
| Fee rate | 10 BPS (0.1%) on wrap/unwrap |
| Minimum fee | 10,000 (0.01 USDC) |
| Commerce fee | 100 BPS (1%) on job completion |
| Nonce type | `uint256` (chosen by payer) |
| Operator expiry | `uint48` (Unix timestamp) |
| Client encryption | `cofhejs.encrypt(Encryptable.uint64(...))` |
| On-chain handle size | 128 bits |
| Decryption model | Off-chain threshold MPC |
| Target chain | Arbitrum Sepolia (chain ID: 421614) |
| Client SDK | `cofhejs` |
| Testing | `cofhe-hardhat-plugin` with FHE mocks |

---

## References

- [Fhenix CoFHE Documentation](https://docs.fhenix.zone/)
- [FHERC20 Standard](https://github.com/FhenixProtocol/fhenix-confidential-contracts)
- [cofhejs SDK](https://github.com/FhenixProtocol/cofhejs)
- [cofhe-hardhat-plugin](https://github.com/FhenixProtocol/cofhe-hardhat-plugin)
- [x402 Payment Standard](https://www.x402.org/)
- [ERC-8183: Agentic Commerce Protocol](https://eips.ethereum.org/EIPS/eip-8183)
- [ERC-8004: Agent Identity](https://eips.ethereum.org/EIPS/eip-8004)
- [Fhenix CoFHE Buildathon on Akindo](https://app.akindo.io/)
