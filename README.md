# Tilt Pay — Stellar Integration

<div align="center">
  <img src="https://tilt-pay.com/logo.png" alt="Tilt Pay" width="120"/>
  
  **Universal contactless payment infrastructure built on Stellar**
  
  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
  [![Stellar](https://img.shields.io/badge/Built%20on-Stellar-black?logo=stellar)](https://stellar.org)
  [![Soroban](https://img.shields.io/badge/Smart%20Contracts-Soroban-orange)](https://soroban.stellar.org)
  [![Live](https://img.shields.io/badge/Status-Live%20%7C%201%2C045%20users-green)](https://tilt-pay.com)
</div>

---

## Overview

Tilt Pay is a live mobile payment application enabling **contactless Tap-to-Pay** between smartphones via BLE/NFC, instant global transfers via payment tags, and built-in USD/EUR virtual bank accounts.

This repository documents and implements Tilt Pay's full migration of its settlement and wallet infrastructure to the **Stellar network**, replacing the original Solana-based architecture.

### Current Traction (as of August 2026)
- **1,045** registered users
- **$30,000** total payment volume processed
- **194** completed contactless Tap-to-Pay transactions
- **20+** new organic users per day
- Live on iOS (June 2026) and Android (April 2026)

---

## Architecture Overview

Tilt Pay on Stellar is composed of **four integrated layers**:

```
┌─────────────────────────────────────────────────────────────────────┐
│                         TILT PAY APP                                │
│                    (React Native — iOS & Android)                    │
└───────────┬─────────────────────┬───────────────────────────────────┘
            │                     │
            ▼                     ▼
┌───────────────────┐   ┌─────────────────────┐
│   PRIVY WALLET    │   │   SOROBAN CONTRACTS  │
│  Non-custodial    │   │   Tap-to-Pay NFC/BLE │
│  Stellar wallets  │   │   USDC settlement    │
│  via phone/email  │   │   Fee logic          │
└───────────┬───────┘   └──────────┬───────────┘
            │                      │
            └──────────┬───────────┘
                       │
                       ▼
         ┌─────────────────────────┐
         │     STELLAR NETWORK     │
         │    Horizon API          │
         │    Stellar DEX          │
         └──────┬──────────┬───────┘
                │          │
     ┌──────────▼──┐   ┌───▼──────────────┐
     │   BRIDGE    │   │    DEFINDEX       │
     │ (by Stripe) │   │  USDC Yield Vaults│
     │ USD/EUR ↔   │   │  Automated APY    │
     │ USDC on/off │   │  ~5% for users    │
     │ ramp        │   └───────────────────┘
     └──────┬──────┘
            │          ┌───────────────────┐
            │          │  STELLAR BROKER   │
            │          │  In-app DEX swaps │
            │          │  USDC/XLM/EURC    │
            │          └───────────────────┘
```

---

## Integrations

| Integration | Purpose | Status |
|-------------|----------|--------|
| [Privy](docs/privy-integration.md) | Non-custodial embedded wallets | 🟡 In progress |
| [Bridge by Stripe](docs/bridge-integration.md) | USD/EUR virtual accounts + on/off-ramp | 🟡 In progress |
| [DeFindex](docs/defindex-integration.md) | Automated USDC yield strategies | 🟡 In progress |
| [Stellar Broker](docs/stellar-broker-integration.md) | In-app asset swaps on Stellar DEX | 🟡 In progress |
| [Soroban Tap-to-Pay](docs/tap-to-pay.md) | NFC/BLE contactless payment contracts | 🟡 In progress |

---

## Repository Structure

```
tiltpay-stellar/
├── README.md                          # This file
├── ARCHITECTURE.md                    # Deep technical architecture
├── contracts/                         # Soroban smart contracts (Rust)
│   ├── src/
│   │   ├── tap_to_pay.rs              # Core Tap-to-Pay contract
│   │   ├── fee_manager.rs             # Fee deduction logic (75-100 bps)
│   │   └── lib.rs
│   └── Cargo.toml
├── sdk/                               # Tilt Pay TypeScript SDK
│   ├── src/
│   │   ├── wallet.ts                  # Privy wallet integration
│   │   ├── payment.ts                 # Tap-to-Pay transaction builder
│   │   ├── onramp.ts                  # Bridge on/off-ramp
│   │   ├── yield.ts                   # DeFindex yield management
│   │   └── swap.ts                    # Stellar Broker swaps
│   └── package.json
├── docs/
│   ├── privy-integration.md
│   ├── bridge-integration.md
│   ├── defindex-integration.md
│   ├── stellar-broker-integration.md
│   ├── tap-to-pay.md
│   └── data-flow.md                   # Full transaction data flows
└── .github/
    └── workflows/
        └── test.yml
```

---

## Quick Start

### Prerequisites
- Node.js v18+
- Rust + Soroban CLI
- Stellar testnet account

### Install SDK
```bash
npm install @tiltpay/stellar-sdk
```

### Create a wallet
```typescript
import { TiltPayWallet } from '@tiltpay/stellar-sdk';

const wallet = await TiltPayWallet.create({
  method: 'phone',        // 'phone' | 'email' | 'social'
  identifier: '+33612345678',
});

// Returns a funded Stellar testnet wallet — no seed phrase exposed
console.log(wallet.publicKey); // GXXXXX...
```

### Send a Tap-to-Pay payment
```typescript
import { TapToPay } from '@tiltpay/stellar-sdk';

const payment = await TapToPay.send({
  from: wallet,
  to: recipientPublicKey,   // Discovered via BLE
  amount: '25.00',
  asset: 'USDC',
});

console.log(payment.hash);  // Stellar transaction hash
```

---

## How Tap-to-Pay Works

```
[PAYER PHONE]                    [RECIPIENT PHONE]
      │                                 │
      │  1. BLE Discovery               │
      │ ──────────────────────────────► │
      │                                 │
      │  2. Exchange Stellar public keys│
      │ ◄──────────────────────────────►│
      │                                 │
      │  3. Payer builds Soroban TX     │
      │     (USDC transfer + fee)       │
      │                                 │
      │  4. Payer signs with Privy key  │
      │                                 │
      │  5. Broadcast to Stellar        │
      │ ─────────────────────────────► [STELLAR NETWORK]
      │                                 │
      │  6. Confirmation (~3-5 seconds) │
      │ ◄─────────────────────────────  │
      │                                 │
      │  7. BLE confirmation to both    │
      │ ──────────────────────────────► │
```

---

## SCF Grant Application

This repository supports Tilt Pay's submission to the **Stellar Community Fund (SCF)** Integration Track.

**Grant requested:** $115,000  
**4 tranches:** Architecture ($11.5K) → MVP ($51.75K) → Testnet ($34.5K) → Mainnet ($17.25K)

For full details see [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Contact

- **Website:** [tilt-pay.com](https://tilt-pay.com)
- **Business:** business@tilt-pay.com
- **Twitter/X:** [@tiltpayapp](https://twitter.com/tiltpayapp)
- **Tilt Pay, Inc.** — Delaware, USA | Paris, France
