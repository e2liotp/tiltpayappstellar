# Tilt Pay — Complete Data Flows

## 1. User Onboarding

```
User          Tilt Pay App     Tilt Pay Backend    Privy        Stellar
  │                │                  │               │             │
  │  Enter phone   │                  │               │             │
  │──────────────►│                  │               │             │
  │                │  Send OTP        │               │             │
  │                │─────────────────►│               │             │
  │                │                  │  Send SMS OTP │             │
  │                │                  │──────────────►│             │
  │                │                  │               │  (Twilio)   │
  │  Enter OTP     │                  │               │             │
  │──────────────►│                  │               │             │
  │                │  Verify OTP      │               │             │
  │                │─────────────────►│               │             │
  │                │                  │  Create wallet│             │
  │                │                  │──────────────►│             │
  │                │                  │               │  Generate   │
  │                │                  │               │  Stellar    │
  │                │                  │               │  keypair    │
  │                │                  │  Return pubkey│             │
  │                │                  │◄──────────────│             │
  │                │                  │  Fund account │             │
  │                │                  │───────────────────────────►│
  │                │  Wallet ready    │               │             │
  │                │◄─────────────────│               │             │
  │  App ready     │                  │               │             │
  │◄──────────────│                  │               │             │
```

## 2. Tap-to-Pay Transaction

```
Payer App       BLE          Recipient App   Stellar    Tilt Pay Backend
    │             │                │             │              │
    │  Broadcast  │                │             │              │
    │────────────►│                │             │              │
    │             │  Scan          │             │              │
    │             │◄───────────────│             │              │
    │             │  Discover      │             │              │
    │◄────────────│────────────────►             │              │
    │             │                │             │              │
    │  ECDH key exchange (BLE)     │             │              │
    │◄───────────────────────────►│             │              │
    │             │                │             │              │
    │  Receive payment request     │             │              │
    │             │  (amount+pubkey│             │              │
    │◄───────────────────────────►│             │              │
    │             │                │             │              │
    │  User confirms amount        │             │              │
    │  Build Soroban TX            │             │              │
    │  Sign with Privy             │             │              │
    │  Submit to Stellar           │             │              │
    │────────────────────────────────────────────►             │
    │             │                │             │              │
    │             │                │  Confirmed  │              │
    │◄────────────────────────────────────────────             │
    │             │                │             │              │
    │  BLE confirmation to both    │             │              │
    │────────────►│────────────────►             │              │
    │             │                │             │              │
    │  Update balance              │             │              │
    │  in app                      │             │              │
```

## 3. USDC Yield Cycle

```
Daily cycle (automated, invisible to user):

Tilt Pay Backend          DeFindex Vault          Stellar
        │                       │                     │
        │  Check user balances  │                     │
        │───────────────────────────────────────────►│
        │                       │                     │
        │  For each balance > $10:                    │
        │  Deposit to vault     │                     │
        │──────────────────────►│                     │
        │                       │                     │
        │  Yield accrues        │                     │
        │  (continuously)       │                     │
        │◄──────────────────────│                     │
        │                       │                     │

User requests withdrawal:
User App     Tilt Pay Backend     DeFindex Vault     Stellar
   │                │                   │               │
   │  Withdraw $100 │                   │               │
   │───────────────►│                   │               │
   │                │  Redeem shares    │               │
   │                │──────────────────►│               │
   │                │                   │  USDC+yield   │
   │                │                   │  returned     │
   │                │◄──────────────────│               │
   │  Balance shown │                   │               │
   │◄───────────────│                   │               │
```

## 4. Fiat On-Ramp (EUR → USDC)

```
User     Tilt Pay App    Bridge API    User Bank    Stellar
  │            │              │             │           │
  │  Request   │              │             │           │
  │  deposit   │              │             │           │
  │───────────►│              │             │           │
  │            │  Get vIBAN   │             │           │
  │            │─────────────►│             │           │
  │            │              │             │           │
  │            │  Returns     │             │           │
  │            │  FR76 IBAN   │             │           │
  │            │◄─────────────│             │           │
  │  Show IBAN │              │             │           │
  │◄───────────│              │             │           │
  │            │              │             │           │
  │  Sends €100 via SEPA      │             │           │
  │──────────────────────────────────────►│            │
  │            │              │             │           │
  │            │  Webhook:    │             │           │
  │            │  deposit     │             │           │
  │            │  received    │             │           │
  │            │◄─────────────│             │           │
  │            │  Mint USDC   │             │           │
  │            │──────────────────────────────────────►│
  │            │              │             │           │
  │  +100 USDC │              │             │           │
  │◄───────────│              │             │           │
```
