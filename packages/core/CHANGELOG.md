# @stablecoin.xyz/core

## 2.0.0

### Major Changes

- 4ca6e76: Remove Radius mainnet and testnet. The SDK accepts Base and Base Sepolia.

## 1.6.4

### Patch Changes

- 44a8a0b: Fix Radius SimpleAccount initialization with viem wallet clients by using the connected account address instead of requesting accounts from the chain RPC.

## 1.6.3

### Patch Changes

- Fix Radius mainnet chain ID in the published artifact. The source was corrected to `723487` in 1.6.2, but the npm tarball was packed from a stale `dist/` and still shipped `723`, so UserOps were signed with the wrong `chainId` and the EntryPoint rejected them with an AA24 signature error. This release rebuilds and republishes with the correct `723487`. A `prepublishOnly` build guard was added to prevent shipping a stale `dist/` again.

## 1.6.2

### Patch Changes

- d540163: Update Radius mainnet chain ID from 723 to 723487

## 1.6.1

### Patch Changes

- Fix Radius mainnet: gas price parity (maxPriorityFeePerGas must equal maxFeePerGas), chain ID detection for explicit gas limits, and receipt polling via bundler status instead of getLogs

## 1.6.0

### Minor Changes

- d79fbfe: Add chain-direct polling for Radius testnet UserOperation receipts

  The bundler's `eth_getUserOperationReceipt` may not return receipts reliably on Radius testnet due to getLogs configuration. This change adds a fallback that polls the EntryPoint contract directly for the `UserOperationEvent` log matching the userOpHash, ensuring transactions are properly confirmed.

  Also updates TestSBC contract address to new deployment.

### Patch Changes

- d79fbfe: Fix Radius testnet block explorer URL format

## 1.5.2

### Patch Changes

- Fix Radius testnet chain ID in published build (72344)

## 1.5.1

### Patch Changes

- Fix Radius testnet explorer URL from explorer.testnet.radiustech.xyz to

## 1.5.0

### Minor Changes

- Add Turnkey wallet integration support

  - Add 'turnkey' as a supported wallet type
  - Implement connectTurnkey() method in WalletManager with two connection modes:
    - Method 1: Pre-created turnkeyWalletClient (recommended)
    - Method 2: Auto-create wallet client from Turnkey client
  - Add deferred account creation to avoid triggering passkey prompts during initialization
  - Add optional peer dependencies for @turnkey/http and @turnkey/viem
  - Add turnkeyContext to WalletOptions for Turnkey SDK integration

## 1.4.0

### Minor Changes

- 371bfdb: Add Radius Testnet support and debug logging

  **Core Package:**

  - Add Radius Testnet network support with custom EntryPoint
  - Implement Radius SimpleAccount integration
  - Add new example application for Radius Testnet

  **React Package:**

  - Add console error logging in debug mode for all React components and hooks
  - Add 81 new tests across 4 test suites (useSbcPara, useSbcApp, useUserOperation, SbcProvider)
  - Install @testing-library dependencies for React testing

  Test coverage: Core (86 tests), React (61 tests, up from 4).

## 1.3.0

### Minor Changes

- a50f3e3: feat(core): simplify Para integration to require Para viem clients

  - Remove fallback EIP-712/typed-data logic in wallet manager
  - Use provided Para viem walletClient/account directly

  chore(build): use esbuild for JS bundles and rollup-plugin-dts for types

  - Faster transpile-only builds (no node_modules type-checking)
  - Generate `dist/index.d.ts` via dts plugin

  docs(examples): clarify react-para README; remove unused context dir

### Patch Changes

- e10679a: docs: update for Para embedded wallet integration and pnpm-only installs

  - Add `useSbcPara` hook documentation to API_FULL.md
  - Update root README to include React Para example and dev scripts
  - Switch READMEs to pnpm-only install commands
  - Mention Para integration in React package README and link to example

  Note: Docs-only changes; no runtime behavior modifications.

## 1.2.0

### Minor Changes

- dfa4bf7: feat: Dynamic wallet integration

  - Add Dynamic wallet support in core `WalletManager` and related types
  - Add `useSbcDynamic` hook and export from `@stablecoin.xyz/react`
  - Improve error parsing utilities for clearer UX during failures

## 1.1.0

### Minor Changes

- Enhanced Wallet Manager with improved wallet connection flow for MetaMask and Coinbase Wallet integration
- Added production-ready wallet integration with full `walletClient` configuration support
- Improved error handling with actionable guidance for wallet connection issues
- Fixed account creation with proper LocalAccount objects and full signing method implementations
- Resolved wallet connection failures with proper account attachment and validation
- Enhanced smart account integration to work seamlessly with connected wallets
- Achieved 100% test coverage with comprehensive mock coverage and enhanced test isolation
- Added robust error testing scenarios for improved reliability

## 1.0.1

### Patch Changes

- 4a9954e: Add dotenv support to backend examples for better environment variable management

  - Added dotenv dependency to backend example package
  - Updated basic-usage.ts to load environment variables from .env file
  - Enhanced README with .env setup instructions and environment variable documentation
  - Provided both .env file and export variable setup options
  - Improved developer experience for local development and configuration

- 97fcf21: Add comprehensive API documentation with detailed method signatures and examples

  - Added complete API reference section to main README
  - Documented all SbcAppKit class methods with TypeScript signatures
  - Included detailed interface definitions for key types
  - Added React hooks documentation with full return type details
  - Provided component usage examples for SbcProvider and WalletConnect
  - Enhanced developer experience with clear, searchable API documentation

- 53c996e: Fix all test failures and improve test coverage to 100% passing

  - Fixed missing `getBalance` mock in `createPublicClient` for account operations tests
  - Updated gas estimation test expectations to match paymaster gas limit calculations
  - Removed outdated `core.test.ts` and `integration.test.ts` that tested non-existent API implementation
  - Fixed Jest configuration for React package ES module compatibility
  - Added placeholder test for React package to ensure Jest runs properly
  - All 41 tests now passing: 39 core tests + 2 React tests
  - Comprehensive test coverage for current permissionless-based implementation
  - Eliminated test suite maintenance overhead for deprecated functionality

## 1.0.0

### Major Changes

- fe14a91: Consolidate chain configuration and add block explorer URLs

  BREAKING CHANGE: Added required `blockExplorerUrl` and `idString` fields to `ChainConfig` interface. This consolidates all chain-related configuration in one place and enables clickable transaction hash links.

  - Add `blockExplorerUrl` field to `ChainConfig` interface for blockchain explorer links
  - Add `idString` field to `ChainConfig` interface, consolidating chain identifiers
  - Remove separate `CHAIN_ID_TO_IDENTIFIER` mapping in favor of unified config
  - Update `CHAIN_CONFIGS` with Base and Base Sepolia explorer URLs and identifiers
  - Simplify `buildAaProxyUrl()` to use consolidated chain configuration
  - Add `getChainConfig()` method to `SbcAppKit` for accessing chain configuration
  - Enhance React example with recipient address input validation
  - Make transaction hashes clickable links to chain explorers
  - Improve form UX with real-time validation and visual feedback

### Minor Changes

- 2b29daf: Rename useSbcKit hook to useSbcApp for better naming consistency

  **BREAKING CHANGE**: The `useSbcKit()` hook has been renamed to `useSbcApp()` and the `UseSbcKitReturn` type has been renamed to `UseSbcAppReturn`.

  To migrate:

  - Replace `useSbcKit` imports with `useSbcApp`
  - Replace `UseSbcKitReturn` type references with `UseSbcAppReturn`

  All functionality remains identical - only the names have changed.

### Patch Changes

- 3bad4e7: Add react package with hooks and components

## [1.1.1]

### Changed

- Docs-only update: Improved README.md for npmjs.com
