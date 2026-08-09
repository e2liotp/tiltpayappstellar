# Tap-to-Pay — Soroban Smart Contracts

## Overview

The core Tilt Pay feature: contactless peer-to-peer USDC payments between smartphones using **BLE (Bluetooth Low Energy)** for device discovery and **Soroban smart contracts** for settlement on Stellar.

## Payment Flow

```
Phase 1: BLE Discovery (off-chain)
├── Payer broadcasts BLE advertisement with app identifier
├── Recipient scans → discovers nearby Tilt Pay devices
├── ECDH key exchange over BLE (encrypted channel)
└── Recipient's Stellar public key transmitted to payer

Phase 2: Transaction Building (off-chain)
├── Payer enters amount in app
├── App builds Soroban invocation transaction
├── Fee calculated (75-100 bps on amount)
└── Transaction presented to payer for approval

Phase 3: Settlement (on-chain — Stellar)
├── Payer signs transaction via Privy (on-device)
├── Transaction submitted to Stellar network
├── Soroban contract validates and executes:
│   ├── Check payer balance ≥ amount + fee
│   ├── Transfer (amount - fee) USDC → recipient
│   ├── Transfer fee USDC → Tilt Pay fee collector
│   └── Mark nonce as used (replay prevention)
└── Transaction confirmed (~3-5 seconds)

Phase 4: Confirmation (off-chain)
├── Confirmation received from Stellar Horizon
├── BLE notification to both devices
└── Both apps update displayed balances
```

## Soroban Contract

### Contract Interface

```rust
// contracts/src/tap_to_pay.rs

#![no_std]
use soroban_sdk::{contract, contractimpl, Address, Env, Symbol, token};

#[contract]
pub struct TapToPayContract;

#[derive(Clone)]
#[contracttype]
pub enum DataKey {
    Admin,
    UsdcAddress,
    FeeCollector,
    FeeBps,
    Nonce(Address),
}

#[contracttype]
pub struct PaymentEvent {
    pub payer: Address,
    pub recipient: Address,
    pub amount: i128,
    pub fee_amount: i128,
    pub nonce: u64,
    pub timestamp: u64,
}

#[contractimpl]
impl TapToPayContract {
    
    /// Initialize the contract
    pub fn initialize(
        env: Env,
        admin: Address,
        usdc_address: Address,
        fee_collector: Address,
        fee_bps: u32,       // e.g., 100 = 1.00%
    ) {
        admin.require_auth();
        
        if env.storage().instance().has(&DataKey::Admin) {
            panic!("already initialized");
        }
        
        env.storage().instance().set(&DataKey::Admin, &admin);
        env.storage().instance().set(&DataKey::UsdcAddress, &usdc_address);
        env.storage().instance().set(&DataKey::FeeCollector, &fee_collector);
        env.storage().instance().set(&DataKey::FeeBps, &fee_bps);
    }
    
    /// Execute a Tap-to-Pay payment
    pub fn pay(
        env: Env,
        payer: Address,
        recipient: Address,
        amount: i128,       // in USDC stroops (1 USDC = 10_000_000 stroops)
        nonce: u64,
    ) -> i128 {
        // 1. Require payer authorization
        payer.require_auth();
        
        // 2. Validate inputs
        if amount <= 0 { panic!("amount must be positive"); }
        if payer == recipient { panic!("payer and recipient must differ"); }
        
        // 3. Check and consume nonce (replay attack prevention)
        let nonce_key = DataKey::Nonce(payer.clone());
        let last_nonce: u64 = env.storage()
            .persistent()
            .get(&nonce_key)
            .unwrap_or(0);
        if nonce <= last_nonce { panic!("invalid nonce"); }
        env.storage().persistent().set(&nonce_key, &nonce);
        
        // 4. Calculate fee
        let fee_bps: u32 = env.storage().instance().get(&DataKey::FeeBps).unwrap();
        let fee_amount = (amount * fee_bps as i128) / 10_000;
        let recipient_amount = amount - fee_amount;
        
        // 5. Get USDC token client
        let usdc_address: Address = env.storage()
            .instance()
            .get(&DataKey::UsdcAddress)
            .unwrap();
        let usdc = token::Client::new(&env, &usdc_address);
        
        // 6. Transfer to recipient
        usdc.transfer(&payer, &recipient, &recipient_amount);
        
        // 7. Transfer fee to collector
        let fee_collector: Address = env.storage()
            .instance()
            .get(&DataKey::FeeCollector)
            .unwrap();
        if fee_amount > 0 {
            usdc.transfer(&payer, &fee_collector, &fee_amount);
        }
        
        // 8. Emit payment event
        env.events().publish(
            (Symbol::new(&env, "payment"),),
            PaymentEvent {
                payer: payer.clone(),
                recipient: recipient.clone(),
                amount,
                fee_amount,
                nonce,
                timestamp: env.ledger().timestamp(),
            }
        );
        
        recipient_amount
    }
    
    /// Update fee (admin only)
    pub fn update_fee(env: Env, admin: Address, new_fee_bps: u32) {
        admin.require_auth();
        let stored_admin: Address = env.storage()
            .instance()
            .get(&DataKey::Admin)
            .unwrap();
        if admin != stored_admin { panic!("unauthorized"); }
        if new_fee_bps > 500 { panic!("fee cannot exceed 5%"); }
        env.storage().instance().set(&DataKey::FeeBps, &new_fee_bps);
    }
    
    /// Get current fee in bps
    pub fn get_fee_bps(env: Env) -> u32 {
        env.storage().instance().get(&DataKey::FeeBps).unwrap_or(100)
    }
}
```

### Contract Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use soroban_sdk::testutils::{Address as _, AuthorizedFunction};
    use soroban_sdk::{token, Address, Env, IntoVal};

    #[test]
    fn test_basic_payment() {
        let env = Env::default();
        env.mock_all_auths();
        
        let admin = Address::generate(&env);
        let payer = Address::generate(&env);
        let recipient = Address::generate(&env);
        let fee_collector = Address::generate(&env);
        
        // Deploy USDC mock
        let usdc_id = env.register_stellar_asset_contract_v2(admin.clone());
        
        // Deploy TapToPay contract
        let contract_id = env.register(TapToPayContract, ());
        let client = TapToPayContractClient::new(&env, &contract_id);
        
        // Initialize
        client.initialize(&admin, &usdc_id.address(), &fee_collector, &100u32);
        
        // Mint USDC to payer
        let usdc = token::StellarAssetClient::new(&env, &usdc_id.address());
        usdc.mint(&payer, &1_000_0000000i128); // 1000 USDC
        
        // Execute payment: 100 USDC
        let amount = 100_0000000i128; // 100 USDC in stroops
        let result = client.pay(&payer, &recipient, &amount, &1u64);
        
        // Recipient gets 99 USDC (1% fee)
        assert_eq!(result, 99_0000000i128);
        
        // Fee collector gets 1 USDC
        let usdc_client = token::Client::new(&env, &usdc_id.address());
        assert_eq!(usdc_client.balance(&fee_collector), 1_0000000i128);
        assert_eq!(usdc_client.balance(&recipient), 99_0000000i128);
    }
    
    #[test]
    #[should_panic(expected = "invalid nonce")]
    fn test_replay_attack_prevention() {
        // ... test that same nonce cannot be reused
    }
}
```

## BLE Implementation (React Native)

```typescript
// sdk/src/ble.ts
import BleManager from 'react-native-ble-plx';

export class TiltPayBLE {
  private manager = new BleManager();
  
  // Payer: advertise availability
  async startAdvertising(stellarPublicKey: string) {
    await this.manager.startAdvertising({
      serviceUUIDs: ['TILTPAY-UUID-V1'],
      localName: 'TiltPay',
      serviceData: {
        'TILTPAY-UUID-V1': Buffer.from(stellarPublicKey).toString('base64'),
      },
    });
  }
  
  // Recipient: scan for nearby payers
  async scanForPayers(onFound: (device: TiltPayDevice) => void) {
    this.manager.startDeviceScan(
      ['TILTPAY-UUID-V1'],
      { allowDuplicates: false },
      (error, device) => {
        if (error || !device) return;
        const publicKey = this.extractPublicKey(device);
        onFound({ id: device.id, publicKey, rssi: device.rssi });
      }
    );
  }
  
  async stopScan() {
    this.manager.stopDeviceScan();
  }
}
```

## Deployment

### Testnet
```bash
# Install Soroban CLI
cargo install --locked soroban-cli

# Build contract
cargo build --target wasm32-unknown-unknown --release

# Deploy to testnet
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/tap_to_pay.wasm \
  --source TILTPAY_TESTNET_KEY \
  --rpc-url https://soroban-testnet.stellar.org \
  --network-passphrase "Test SDF Network ; September 2015"

# Initialize contract
soroban contract invoke \
  --id CONTRACT_ID \
  --source TILTPAY_TESTNET_KEY \
  -- initialize \
  --admin ADMIN_ADDRESS \
  --usdc_address USDC_TESTNET_ADDRESS \
  --fee_collector FEE_COLLECTOR_ADDRESS \
  --fee_bps 100
```
