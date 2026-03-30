# BEAR Protocol — Roadmap

> Blindfolded Encrypted Agent Routing — Fhenix CoFHE Buildathon on Akindo

## Current Status: Wave 1 Complete

---

## Wave 1: Idea + PMF + Documentation

**Focus:** Establish the protocol's identity, architecture, and technical foundation through comprehensive documentation. Validate that encrypted agent payments is a real problem with a viable FHE-based solution.

### Deliverables
- [x] Project scaffolding from `cofhe-hardhat-starter`
- [x] Design specification (`docs/superpowers/specs/2026-03-30-bear-design.md`)
- [x] README with architecture overview and quick start
- [x] BEAR.md — deep technical specification
- [x] LIGHTPAPER.md — protocol overview for judges and partners
- [x] SECURITY.md — security model and trust assumptions
- [x] PROTOCOL.md — x402 payment flow integration specification
- [x] ROADMAP.md — this document
- [x] CLAUDE.md — agent instructions for development
- [x] CHANGELOG.md — development log

### Key Decisions Made
- **Architecture:** Three-layer design (Privacy → Commerce → Identity)
- **Chain:** Arbitrum Sepolia (testnet), portable to any chain where Fhenix CoFHE deploys
- **Token standard:** FHERC20WrappedERC20 with `euint64` balances
- **Fee model:** Free encrypted transfers, 0.1% on wrap/unwrap, 1% on job completion
- **Silent failure:** Insufficient balance transfers 0 (not revert) — privacy feature
- **SDK:** Deferred to Wave 4 (contracts must stabilize first)
- **Frontend:** Deferred to Wave 3 (contracts + tests come first)

---

## Wave 2: Core Contracts + Tests

**Focus:** Implement all six smart contracts with full test coverage. Deploy to Arbitrum Sepolia.

### Contracts to Build

#### 1. MockUSDC.sol
- Standard OpenZeppelin ERC20 ("Mock USDC", "mUSDC", 6 decimals)
- Mints initial supply to deployer
- Public `faucet(address to, uint256 amount)` for testnet use

#### 2. ConfidentialBEAR.sol (Privacy Layer — Core)
- Extends FHERC20WrappedERC20 from `fhenix-confidential-contracts`
- Wraps MockUSDC into encrypted cUSDC with `euint64` balances
- `wrap(address recipient, uint256 amount)` — deducts max(0.1%, 0.01 USDC) fee, mints encrypted cUSDC to recipient
- `confidentialTransfer(address to, InEuint64 memory amount)` — fee-free encrypted transfer
- Silent failure pattern: transfers 0 on insufficient balance (no revert)
- `requestUnwrap(InEuint64 memory amount)` — burns cUSDC, requests async decryption
- `claimUnwrap()` — after decryption completes, transfers plaintext USDC minus fee
- Fee accumulation: `accumulatedFees` mapping, treasury withdrawal by admin
- Events: `Wrapped(address indexed, uint256 amount)`, `UnwrapRequested(address indexed, bytes32 amountHash)`, `UnwrapClaimed(address indexed, uint256 amount)`, `ConfidentialTransfer(address indexed from, address indexed to, bytes32 amountHash)`

#### 3. PaymentVerifier.sol (Privacy Layer — x402)
- Nonce registry for x402 payment verification
- `recordPayment(address server, uint256 nonce, uint256 minPrice)` — records payment commitment
- `usedNonces` mapping prevents replay: `mapping(address => mapping(address => mapping(uint256 => bool)))`
- Events: `PaymentVerified(address indexed payer, address indexed server, uint256 nonce, uint256 minPrice)`
- View function: `isNonceUsed(address payer, address server, uint256 nonce) returns (bool)`

#### 4. AgentCommerceProtocol.sol (Commerce Layer)
- ERC-8183 job escrow with FHERC20 encrypted budgets
- Job lifecycle: `Open → Funded → Submitted → Completed / Rejected / Expired`
- `createJob(address provider, address evaluator, uint256 deadline)` — client creates job
- `fundJob(uint256 jobId, InEuint64 memory budget)` — client locks encrypted cUSDC
- `submitDeliverable(uint256 jobId, string calldata uri)` — provider submits work
- `completeJob(uint256 jobId)` — evaluator approves, 99% to provider, 1% to treasury
- `rejectJob(uint256 jobId)` — evaluator rejects, budget returns to client
- Job budget is `euint64` — observers cannot see deal sizes
- IACPHook interface for pre/post completion callbacks

#### 5. AgentIdentityRegistry.sol (Identity Layer)
- Agent identity inspired by ERC-8004's Identity Registry — on-chain registration
- Auto-incrementing agent IDs
- `registerAgent(string calldata metadataURI)` — registers with metadata pointer
- `linkWallet(uint256 agentId, address wallet)` — links additional wallets
- `updateMetadata(uint256 agentId, string calldata metadataURI)` — updates metadata
- Ownable2Step + Pausable for admin safety
- No FHE — identity is public by design

#### 6. AgentReputationRegistry.sol (Identity Layer)
- Agent reputation inspired by ERC-8004's Reputation Registry
- `submitFeedback(address agent, uint8 score, string calldata tags, bytes32 proofOfPayment)` — scored feedback
- Running summary: `totalFeedback`, `totalScore` per agent
- Requires proof-of-payment (transaction hash) to prevent spam
- No FHE — reputation signals are public

### Interfaces
- `IConfidentialBEAR.sol` — fee + admin extensions for ConfidentialBEAR
- `IACP.sol` — commerce protocol interface + IACPHook

### Tests
- ConfidentialBEAR: wrap, transfer, silent failure, unwrap lifecycle, fee calculation
- PaymentVerifier: record payment, replay prevention, nonce queries
- AgentCommerceProtocol: full job lifecycle, encrypted budget, fee distribution
- AgentIdentityRegistry: register, link wallet, update metadata
- AgentReputationRegistry: submit feedback, proof-of-payment validation
- Integration: wrap USDC → transfer → verify payment → complete job

### Hardhat Tasks
- `deploy-bear` — deploys all 6 contracts in sequence
- `wrap-usdc` — wraps USDC into cUSDC
- `pay-agent` — encrypted transfer + payment verification
- `unwrap-bear` — unwrap cUSDC back to USDC
- `check-balance` — query encrypted balance (owner only)

### Deliverable
- All 6 contracts compiled and tested with FHE mocks
- Full test suite with gas reporting
- Hardhat tasks for complete lifecycle
- Testnet deployment on Arbitrum Sepolia

---

## Wave 3: Demo + Frontend + Agent

**Focus:** Build a visual demonstration of the protocol. React frontend for wrapping, transferring, and verifying payments. AI payment agent for automated x402 flows.

### Frontend
- React + Vite + ethers.js v6 + cofhejs
- Wallet connection (MetaMask / injected provider)
- **Wrap/Unwrap view:** USDC ↔ cUSDC conversion with fee preview
- **Transfer view:** Encrypted agent-to-agent payment form
- **Balance view:** Encrypted balance display (owner only, via unseal)
- **Payment history:** Event log from ConfidentialTransfer + PaymentVerified events
- **Explorer view:** "What the chain sees" — shows ciphertext handles, not values
- Dark theme, responsive design

### AI Payment Agent
- Node.js agent using cofhejs for client-side encryption
- Auto-402 flow: GET → 402 → encrypt → pay → retry
- Watches for incoming 402 responses and handles payment automatically
- Configurable budget limits and server whitelist
- Logs all payments (encrypted amounts visible only to agent operator)

### Demo Scripts
- End-to-end lifecycle: deploy → mint USDC → wrap → transfer → verify → unwrap
- Multi-agent scenario: Agent A pays Agent B for API access
- Silent failure demo: payment with insufficient balance (transfers 0, events fire, observer sees nothing)

### Deliverable
- Working frontend with wrap/transfer/unwrap flows
- AI payment agent with auto-402 capability
- Demo scripts for buildathon presentation
- Testnet deployment with verified contracts

---

## Wave 4: Hardening + SDK

**Focus:** TypeScript SDK for third-party integration. Security hardening. Gas optimization. Batch payment support.

### TypeScript SDK
- `@bear-protocol/sdk` package
- `BearClient` class: wrap, transfer, unwrap, checkBalance
- `PaymentHandler`: encrypt → transfer → recordPayment → return Payment header
- `PaywallMiddleware`: Express/Fastify middleware for 402 verification
- `FheFetch`: auto-402 fetch wrapper
- Types: `PaymentHeader`, `PaymentRequirements`, `VerificationResult`

### Contract Hardening
- Role-based access control (OpenZeppelin AccessControl): ADMIN, TREASURY, PAUSER roles
- Pause mechanism for emergencies (OpenZeppelin Pausable)
- Parameter bounds checking on all admin functions
- Rich events for all state transitions
- Gas optimization: minimize `allowThis` calls, storage packing for non-encrypted fields

### Batch Payments
- `recordBatchPayment(address[] servers, uint256[] nonces, uint256[] minPrices)` — single TX for multiple payments
- Reduces gas for high-frequency agent payment patterns

### Gas Benchmarks
- Document FHE operation costs per function
- Compare: wrap vs transfer vs unwrap gas costs
- Identify optimization opportunities

### Deliverable
- Published TypeScript SDK
- Hardened contracts with access control
- Batch payment support
- Gas benchmark report

---

## Wave 5: Launch Preparation

**Focus:** Production readiness narrative, final deployment, demo video.

### Smart Contracts
- Self-audit against common FHE pitfalls:
  - Missing `allowThis` on stored encrypted values
  - Permission leaks (granting access to unintended parties)
  - Intermediate value gas waste (unnecessary `allowThis` on temp values)
  - Overflow behavior (arithmetic wraps, doesn't revert)
- Final testnet deployment with verified source on block explorer
- Reproducible deployment scripts

### Documentation
- Architecture diagram: 3-layer system (Privacy → Commerce → Identity)
- Security model: what FHE protects, trust assumptions, oracle dependencies
- Comparison table: BEAR vs plaintext USDC payments (privacy advantage)
- Roadmap to mainnet: what's needed post-buildathon (real USDC, audits, multi-chain)

### Demo Video
3-minute video showing:
1. Agent wraps USDC into encrypted cUSDC (balance hidden)
2. Agent makes payment to API server (amount hidden, events fire)
3. Server verifies payment via events (never sees amount)
4. Silent failure: insufficient balance payment looks identical to successful one
5. Explorer view: all an observer sees are ciphertext handles
6. Agent unwraps remaining cUSDC back to USDC

### Narrative
- Frame around AI agent economy: $24M+ cumulative x402 volume, growing rapidly
- FHE is the only technology enabling computation on persistent encrypted state
- ZK proofs verify but don't compute on encrypted data
- MPC requires multi-party coordination for every operation
- TEEs require hardware trust assumptions
- Only FHE lets a smart contract update encrypted balances without seeing values

### Deliverable
- Production-ready narrative and documentation
- Demo video (3 minutes)
- Final testnet deployment on Arbitrum Sepolia
- Published SDK package

---

## Technical Constraints (verified from Fhenix CoFHE documentation)

| Constraint | Detail |
|------------|--------|
| FHERC20 balance type | `euint64` — all contracts must use euint64 |
| FHERC20 authorization | Operator pattern (`setOperator`), NOT approve/allowance |
| FHERC20 transfer | `confidentialTransfer()` / `confidentialTransferFrom()` — standard `transfer()` reverts |
| FHE decryption | Off-chain threshold MPC + `publishDecryptResult` — not on-chain |
| FHE branching | `FHE.select(cond, a, b)` — only way to branch on encrypted data |
| FHE overflow | Arithmetic wraps (does not revert — preserves confidentiality) |
| Client encryption | `cofhejs.encrypt(Encryptable.uint64(...))` via cofhejs SDK |
| On-chain storage | 128-bit handles on-chain, actual ciphertext in DA layer |

