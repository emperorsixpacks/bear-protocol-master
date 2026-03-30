# BEAR Protocol — x402 Payment Flow Specification

> How BEAR integrates with the x402 HTTP payment standard to enable privacy-preserving agent-to-agent micropayments.

---

## Table of Contents

1. [x402 Overview](#x402-overview)
2. [BEAR Payment Scheme](#bear-payment-scheme)
3. [Full Payment Flow](#full-payment-flow)
4. [402 Response Format](#402-response-format)
5. [Payment Header Format](#payment-header-format)
6. [Server Verification](#server-verification)
7. [Client Payment Logic](#client-payment-logic)
8. [Error Handling](#error-handling)
9. [Silent Failure Implications](#silent-failure-implications)
10. [Batch Payments](#batch-payments)
11. [Comparison with Standard x402](#comparison-with-standard-x402)

---

## x402 Overview

The x402 payment standard enables HTTP-native micropayments between AI agents. The flow is modeled on HTTP 402 Payment Required:

1. Client sends a request to a paid API endpoint.
2. Server responds with HTTP 402 and payment requirements.
3. Client makes an on-chain payment.
4. Client retries the request with proof of payment in a `Payment` header.
5. Server verifies the payment and responds with the requested data.

x402 was originated by Coinbase and has processed over $24M in cumulative payment volume, with adoption accelerating as more AI agents come online. The standard settles in plaintext USDC — BEAR adds amount privacy by settling in encrypted cUSDC.

---

## BEAR Payment Scheme

BEAR introduces a new x402 payment scheme: `fhe-confidential-v1`.

When a server supports BEAR payments, its 402 response includes:

```json
{
  "scheme": "fhe-confidential-v1",
  "price": 1000000,
  "tokenAddress": "0x...",
  "verifierAddress": "0x...",
  "recipientAddress": "0x...",
  "chainId": 421614,
  "description": "API access fee (0.01 cUSDC)"
}
```

The `price` field is in plaintext (the server's advertised price). The actual encrypted transfer amount is chosen by the client and is never revealed to the server.

---

## Full Payment Flow

```
Step  Actor       Action
────  ─────       ──────
1     Client      GET /api/data → Server
2     Server      Returns 402 with payment requirements
3     Client      Reads 402 response, extracts payment params
4     Client      Encrypts amount: cofhejs.encrypt(Encryptable.uint64(amount))
5     Client      TX1: cUSDC.confidentialTransfer(recipient, encryptedAmount)
                  → Emits ConfidentialTransfer(from, to, amountHash)
                  → Silent failure: transfers 0 if insufficient balance
6     Client      TX2: verifier.recordPayment(server, nonce, minPrice)
                  → Emits PaymentVerified(payer, server, nonce, minPrice)
7     Client      Retries GET /api/data with Payment header:
                  { scheme, txHash, verifierTxHash, nonce, from, chainId }
8     Server      Verifies:
                  a. ConfidentialTransfer event exists (from + to match)
                  b. PaymentVerified event exists (minPrice >= required price)
                  c. Nonce not previously used
                  d. Block confirmations >= threshold
9     Server      Returns 200 + data
```

### Two-Transaction Pattern

BEAR requires two transactions per payment:

1. **TX1 — Confidential Transfer:** Moves encrypted cUSDC from payer to server. The transfer amount is encrypted. The transaction emits a `ConfidentialTransfer` event with the sender, recipient, and an opaque `amountHash` (the FHE ciphertext handle).

2. **TX2 — Payment Verification:** Records a `(payer, server, nonce, minPrice)` tuple in the PaymentVerifier contract. The `minPrice` is a plaintext commitment — the payer asserts they transferred at least this much. This enables the server to verify "the payer claims to have paid at least my asking price" without seeing the actual encrypted amount.

### Why Two Transactions

The confidential transfer alone does not carry enough information for the server to verify payment. The server cannot read the encrypted amount, so it cannot check "did the payer send at least X?" The PaymentVerifier's `minPrice` commitment bridges this gap — it's a plaintext assertion by the payer that the server can verify.

**Trust assumption:** The payer could lie about `minPrice` (claim a higher amount than actually transferred). However, because the transfer uses silent failure, a payer with insufficient balance would transfer 0 — and still be able to set any `minPrice`. This means the server's verification is based on the payer's honesty plus the nonce-based replay prevention. The server's maximum loss per dishonest payment is one API response.

---

## 402 Response Format

```typescript
interface PaymentRequirements {
  // BEAR scheme identifier
  scheme: "fhe-confidential-v1";

  // Price in token base units (6 decimals for USDC)
  // This is the minimum the server requires
  price: number;

  // ConfidentialBEAR token contract address
  tokenAddress: string;

  // PaymentVerifier contract address
  verifierAddress: string;

  // Server's receiving address for cUSDC
  recipientAddress: string;

  // Chain ID (421614 for Arbitrum Sepolia)
  chainId: number;

  // Human-readable description (optional)
  description?: string;
}
```

The server returns this as a JSON body with HTTP status 402.

---

## Payment Header Format

After making the two on-chain transactions, the client retries with a `Payment` header:

```typescript
interface PaymentHeader {
  // Scheme identifier
  scheme: "fhe-confidential-v1";

  // TX1 hash: confidentialTransfer transaction
  txHash: string;

  // TX2 hash: recordPayment transaction
  verifierTxHash: string;

  // Nonce used in recordPayment
  nonce: number;

  // Payer address (msg.sender of both transactions)
  from: string;

  // Chain ID where transactions were submitted
  chainId: number;
}
```

The header value is base64-encoded JSON:

```
Payment: base64(JSON.stringify(paymentHeader))
```

---

## Server Verification

The server middleware performs these checks in order:

### 1. Decode Payment Header
Parse the base64 JSON from the `Payment` header. Validate all required fields are present.

### 2. Verify ConfidentialTransfer Event (TX1)
```typescript
// Fetch transaction receipt
const receipt = await provider.getTransactionReceipt(paymentHeader.txHash);

// Find ConfidentialTransfer event
const event = receipt.logs.find(log =>
  log.topics[0] === CONFIDENTIAL_TRANSFER_TOPIC
);

// Verify sender matches payer
assert(event.args.from === paymentHeader.from);

// Verify recipient matches server's address
assert(event.args.to === serverAddress);
```

**Note:** The server cannot verify the transfer amount — it is encrypted. The server only verifies that a transfer event was emitted with the correct sender and recipient.

### 3. Verify PaymentVerified Event (TX2)
```typescript
// Fetch transaction receipt
const receipt = await provider.getTransactionReceipt(paymentHeader.verifierTxHash);

// Find PaymentVerified event
const event = receipt.logs.find(log =>
  log.topics[0] === PAYMENT_VERIFIED_TOPIC
);

// Verify payer, server, and nonce match
assert(event.args.payer === paymentHeader.from);
assert(event.args.server === serverAddress);
assert(event.args.nonce === paymentHeader.nonce);

// Verify minPrice meets server's required price
assert(event.args.minPrice >= requiredPrice);
```

### 4. Verify Nonce Freshness
```typescript
// Check on-chain that the nonce is marked as used
const isUsed = await verifier.isNonceUsed(
  paymentHeader.from,
  serverAddress,
  paymentHeader.nonce
);
assert(isUsed === true);

// Check server-side that this nonce hasn't been accepted before
// (prevents replay of the Payment header itself)
assert(!serverNonceCache.has(paymentHeader.nonce));
serverNonceCache.add(paymentHeader.nonce);
```

### 5. Verify Block Confirmations
```typescript
const currentBlock = await provider.getBlockNumber();
const txBlock = receipt.blockNumber;
assert(currentBlock - txBlock >= CONFIRMATION_THRESHOLD);
```

### 6. Grant Access
If all checks pass, the server responds with 200 and the requested data.

---

## Client Payment Logic

The client payment flow:

```typescript
async function handlePayment(
  requirements: PaymentRequirements,
  signer: ethers.Signer
): Promise<PaymentHeader> {
  // 1. Encrypt the payment amount
  const encryptedAmount = await cofhejs.encrypt(
    Encryptable.uint64(requirements.price)
  );

  // 2. Execute confidential transfer (TX1)
  const bearToken = new ethers.Contract(
    requirements.tokenAddress,
    BEAR_ABI,
    signer
  );
  const tx1 = await bearToken.confidentialTransfer(
    requirements.recipientAddress,
    encryptedAmount
  );
  const receipt1 = await tx1.wait();

  // 3. Record payment verification (TX2)
  // Use crypto-safe nonce to avoid collisions across agents
  const nonce = BigInt('0x' + crypto.randomUUID().replace(/-/g, '').slice(0, 16));
  const verifier = new ethers.Contract(
    requirements.verifierAddress,
    VERIFIER_ABI,
    signer
  );
  const tx2 = await verifier.recordPayment(
    requirements.recipientAddress,
    nonce,
    requirements.price
  );
  await tx2.wait();

  // 4. Return payment header
  return {
    scheme: "fhe-confidential-v1",
    txHash: receipt1.hash,
    verifierTxHash: tx2.hash,
    nonce,
    from: await signer.getAddress(),
    chainId: requirements.chainId,
  };
}
```

---

## Error Handling

### Client-Side Errors

| Error | Cause | Recovery |
|-------|-------|----------|
| Encryption failure | cofhejs SDK error | Retry, check input format |
| TX1 reverts | Not possible with FHERC20 (silent failure) | N/A |
| TX2 reverts: "Nonce already used" | Nonce collision | Retry with different nonce |
| TX2 reverts: "MinPrice cannot be zero" | Invalid minPrice parameter | Fix payment logic |
| Insufficient gas | Standard EVM error | Retry with higher gas limit |

### Server-Side Errors

| Error | Cause | Response |
|-------|-------|----------|
| Missing Payment header | Client didn't include proof | Return 402 again |
| Invalid Payment header | Malformed base64/JSON | Return 400 Bad Request |
| TX not found | Invalid txHash | Return 402 (re-pay) |
| Wrong sender/recipient | Payment header doesn't match events | Return 403 Forbidden |
| minPrice too low | Payer committed less than required | Return 402 with updated price |
| Nonce already accepted | Payment header replay | Return 409 Conflict |
| Insufficient confirmations | Transaction too recent | Return 202 Accepted (retry later) |

---

## Silent Failure Implications

The FHERC20 silent failure pattern has direct implications for the x402 flow:

### The Problem
A payer with insufficient cUSDC balance can:
1. Call `confidentialTransfer` — it succeeds (transfers 0).
2. Call `recordPayment` with any `minPrice` — it succeeds (no balance check).
3. Submit a valid Payment header — all events exist, all checks pass.
4. Server grants access — but received 0 cUSDC.

### The Mitigation
The server's loss is bounded at one API response per unique nonce. After granting access:
- The nonce is consumed (cannot be replayed).
- The payer must generate new transactions (and pay gas) for each attempt.
- The gas cost of two transactions exceeds the value of most single API responses.

### Server Strategy
- For low-value endpoints: accept the risk, grant access on first valid Payment header.
- For high-value endpoints: require a minimum confirmed cUSDC balance (owner can unseal their own balance and provide a signed attestation).
- For subscription endpoints: verify payment history over multiple requests before granting bulk access.

---

## Batch Payments

For agents making frequent payments to multiple servers, BEAR supports batch payment recording (planned for Wave 4):

```solidity
function recordBatchPayment(
    address[] calldata servers,
    uint256[] calldata nonces,
    uint256[] calldata minPrices
) external
```

This allows a single TX2 for multiple payment verifications, reducing gas costs for high-frequency agents. Each individual confidential transfer (TX1) is still separate — FHE operations cannot be batched in the same way.

---

## Comparison with Standard x402

| Aspect | Standard x402 (USDC) | BEAR x402 (cUSDC) |
|--------|---------------------|-------------------|
| Payment amount | Visible on-chain | Encrypted (`euint64`) |
| Balance after payment | Visible on-chain | Encrypted |
| Server verification | Checks transfer amount directly | Checks events + minPrice commitment |
| Failed payment | Transaction reverts (leaks balance info) | Silent success with 0 transfer |
| Transactions per payment | 1 (transfer) | 2 (transfer + verification) |
| Gas cost | Lower (single ERC-20 transfer) | Higher (FHE ops + two transactions) |
| Payment scheme | `exact-evm` | `fhe-confidential-v1` |
| Server trust | Trustless (amount verified on-chain) | Bounded trust (minPrice commitment) |
| Privacy | None | Amount + balance privacy |

### Trade-offs

BEAR adds privacy at the cost of:
1. **Higher gas:** Two transactions instead of one, plus FHE operation costs.
2. **Bounded server trust:** The server trusts the payer's minPrice commitment. Maximum loss is one API response per payment.
3. **Complexity:** Client needs cofhejs SDK for encryption. Server needs to verify two events instead of one.

These trade-offs are acceptable for agents that value payment privacy. For agents that don't need privacy, standard x402 with plaintext USDC remains available.
