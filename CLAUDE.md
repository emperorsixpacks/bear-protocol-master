# BEAR Protocol — Blindfolded Encrypted Agent Routing

## What This Is
A Fhenix CoFHE buildathon project. Privacy-preserving payment infrastructure for AI agents. Wraps plaintext USDC into encrypted cUSDC (FHERC20), enabling confidential agent-to-agent transfers where amounts and balances are never visible on-chain. Integrates with x402 payment standard for HTTP 402 micropayment flows.

## Tech Stack
- Solidity 0.8.25 (evmVersion: cancun)
- Fhenix CoFHE: `@fhenixprotocol/cofhe-contracts` for FHE ops
- FHERC20: `fhenix-confidential-contracts` for confidential token standard (euint64 balances, operator-based auth)
- Hardhat + `cofhe-hardhat-plugin` for testing with FHE mocks
- TypeScript, ethers.js v6, React + Vite

## Architecture — Three Layers
1. **Privacy Layer** (Core FHE): ConfidentialBEAR (FHERC20WrappedERC20), PaymentVerifier, MockUSDC
2. **Commerce Layer** (Encrypted Escrow): AgentCommerceProtocol (ERC-8183 with FHERC20 budget)
3. **Identity Layer** (Public Infrastructure): AgentIdentityRegistry (inspired by ERC-8004), AgentReputationRegistry (inspired by ERC-8004)

## FHE Patterns (CRITICAL)
- Encrypted types: `euint64`, `ebool`, `eaddress` — import from `@fhenixprotocol/cofhe-contracts/FHE.sol`
- Convert input: `FHE.asEuint64(InEuint64 memory)` or `FHE.asEuint64(uint64)`
- Operations: `FHE.mul()`, `FHE.lte()`, `FHE.gte()`, `FHE.add()`, `FHE.sub()`, `FHE.select()`
- Access control: `FHE.allowThis(handle)`, `FHE.allowSender(handle)`, `FHE.allow(handle, addr)`
- Decryption is OFF-CHAIN via threshold MPC — no instant on-chain decryption
- Async decrypt pattern: call `FHE.decrypt(handle)` to request, then poll `FHE.getDecryptResultSafe(handle)` which returns `(result, isReady)`
- Results published on-chain via `publishDecryptResult` / verified via `verifyDecryptResult`
- Only call `allowThis` on values the contract needs to read later — NOT on intermediate computation values (wastes gas)
- `FHE.select` is the ONLY way to branch on encrypted data (no if/else on ciphertext)
- Arithmetic wraps on overflow (does not revert — preserves confidentiality)

## FHERC20 Specifics
- All balances use `euint64` (NOT euint128)
- Authorization uses operator pattern: `setOperator(address, uint48 until)` — NOT approve/allowance
- Transfers: `confidentialTransfer()` / `confidentialTransferFrom()` — standard `transfer()` reverts
- Silent failure pattern: insufficient balance transfers 0 instead of reverting (preserves privacy)
- Unwrap is 2-phase: burn cUSDC → request decryption → claim USDC after decryption completes

## Silent Failure Pattern
```solidity
// If transfer amount > sender balance, transferred becomes 0
ebool sufficient = FHE.lte(value, _encBalances[from]);
euint64 transferred = FHE.select(sufficient, value, FHE.asEuint64(0));
```
Both sender and receiver balances are always updated (with potentially 0 transferred). Events always fire. An observer cannot distinguish a successful payment from a failed one. This is a feature, not a bug.

## Fee Model
- Wrap/Unwrap: max(0.1%, 0.01 USDC) — plaintext fee deducted at boundary
- Transfer (cUSDC → cUSDC): FREE — incentivizes staying in encrypted layer
- Job completion (ERC-8183): 1% platform fee

## Testing
- Run: `npx hardhat test` (uses hardhat network with FHE mocks)
- Initialize cofhejs: `await cofhejs_initializeWithHardhatSigner(signer)` from `cofhe-hardhat-plugin`
- Encrypt: `await cofhejs.encrypt(Encryptable.uint64(value))`
- Assert FHE values: `await hre.cofhe.mocks.expectPlaintext(handle, expectedValue)`

## Task Pattern
- Tasks use `export * from './task-name'` in `tasks/index.ts` (NOT `import`)
- Save deployments: `saveDeployment(network.name, 'ContractName', address)` from `./utils`
- Load deployments: `getDeployment(network.name, 'ContractName')` from `./utils`

## DO NOT TOUCH (Working Systems)
- `contracts/Counter.sol` — starter template, leave as-is
- `test/Counter.test.ts` — starter template tests
- `tasks/deploy-counter.ts`, `tasks/increment-counter.ts`, `tasks/reset-counter.ts` — starter tasks
- `tasks/utils.ts` — shared deployment helpers
- `hardhat.config.ts` — configured correctly, do not modify

## DO NOT REDO (Completed Work)
Check `CHANGELOG.md` before starting any task. If it's already logged as done, skip it.

## CHANGELOG Rule
**Every change must be logged in `CHANGELOG.md` before committing.** Entry format: what changed, why, which files.

## Commit Convention
`feat:`, `fix:`, `test:`, `docs:` prefixes. One commit per logical unit.
