# Privy Wallet Integration

## Overview

Tilt Pay uses **Privy** to create embedded, non-custodial Stellar wallets for users without exposing any seed phrases or blockchain complexity.

## Why Privy

- Users authenticate via phone number, email, or social login — no crypto knowledge required
- Private keys are stored in the device's secure enclave (iOS Keychain / Android Keystore)
- Tilt Pay backend never has access to private keys
- Supports React Native out of the box

## Implementation

### 1. Initialize Privy

```typescript
import { PrivyProvider } from '@privy-io/expo';

// App.tsx
export default function App() {
  return (
    <PrivyProvider
      appId={process.env.PRIVY_APP_ID}
      config={{
        embeddedWallets: {
          createOnLogin: 'all-users',
          requireUserPasswordOnCreate: false,
        },
        loginMethods: ['sms', 'email', 'google', 'apple'],
        defaultChain: 'stellar', // Custom Stellar config
      }}
    >
      <TiltPayApp />
    </PrivyProvider>
  );
}
```

### 2. Create Wallet on Signup

```typescript
import { usePrivy, useEmbeddedWallet } from '@privy-io/expo';
import * as StellarSdk from '@stellar/stellar-sdk';

export function useCreateStellarWallet() {
  const { login } = usePrivy();
  
  const createWallet = async (phoneNumber: string) => {
    // 1. Authenticate user
    await login({ loginMethod: 'sms', phoneNumber });
    
    // 2. Privy auto-creates embedded wallet
    // 3. Derive Stellar keypair from wallet entropy
    const keypair = StellarSdk.Keypair.fromRawEd25519Seed(
      await getPrivyWalletSeed()
    );
    
    // 4. Fund account on Stellar (Tilt Pay sponsors minimum XLM)
    await fundStellarAccount(keypair.publicKey());
    
    return keypair.publicKey();
  };
  
  return { createWallet };
}
```

### 3. Sign Stellar Transactions

```typescript
export async function signStellarTransaction(
  transaction: StellarSdk.Transaction
): Promise<StellarSdk.Transaction> {
  const wallet = useEmbeddedWallet();
  
  // Private key never leaves secure enclave
  const signature = await wallet.sign({
    message: transaction.hash().toString('hex'),
    type: 'stellar',
  });
  
  transaction.addSignature(
    wallet.publicKey,
    signature
  );
  
  return transaction;
}
```

## Security Notes

- Private keys generated and stored in device secure enclave
- Tilt Pay has zero access to user private keys
- Recovery via Privy's social recovery (not seed phrase)
- All signing operations happen on-device

## Resources

- [Privy Documentation](https://docs.privy.io)
- [Privy React Native SDK](https://docs.privy.io/guide/react-native)
