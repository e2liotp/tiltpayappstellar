# Tilt Pay — Technical Architecture on Stellar

## 1. Design Principles

- **Non-custodial by default**: users control their own Stellar private keys at all times via Privy's secure enclave model
- **Zero blockchain UX**: all on-chain operations are invisible to end users
- **Mobile-first**: optimized for React Native (iOS + Android) with offline-capable BLE payment initiation
- **Composable**: each integration (Privy, Bridge, DeFindex, Stellar Broker) is independently replaceable

---

## 2. Wallet Architecture (Privy + Stellar SDK)

### 2.1 Key Management Model

```
USER DEVICE (Secure Enclave)
┌────────────────────────────────────────────────┐
│                                                │
│   Privy Embedded Wallet                        │
│   ┌─────────────────────────────────────┐      │
│   │  Stellar Keypair                    │      │
│   │  ├── Public Key (shared)            │      │
│   │  └── Private Key (never leaves      │      │
│   │       device — Privy secure enclave)│      │
│   └─────────────────────────────────────┘      │
│                                                │
│   Auth Methods:                                │
│   ├── Phone number (SMS OTP via Twilio)        │
│   ├── Email (magic link)                       │
│   └── Social (Google, Apple)                   │
│                                                │
└────────────────────────────────────────────────┘
            │
            │ Signs transactions locally
            ▼
    [Stellar Horizon API]
    Transaction broadcast
```

### 2.2 Wallet Creation Flow

```
1. User opens Tilt Pay app
2. Enters phone number
3. Receives OTP via SMS (Twilio)
4. OTP verified → Privy creates Stellar keypair in device secure enclave
5. Public key registered on Tilt Pay backend
6. Stellar account funded with minimum XLM via Tilt Pay sponsorship
7. User sees wallet ready — no seed phrase, no backup required
```

### 2.3 Transaction Signing

```typescript
// Tilt Pay builds transaction, Privy signs it
const transaction = new StellarSdk.TransactionBuilder(sourceAccount, {
  fee: StellarSdk.BASE_FEE,
  networkPassphrase: StellarSdk.Networks.PUBLIC,
})
.addOperation(StellarSdk.Operation.payment({
  destination: recipientPublicKey,
  asset: USDC_ASSET,
  amount: '25.00',
}))
.setTimeout(30)
.build();

// Privy signs without exposing private key
const signedTx = await privy.signTransaction(transaction.toXDR());
const result = await server.submitTransaction(signedTx);
```

---

## 3. Tap-to-Pay Architecture (Soroban + BLE/NFC)

### 3.1 Payment Flow

```
PHASE 1: DISCOVERY (BLE — off-chain)
─────────────────────────────────────
Payer phone broadcasts BLE advertisement
Recipient phone scans → discovers payer
Secure key exchange via BLE (ECDH)

PHASE 2: PAYMENT INITIATION (App — off-chain)
─────────────────────────────────────────────
Recipient presents payment request (amount, Stellar public key)
Payer confirms amount in Tilt Pay UI
Payer app builds Soroban transaction

PHASE 3: SETTLEMENT (Stellar — on-chain)
─────────────────────────────────────────
Soroban contract invoked:
  ├── Validates payer balance ≥ amount + fee
  ├── Transfers USDC: Payer → Recipient (amount - fee)
  ├── Transfers fee: Payer → Tilt Pay fee collector (75-100 bps)
  └── Emits PaymentCompleted event

PHASE 4: CONFIRMATION (BLE — off-chain)
────────────────────────────────────────
Transaction hash confirmed on Stellar (~3-5s)
BLE notification sent to both devices
Both apps update balances
```

### 3.2 Soroban Contract Interface

```rust
// contracts/src/tap_to_pay.rs

#[contract]
pub struct TapToPayContract;

#[contractimpl]
impl TapToPayContract {
    
    /// Execute a Tap-to-Pay payment
    /// fee_bps: fee in basis points (75-100)
    pub fn pay(
        env: Env,
        payer: Address,
        recipient: Address,
        amount: i128,
        fee_bps: u32,
        nonce: u64,           // prevents replay attacks
    ) -> Result<(), ContractError> {
        
        // 1. Require payer authorization
        payer.require_auth();
        
        // 2. Check nonce (prevent double-spend)
        Self::check_nonce(&env, &payer, nonce)?;
        
        // 3. Calculate fee
        let fee_amount = (amount * fee_bps as i128) / 10_000;
        let recipient_amount = amount - fee_amount;
        
        // 4. Transfer to recipient
        let usdc_client = token::Client::new(&env, &Self::usdc_address(&env));
        usdc_client.transfer(&payer, &recipient, &recipient_amount);
        
        // 5. Transfer fee to collector
        let fee_collector = Self::fee_collector(&env);
        usdc_client.transfer(&payer, &fee_collector, &fee_amount);
        
        // 6. Emit event
        env.events().publish(
            (symbol_short!("payment"),),
            PaymentEvent { payer, recipient, amount, fee_amount, nonce }
        );
        
        Ok(())
    }
    
    /// Initialize contract
    pub fn initialize(
        env: Env,
        admin: Address,
        usdc_address: Address,
        fee_collector: Address,
        fee_bps: u32,
    ) {
        admin.require_auth();
        env.storage().instance().set(&DataKey::Admin, &admin);
        env.storage().instance().set(&DataKey::UsdcAddress, &usdc_address);
        env.storage().instance().set(&DataKey::FeeCollector, &fee_collector);
        env.storage().instance().set(&DataKey::FeeBps, &fee_bps);
    }
}
```

---

## 4. Fiat On/Off-Ramp Architecture (Bridge by Stripe)

### 4.1 Deposit Flow (Fiat → USDC on Stellar)

```
USER                    TILT PAY BACKEND              BRIDGE API           STELLAR
 │                             │                          │                   │
 │  Request deposit            │                          │                   │
 │ ─────────────────────────► │                          │                   │
 │                             │  POST /virtual-accounts  │                   │
 │                             │ ────────────────────────►│                   │
 │                             │                          │                   │
 │                             │  Returns vIBAN (EUR)     │                   │
 │                             │  or ACH details (USD)    │                   │
 │                             │ ◄────────────────────────│                   │
 │                             │                          │                   │
 │  Display vIBAN/ACH info     │                          │                   │
 │ ◄─────────────────────────  │                          │                   │
 │                             │                          │                   │
 │  Sends EUR via SEPA         │                          │                   │
 │ ──────────────────────────────────────────────────────►│                   │
 │                             │                          │                   │
 │                             │  Webhook: deposit received                   │
 │                             │ ◄────────────────────────│                   │
 │                             │                          │                   │
 │                             │  Mint USDC on Stellar    │                   │
 │                             │ ────────────────────────────────────────────►│
 │                             │                          │                   │
 │  Balance updated in app     │                          │                   │
 │ ◄─────────────────────────  │                          │                   │
```

### 4.2 Withdrawal Flow (USDC → Fiat)

```
USER                    TILT PAY BACKEND              BRIDGE API           STELLAR
 │                             │                          │                   │
 │  Request withdrawal (€100)  │                          │                   │
 │ ─────────────────────────► │                          │                   │
 │                             │  Burn USDC on Stellar    │                   │
 │                             │ ────────────────────────────────────────────►│
 │                             │                          │                   │
 │                             │  POST /withdrawals        │                   │
 │                             │  amount: 100 EUR          │                   │
 │                             │  iban: user_iban          │                   │
 │                             │ ────────────────────────►│                   │
 │                             │                          │                   │
 │                             │  SEPA transfer initiated │                   │
 │                             │ ◄────────────────────────│                   │
 │                             │                          │                   │
 │  Withdrawal confirmed       │                          │                   │
 │ ◄─────────────────────────  │                          │                   │
```

### 4.3 Bridge API Integration

```typescript
// sdk/src/onramp.ts

export class BridgeOnRamp {
  
  async createVirtualAccount(userId: string, currency: 'USD' | 'EUR') {
    const response = await bridge.virtualAccounts.create({
      customer_id: userId,
      currency,
      source_deposit_instructions: {
        currency,
        bank_name: currency === 'EUR' ? 'SEPA' : 'ACH',
      },
      destination: {
        payment_rail: 'stellar',
        currency: 'usdc',
        to_address: await this.getUserStellarAddress(userId),
      },
    });
    return response.virtual_account;
  }
  
  async processWithdrawal(userId: string, amountUSDC: string, iban: string) {
    // 1. Burn USDC on Stellar
    await this.burnUSDC(userId, amountUSDC);
    
    // 2. Initiate fiat transfer via Bridge
    return await bridge.transfers.create({
      amount: amountUSDC,
      source: { currency: 'usdc', payment_rail: 'stellar' },
      destination: {
        currency: 'eur',
        payment_rail: 'sepa',
        iban,
      },
    });
  }
}
```

---

## 5. USDC Yield Architecture (DeFindex)

### 5.1 Yield Flow

```
USER APP                   TILT PAY BACKEND              DEFINDEX VAULT
    │                             │                             │
    │  Activate yield (one-time   │                             │
    │  on-chain authorization)    │                             │
    │ ─────────────────────────► │                             │
    │                             │                             │
    │                             │  User signs vault allowance │
    │                             │ ────────────────────────────►
    │                             │                             │
    │  [BACKGROUND — USER SEES NOTHING]                        │
    │                             │  Deposit USDC to vault      │
    │                             │ ────────────────────────────►
    │                             │                             │
    │                             │  Yield accrues continuously │
    │                             │ ◄────────────────────────── │
    │                             │                             │
    │  App shows: $1,004.11       │                             │
    │  (up from $1,000 after 30d) │                             │
    │ ◄─────────────────────────  │                             │
    │                             │                             │
    │  Request withdrawal         │                             │
    │ ─────────────────────────► │                             │
    │                             │  Redeem from vault          │
    │                             │ ────────────────────────────►
    │                             │                             │
    │                             │  USDC + yield returned      │
    │                             │ ◄────────────────────────── │
    │                             │                             │
    │  Balance updated instantly  │                             │
    │ ◄─────────────────────────  │                             │
```

### 5.2 DeFindex Integration Code

```typescript
// sdk/src/yield.ts

export class DeFindexYield {
  
  async activateYield(userWallet: TiltPayWallet, amount: string) {
    // 1. Build vault deposit transaction
    const depositTx = await defindex.vault.buildDepositTx({
      user: userWallet.publicKey,
      amount: parseFloat(amount),
      asset: USDC_STELLAR_ASSET,
    });
    
    // 2. User signs once — this is the only required action
    const signed = await userWallet.sign(depositTx);
    
    // 3. Submit to Stellar
    return await server.submitTransaction(signed);
  }
  
  async getCurrentAPY(): Promise<number> {
    const vaultInfo = await defindex.vault.getInfo();
    return vaultInfo.current_apy; // e.g., 4.8
  }
  
  async getAccruedYield(userPublicKey: string): Promise<string> {
    const position = await defindex.vault.getUserPosition(userPublicKey);
    const currentValue = position.shares * await defindex.vault.getSharePrice();
    const deposited = position.deposited_amount;
    return (currentValue - deposited).toFixed(2);
  }
}
```

---

## 6. In-App Swap Architecture (Stellar Broker)

### 6.1 Swap Flow

```
USER                    STELLAR BROKER              STELLAR DEX
 │                            │                          │
 │  Select: USDC → XLM        │                          │
 │  Amount: 100 USDC          │                          │
 │ ─────────────────────────► │                          │
 │                             │  Find best path          │
 │                             │ ────────────────────────►│
 │                             │                          │
 │                             │  Quote: 100 USDC = 47.3 XLM
 │                             │ ◄────────────────────────│
 │                             │                          │
 │  Show quote to user         │                          │
 │ ◄─────────────────────────  │                          │
 │                             │                          │
 │  Confirm swap               │                          │
 │ ─────────────────────────► │                          │
 │                             │  Execute path payment    │
 │                             │ ────────────────────────►│
 │                             │                          │
 │                             │  Settlement confirmed    │
 │                             │ ◄────────────────────────│
 │                             │                          │
 │  Swap complete              │                          │
 │ ◄─────────────────────────  │                          │
```

### 6.2 Stellar Broker Integration

```typescript
// sdk/src/swap.ts

export class StellarSwap {
  
  async getQuote(
    fromAsset: string,
    toAsset: string,
    amount: string
  ): Promise<SwapQuote> {
    const paths = await server.strictSendPaths(
      fromAsset,
      amount,
      [toAsset]
    ).call();
    
    const bestPath = paths.records[0];
    return {
      fromAmount: amount,
      toAmount: bestPath.destination_amount,
      path: bestPath.path,
      priceImpact: this.calculatePriceImpact(bestPath),
      expiresAt: Date.now() + 30_000, // 30 second quote validity
    };
  }
  
  async executeSwap(
    wallet: TiltPayWallet,
    quote: SwapQuote,
    slippageTolerance: number = 0.005 // 0.5%
  ) {
    const minDestination = (
      parseFloat(quote.toAmount) * (1 - slippageTolerance)
    ).toFixed(7);
    
    const tx = new StellarSdk.TransactionBuilder(
      await server.loadAccount(wallet.publicKey), {
        fee: StellarSdk.BASE_FEE,
        networkPassphrase: StellarSdk.Networks.PUBLIC,
      }
    )
    .addOperation(StellarSdk.Operation.pathPaymentStrictSend({
      sendAsset: quote.fromAsset,
      sendAmount: quote.fromAmount,
      destination: wallet.publicKey,
      destAsset: quote.toAsset,
      destMin: minDestination,
      path: quote.path,
    }))
    .setTimeout(30)
    .build();
    
    const signed = await wallet.sign(tx);
    return await server.submitTransaction(signed);
  }
}
```

---

## 7. Full System Architecture

```
                              INTERNET
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
      ┌───────────────┐  ┌──────────────┐  ┌──────────────┐
      │  iOS App      │  │  Android App │  │  REST API    │
      │  React Native │  │  React Native│  │  (Node.js)   │
      └───────┬───────┘  └──────┬───────┘  └──────┬───────┘
              │                 │                  │
              └────────┬────────┘                  │
                       │                           │
              ┌────────▼────────┐         ┌────────▼────────┐
              │  BLE/NFC Layer  │         │  Tilt Pay Backend│
              │  Discovery      │         │  (Hetzner, DE)  │
              │  Key Exchange   │         │  PostgreSQL      │
              └────────┬────────┘         └────────┬────────┘
                       │                           │
                       └──────────┬────────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │      STELLAR NETWORK       │
                    │   ┌─────────────────────┐  │
                    │   │   Horizon API        │  │
                    │   ├─────────────────────┤  │
                    │   │   Soroban Contracts  │  │
                    │   │   - TapToPay         │  │
                    │   │   - FeeManager       │  │
                    │   ├─────────────────────┤  │
                    │   │   Stellar DEX        │  │
                    │   │   (via Stellar Broker)│  │
                    │   └─────────────────────┘  │
                    └──────────┬────────────────-─┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
      ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
      │    PRIVY     │ │    BRIDGE    │ │   DEFINDEX   │
      │  Key Mgmt   │ │  Fiat Rails  │ │  USDC Yield  │
      │  Signing    │ │  ACH / SEPA  │ │  Stellar     │
      └──────────────┘ └──────────────┘ └──────────────┘
```

---

## 8. Security Considerations

### 8.1 Private Key Security
- All private keys are stored in device secure enclave (iOS Keychain / Android Keystore) via Privy
- Tilt Pay backend never has access to user private keys
- Transaction signing happens entirely on-device

### 8.2 Tap-to-Pay Security
- **Nonce-based replay prevention**: each transaction includes a unique nonce stored in Soroban contract state
- **BLE range limitation**: BLE range is ~10 meters, limiting physical attack surface
- **User confirmation**: every payment requires explicit user approval before signing
- **Amount verification**: recipient amount is displayed and confirmed before signing

### 8.3 Smart Contract Security
- Internal security review checklist completed before mainnet (Tranche 2)
- External security audit credits provided by SCF (Tranche 3)
- Contracts follow Soroban security best practices (authorization patterns, storage limits)

---

## 9. Network & Infrastructure

| Component | Technology | Location |
|-----------|-----------|----------|
| Backend API | Node.js + PostgreSQL | Hetzner, Germany (EU) |
| Mobile App | React Native | iOS App Store + Google Play Store |
| Smart Contracts | Soroban (Rust) | Stellar Mainnet |
| Wallet Infrastructure | Privy | Privy Cloud |
| On/Off-Ramp | Bridge by Stripe | Bridge Cloud |
| Yield | DeFindex | Stellar Mainnet |
| DEX Swaps | Stellar Broker | Stellar DEX |

---

## 10. Stellar Testnet Addresses

| Component | Testnet Address |
|-----------|----------------|
| Tap-to-Pay Contract | `TBD — deployed in Tranche 1` |
| Fee Collector | `TBD — deployed in Tranche 1` |
| USDC (testnet) | `GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5` |

---

## 11. On-Chain Proof (Current Solana Activity)

Prior to Stellar migration, Tilt Pay processed transactions on Solana. On-chain proof:

- **Program Address:** `7M2eKzLA5Ub3LtoW8vRHFJoCFcYc4KjN3NZKV7CzCdJS`
- **Explorer:** [Solscan](https://solscan.io/account/7M2eKzLA5Ub3LtoW8vRHFJoCFcYc4KjN3NZKV7CzCdJS)
- **Metrics Dashboard:** [Google Drive](https://drive.google.com/file/d/10hyJp9az3a5dCIql-RRwUu8aO0KA8xDD/view)
Monitoring & Observability

Observability is built before mainnet exposure, not after. The full stack is deployed and verified on Stellar testnet during Tranche 2 (Deliverable 3), then activated for production traffic in Tranche 3 (Deliverable 2).

Monitored components
Component	What is monitored
Soroban contracts	Contract invocation success/failure, nonce validation, TTL and storage expiry
Privy wallet creation	Wallet generation success rate, key provisioning failures, onboarding drop-off
Bridge webhooks	Webhook delivery, retry attempts, vIBAN deposit and withdrawal state changes
DeFindex vault interactions	Deposit and withdrawal confirmations, share accounting, redemption latency
Stellar Broker swaps	Quote retrieval, path payment execution, slippage breaches
Configured alerts
Alert	Trigger
Transaction failure rate	Failure rate above 1% over a rolling window
Settlement latency	Settlement exceeding 5 seconds
Yield discrepancy	Accrued yield diverging from the vault's published APY
Wallet creation failure	Any failed Privy wallet provisioning
Log storage

Soroban contract events are emitted on-chain and indexed by our backend, which persists a structured event log for every contract invocation. Application and integration logs (Privy, Bridge, DeFindex, Stellar Broker) are collected alongside them so a single transaction can be traced end to end across the on-chain and off-chain legs.

Security
Process
threat model  →  internal review  →  formal audit  →  remediation  →  mainnet
   Tranche 2       Tranche 2      Stellar Audit Bank    Tranche 3     Tranche 3
                                      Tranche 3

No contract reaches Stellar mainnet before the audit is complete and every critical and high-severity finding is remediated.

Threat model

The formal threat model will be published at /security/threat-model.md — To be published during Tranche 2.

Threat categories covered:

Replay attacks — nonce validation on Soroban contract invocations
Smart contract vulnerabilities — reentrancy, integer overflow, unchecked authorization paths
Key compromise — Privy embedded wallet key provisioning and recovery failure scenarios
API failure modes — Bridge and DeFindex outages, partial responses, webhook replay
DEX front-running — transaction ordering exposure on Stellar Broker path payments

Each category is documented with its mitigation and validated against an internal security checklist signed off before Tranche 3 begins.

On-Chain Footprint

To be populated at mainnet deployment (Tranche 3).

This section will carry the verifiable on-chain record of the grant deliverables. Every entry below is independently checkable on Stellar Explorer.

Soroban contract addresses

Deployed contract addresses will be published here after mainnet deployment.

Contract	Address	Explorer
Tap-to-Pay settlement	pending mainnet deployment	—
Payment orchestration	pending mainnet deployment	—
Stellar wallet addresses (Privy)

A sample of Stellar wallet addresses generated through Privy will be published here as on-chain proof of wallet generation, against the Tranche 3 commitment of a minimum of 50 wallets created.

#	Wallet address	Created
—	pending mainnet deployment	—
Tap-to-Pay transaction IDs

Transaction IDs for the first real Tap-to-Pay payments processed on Stellar mainnet will be referenced here, against the Tranche 3 commitment of a minimum of 25 real transactions.

#	Transaction ID	Amount	Date
—	pending mainnet deployment	—	—
Measurement window

All Tranche 3 on-chain metrics are measured over a 30-day window following mainnet deployment, and published here for panel ratification.
