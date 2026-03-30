# BEAR Protocol — Security Model

> Trust assumptions, threat analysis, and privacy guarantees for BEAR Protocol on Fhenix CoFHE.

---

## Table of Contents

1. [Trust Assumptions](#trust-assumptions)
2. [What FHE Protects](#what-fhe-protects)
3. [What FHE Does Not Protect](#what-fhe-does-not-protect)
4. [Threat Model](#threat-model)
5. [Silent Failure Security](#silent-failure-security)
6. [Operator Pattern Security](#operator-pattern-security)
7. [Wrap/Unwrap Privacy Boundary](#wrapunwrap-privacy-boundary)
8. [Nonce Replay Prevention](#nonce-replay-prevention)
9. [Commerce Layer Security](#commerce-layer-security)
10. [CoFHE Coprocessor Trust](#cofhe-coprocessor-trust)
11. [Known Limitations](#known-limitations)
12. [FHE-Specific Pitfalls](#fhe-specific-pitfalls)

---

## Trust Assumptions

BEAR Protocol's security model rests on the following assumptions:

### 1. Fhenix CoFHE Coprocessor
- **Trusted for computation correctness.** The CoFHE coprocessor correctly evaluates FHE operations (add, sub, mul, lte, select) on ciphertext.
- **Trusted for confidentiality during computation.** The coprocessor processes encrypted data without exposing plaintext to any single operator.
- **Decryption requires threshold agreement.** No single party in the threshold MPC network can decrypt values unilaterally. Decryption requires a threshold of participants to cooperate.

### 2. Underlying Blockchain
- **Arbitrum Sepolia (testnet) provides execution integrity.** Transaction ordering, event emission, and state transitions follow standard EVM guarantees.
- **Block finality follows Arbitrum's model.** Payment verification relies on event confirmation — servers should wait for sufficient block confirmations before granting access.

### 3. Client-Side Encryption
- **The client SDK (`cofhejs`) correctly encrypts inputs.** If the client SDK is compromised, encrypted inputs could be malformed — but this only harms the user submitting them, not the protocol.
- **Client-side encryption uses `cofhejs.encrypt()`.** Applications encrypt values before submitting them to contracts.

### 4. Smart Contract Code
- **Contracts are not upgradeable by default.** Deployed contract logic is immutable. Any upgrade requires redeployment and migration.
- **Admin roles (where present) are trusted for configuration**, not for accessing encrypted data. Admin keys cannot decrypt balances.

---

## What FHE Protects

| Data | Protection | Mechanism |
|------|-----------|-----------|
| cUSDC balances | Encrypted at rest and during computation | `euint64` handles on-chain, ciphertext in DA layer |
| Transfer amounts | Hidden from all observers | `FHE.select` + encrypted arithmetic |
| Escrow budgets (ERC-8183) | Job deal sizes hidden | `euint64` budget in AgentCommerceProtocol |
| Balance sufficiency | Hidden — silent failure prevents inference | `FHE.select(FHE.lte(value, balance), value, 0)` |
| Payment amounts in x402 | Server sees `minPrice` commitment, not actual amount | PaymentVerifier records minPrice, not transfer amount |

---

## What FHE Does Not Protect

| Data | Visibility | Reason |
|------|-----------|--------|
| Participant addresses | Public | Required for x402 compliance and EVM transaction model |
| Transaction existence | Public | Events are emitted for all transfers (including silent failures) |
| Wrap amounts | Public | Entering the encrypted domain requires a plaintext USDC deposit |
| Unwrap amounts | Public | Exiting the encrypted domain produces a plaintext USDC claim |
| Transaction timing | Public | Block timestamps and ordering are visible |
| Agent identity | Public | AgentIdentityRegistry is intentionally transparent |
| Reputation scores | Public | AgentReputationRegistry is intentionally transparent |
| Gas consumption | Public | FHE operations have characteristic gas patterns |

### Privacy Boundary

The encrypted domain begins at `wrap()` and ends at `claimUnwrap()`. Between these two events, all financial data is encrypted. The wrap and unwrap operations are the only privacy boundaries — they are visible by design.

```
PLAINTEXT                 ENCRYPTED                  PLAINTEXT
─────────── wrap() ──────────────────── unwrap() ───────────────
  USDC deposit           cUSDC balances              USDC claim
  (visible)              cUSDC transfers             (visible)
                         cUSDC escrow budgets
                         (all hidden)
```

**Recommendation for maximum privacy:** Agents should wrap USDC in large batches (reducing frequency of observable deposits) and minimize unwrap operations. Free peer-to-peer transfers incentivize staying in the encrypted layer.

---

## Threat Model

### Threat 1: Passive Chain Observer
**Attacker:** Anyone reading blockchain state and events.
**Goal:** Determine how much Agent A paid Agent B.
**Mitigation:** Transfer amounts are `euint64` — the observer sees a ciphertext handle (128-bit identifier), not a value. Silent failure makes even failed transfers indistinguishable from successful ones.

### Threat 2: Payment Server Trying to Learn Balances
**Attacker:** A server receiving x402 payments.
**Goal:** Determine the payer's total balance.
**Mitigation:** The server sees a `ConfidentialTransfer` event (no amount) and a `PaymentVerified` event (minPrice commitment). The `minPrice` reveals a lower bound on what the payer was willing to pay, not their balance. The silent failure pattern means even a server receiving zero-value transfers cannot infer "balance < requested amount" because it cannot distinguish zero-value from full-value transfers.

### Threat 3: Front-Running / MEV
**Attacker:** Validators or MEV bots observing the mempool.
**Goal:** Extract value from pending transactions.
**Mitigation:** Since transfer amounts are encrypted, front-runners cannot determine the economic value of a pending transfer. However, they can still observe that a transfer is occurring and may front-run the transaction existence (not the amount). Wrap/unwrap operations are vulnerable to standard MEV because they involve plaintext amounts.

### Threat 4: Correlation Analysis
**Attacker:** Sophisticated observer correlating multiple data points.
**Goal:** Infer approximate balances or payment sizes from patterns.
**Vectors:**
- Wrap/unwrap amounts are public — if Agent A wraps exactly 1000 USDC then makes one transfer, the transfer is likely ~1000 USDC minus fees.
- Transaction frequency between two addresses reveals relationship intensity.
- Gas patterns may differ between large and small FHE operations (though CoFHE's coprocessor model reduces this).
**Mitigation:** Agents should wrap in bulk (not 1:1 with payments), vary timing, and minimize unwrap frequency. Protocol design cannot fully prevent correlation analysis — this is an inherent limitation of any system with public transaction existence.

### Threat 5: Compromised Threshold Decryption Network
**Attacker:** Colluding threshold MPC participants.
**Goal:** Decrypt all encrypted balances.
**Mitigation:** This is the fundamental trust assumption of Fhenix CoFHE. If a threshold of MPC participants collude, they can decrypt any value. BEAR inherits this trust model — it cannot provide stronger guarantees than the underlying FHE infrastructure. In production, Fhenix's threshold network includes geographically and organizationally diverse participants.

### Threat 6: Admin Key Compromise
**Attacker:** Someone who obtains the deployer/admin private key.
**Goal:** Drain protocol fees, pause contracts, modify parameters.
**Mitigation:** Admin keys control configuration (fee rates, treasury address, pause) but cannot decrypt encrypted balances or transfer user funds. The worst case is fee manipulation or contract pausing — not theft of encrypted balances. Production deployments should use multisig admin.

---

## Silent Failure Security

The FHERC20 silent failure pattern is the most important security feature in BEAR:

```solidity
ebool sufficient = FHE.lte(value, _encBalances[from]);
euint64 transferred = FHE.select(sufficient, value, FHE.asEuint64(0));
_encBalances[from] = FHE.sub(_encBalances[from], transferred);
_encBalances[to] = FHE.add(_encBalances[to], transferred);
```

### Why Silent Failure Is Necessary

If a transfer reverted on insufficient balance, an observer could binary-search a user's balance: attempt transfers of 1000, 500, 750, etc., and observe which ones revert. The revert/success boundary reveals the exact balance.

Silent failure eliminates this attack vector entirely. Every transfer succeeds (the transaction does not revert). The transferred amount is either the requested value or zero — but this is encrypted, so no one can tell which.

### Impact on Servers

A server receiving an x402 payment may grant one API response before confirming the transfer amount (which it cannot see). If the transfer silently failed:
- The server loses at most one response.
- The attacker gains no information about the payer's balance.
- The attacker's nonce is consumed (cannot replay).

This is bounded, acceptable risk.

---

## Operator Pattern Security

FHERC20 uses the operator pattern instead of ERC-20's approve/allowance:

```solidity
setOperator(address operator, uint48 until)
```

### Why Not Approve/Allowance

In standard ERC-20, `approve(spender, amount)` reveals the approved amount on-chain. For encrypted tokens, this would leak information about how much the owner is willing to spend — partially defeating the purpose of encryption.

The operator pattern grants binary permission: an address either is or isn't an operator for the owner, with a time limit. No amounts are revealed.

### Security Properties
- **Time-limited:** Operator permissions expire at `until` timestamp.
- **Binary:** No amount information leaks — operator can transfer any amount (subject to encrypted balance check).
- **Revocable:** Owner can set `until = 0` to immediately revoke.
- **Per-owner:** Each owner independently controls their operator list.

---

## Wrap/Unwrap Privacy Boundary

### Wrap Security
- `wrap(uint256 amount)` takes plaintext USDC and mints encrypted cUSDC.
- The plaintext amount is visible in the transaction calldata and in the `Wrapped` event.
- Fee is deducted from the plaintext amount before minting.
- **Risk:** The wrap amount reveals how much USDC entered the encrypted domain.

### Unwrap Security
- Unwrap is a 2-phase process to handle async FHE decryption:
  1. `requestUnwrap(InEuint64 memory amount)` — burns encrypted cUSDC, requests decryption.
  2. `claimUnwrap()` — after decryption, transfers plaintext USDC minus fee.
- The claim amount is visible in the `UnwrapClaimed` event.
- **Risk:** The unwrap amount reveals how much USDC exited the encrypted domain.

### Minimizing Boundary Exposure
- Wrap in large batches (e.g., weekly or monthly) to decouple deposit amounts from individual payment amounts.
- Keep funds in cUSDC as long as possible — free transfers incentivize this.
- If possible, receive payments in cUSDC rather than wrapping yourself — reduces wrap events.

---

## Nonce Replay Prevention

The PaymentVerifier uses a three-dimensional nonce mapping:

```solidity
mapping(address payer => mapping(address server => mapping(uint256 nonce => bool))) usedNonces;
```

- Each `(payer, server, nonce)` tuple can only be used once.
- The nonce is chosen by the payer and included in the x402 Payment header.
- Servers should validate nonce freshness before granting access.
- **Attack vector:** If a server does not check nonces, a payer could replay a Payment header. The PaymentVerifier prevents on-chain replay, but the server must also validate.

---

## Commerce Layer Security

### Escrow Safety
- Client funds are locked in the AgentCommerceProtocol as encrypted cUSDC.
- Only the designated evaluator can release funds (via `completeJob` or `rejectJob`).
- Job expiry allows client to reclaim funds if evaluator is unresponsive.
- Budget amount is `euint64` — observers cannot see deal sizes.

### Fee Distribution
- On job completion: 99% to provider, 1% to protocol treasury.
- Fee calculation happens on encrypted values — the exact fee amount is not visible.
- Treasury accumulates encrypted fees, which can be unwrapped by the admin.

---

## CoFHE Coprocessor Trust

### Architecture
- Smart contracts emit FHE operation handles.
- The CoFHE coprocessor (off-chain) computes on full ciphertext.
- Results are published back as 128-bit handles stored on-chain.
- Actual ciphertext is stored in the Data Availability layer, not on-chain.

### Trust Surface
| Component | Trust Level | Consequence of Compromise |
|-----------|------------|--------------------------|
| CoFHE compute engine | High | Incorrect computation results |
| Threshold MPC network | High | Unauthorized decryption of all values |
| DA layer | Medium | Loss of ciphertext availability (not confidentiality) |
| Smart contracts | Low (verifiable) | Logic bugs, not confidentiality breaks |
| Client SDK | Low (user-side) | Malformed inputs, only harms submitter |

### What BEAR Cannot Protect Against
- **CoFHE infrastructure compromise:** If the FHE coprocessor is compromised, all computations may be incorrect or all values may be decryptable. This is the foundational trust assumption.
- **Threshold collusion:** If enough MPC participants collude, all encrypted values can be decrypted. BEAR inherits this risk from Fhenix.
- **Protocol bugs:** Standard smart contract risks (reentrancy, logic errors) apply. FHE does not make contracts bug-free — it makes balances private.

---

## Known Limitations

1. **Wrap/unwrap amounts are public.** The encrypted domain has clearly defined entry and exit points. Agents wrapping exactly the amount they plan to spend leak that information.

2. **Transaction existence is public.** An observer can see that Agent A transferred to Agent B — they just can't see how much. Relationship mapping is still possible.

3. **Gas patterns may leak information.** FHE operations have varying gas costs depending on operand sizes. A sophisticated attacker might infer approximate values from gas consumption, though CoFHE's coprocessor model makes this harder than on-chain FHE.

4. **Silent failure is not provable.** A payer who silently fails a payment cannot prove to a third party that the payment failed. This is by design — but it means dispute resolution requires trust in the evaluator (for escrow) or acceptance of bounded loss (for x402).

5. **No amount-range proofs.** BEAR does not support proving "my balance is above X" without decrypting. The PaymentVerifier's `minPrice` commitment is a plaintext assertion by the payer, not a cryptographic proof of balance.

---

## FHE-Specific Pitfalls

These are common implementation errors in FHE contracts that BEAR must avoid:

### 1. Missing `allowThis`
If a contract stores an encrypted value but forgets `FHE.allowThis(handle)`, it cannot read or operate on that value in subsequent transactions. The value is permanently inaccessible to the contract.

### 2. Unnecessary `allowThis` on Intermediates
Calling `FHE.allowThis` on intermediate computation values (that are used and discarded in the same transaction) wastes gas. Only call `allowThis` on values stored in contract state.

### 3. Permission Leaks
Calling `FHE.allow(handle, untrustedAddress)` grants that address the ability to decrypt the value via the threshold network. Only grant access to addresses that should legitimately see the plaintext.

### 4. Overflow Assumptions
FHE arithmetic wraps on overflow — it does not revert. `FHE.add(maxUint64, 1)` wraps to 0, silently. Contracts must account for this or use `FHE.select` to guard against overflow conditions.

### 5. Branching on Encrypted Data
`if (encryptedValue > threshold)` is not possible — encrypted data cannot be used in Solidity control flow. Use `FHE.select(condition, valueIfTrue, valueIfFalse)` for all conditional logic on encrypted data.

### 6. Decryption Timing
Decryption is asynchronous in CoFHE. `FHE.decrypt(handle)` does not return the plaintext immediately — it requests decryption from the off-chain threshold MPC network. The result is published on-chain via `publishDecryptResult(ctHash, result, signature)`. Applications poll using `FHE.getDecryptResultSafe(handle)` which returns `(result, isReady)`. Authenticity can be verified via `verifyDecryptResult(ctHash, result, signature)`.
