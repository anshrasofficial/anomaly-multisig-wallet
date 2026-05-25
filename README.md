# Multi-Sig Wallet With Anomaly Detection

This project implements a Solidity smart wallet that works like a normal multi-signature wallet until a transfer looks unusual. When a risk threshold is triggered, the wallet automatically requires an elevated number of owner confirmations before execution.

## What It Does

- Supports multiple wallet owners.
- Uses a normal confirmation threshold for low-risk transactions.
- Raises the requirement to an elevated threshold when anomaly checks are triggered.
- Flags high-value transfers.
- Flags transfers that exceed the configured daily outflow limit.
- Flags transfers to untrusted recipients.
- Flags transfers submitted too soon after the previous execution.
- Requires wallet-governed transactions to update trusted recipients or risk settings.
- Treats the wallet's own address as trusted so governance maintenance can use the normal threshold.

## Project Structure

- `contracts/AnomalyMultiSigWallet.sol` - core Solidity smart wallet.
- `test/AnomalyMultiSigWallet.test.js` - Hardhat tests for normal and risky flows.
- `scripts/deploy.js` - deploys the wallet to a local Hardhat node.
- `scripts/demo.js` - demonstrates normal versus elevated signer requirements.
- `hardhat.config.js` - Hardhat configuration.

## Prerequisites

Install Node.js 20+ and npm.

## Setup

```bash
npm.cmd install
```

## Compile

```bash
npm.cmd run compile
```

## Run Tests

```bash
npm.cmd test
```

The tests verify:

- A trusted, low-value transfer executes with the normal 2-of-3 threshold.
- A high-value transfer to an untrusted recipient requires the elevated 3-of-3 threshold.
- Daily outflow and rapid-transfer anomalies also trigger the elevated threshold.

## Run A Local Demo

Open terminal 1:

```bash
npm.cmd run node
```

Open terminal 2:

```bash
npm.cmd run demo
```

The demo deploys a 3-owner wallet, funds it, marks one recipient as trusted through wallet governance, executes a normal transfer with 2 signers, then shows a risky transfer being blocked until the third signer confirms.

## Deploy Locally

Start the local chain:

```bash
npm.cmd run node
```

Deploy:

```bash
npm.cmd run deploy
```

## Deploy To A Testnet

Copy `.env.example` to `.env`, then fill in your deployer wallet private key, two additional owner wallet addresses, and RPC URL.

```powershell
Copy-Item .env.example .env
```

For Ethereum Sepolia:

```powershell
npm.cmd install
npm.cmd run balance:sepolia
npx.cmd hardhat run scripts/deploy.js --network sepolia
```

Your `.env` must include:

```env
PRIVATE_KEY=your_deployer_private_key
OWNER_2_ADDRESS=0xSecondOwnerWallet
OWNER_3_ADDRESS=0xThirdOwnerWallet
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/your_key
```

For Polygon Amoy:

```powershell
npm.cmd install
npx.cmd hardhat run scripts/deploy.js --network polygonAmoy
```

Never use a wallet that holds real funds for testing. Use a fresh test wallet and fund it with testnet tokens from a faucet.

If deployment says `insufficient funds`, run `npm.cmd run balance:sepolia`. Fund the exact `Deployer address` printed by that command.

If Hardhat reports an `EEXIST` error under `AppData`, run commands with local Hardhat state folders:

```powershell
$env:APPDATA = (Join-Path (Get-Location) ".hardhat-appdata")
$env:LOCALAPPDATA = (Join-Path (Get-Location) ".hardhat-localappdata")
npm.cmd test
```

## Risk Model

Each proposed transaction stores a risk snapshot:

| Signal | Risk points |
| --- | ---: |
| Value is above `highValueLimit` | 40 |
| Value would exceed `dailyOutflowLimit` | 30 |
| Recipient is not trusted | 20 |
| Submitted within `rapidTxWindow` of the last executed transaction | 10 |

If the risk score is `0`, the transaction uses `normalThreshold`. If the risk score is greater than `0`, the transaction uses `elevatedThreshold`.

Default local deployment:

- Owners: first 3 Hardhat accounts.
- Normal threshold: 2 confirmations.
- Elevated threshold: 3 confirmations.
- High-value limit: 5 ETH.
- Daily outflow limit: 10 ETH.
- Rapid transaction window: 15 minutes.

## Governance

The following functions can only be called by the wallet itself, which means owners must submit, confirm, and execute them like any other multi-sig transaction:

- `setTrustedRecipient(address recipient, bool trusted)`
- `updateRiskConfig(RiskConfig newConfig)`

This prevents a single owner from weakening anomaly detection settings.
