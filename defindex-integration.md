# DeFindex Integration — Automated USDC Yield

## Overview

Tilt Pay integrates **DeFindex** vault protocol on Stellar to offer users automatic yield on their idle USDC balances. The same approach used by Meru and Beans on Stellar. Users earn ~4-6% APY without any DeFi interaction.

## User Experience

```
User sees in app:
┌─────────────────────────────────┐
│  💰 Your Balance                │
│  $1,004.11 USDC                 │
│                                 │
│  📈 Earning 4.8% APY            │
│  +$4.11 earned this month       │
│                                 │
│  [Withdraw instantly]           │
└─────────────────────────────────┘
```

Zero DeFi complexity. Zero manual actions after activation.

## Integration Code

```typescript
// sdk/src/yield.ts
import { DeFindexVault } from '@defindex/stellar-sdk';
import * as StellarSdk from '@stellar/stellar-sdk';

const DEFINDEX_USDC_VAULT = 'VAULT_ADDRESS_ON_STELLAR';

export class TiltPayYield {
  private vault: DeFindexVault;
  private server: StellarSdk.Horizon.Server;
  
  constructor() {
    this.vault = new DeFindexVault(DEFINDEX_USDC_VAULT);
    this.server = new StellarSdk.Horizon.Server('https://horizon.stellar.org');
  }
  
  // Called once when user activates yield feature
  async activate(wallet: TiltPayWallet, amountUSDC: string) {
    const tx = await this.vault.buildDepositTx({
      depositor: wallet.publicKey,
      amount: amountUSDC,
    });
    const signed = await wallet.sign(tx);
    return await this.server.submitTransaction(signed);
  }
  
  // Real-time APY from DeFindex
  async getCurrentAPY(): Promise<number> {
    const info = await this.vault.getVaultInfo();
    return info.current_apy; // e.g., 4.8
  }
  
  // User's current position
  async getPosition(publicKey: string) {
    const pos = await this.vault.getUserPosition(publicKey);
    const sharePrice = await this.vault.getSharePrice();
    const currentValue = pos.shares * sharePrice;
    
    return {
      deposited: pos.deposited_amount,
      currentValue,
      yieldEarned: currentValue - pos.deposited_amount,
      apy: await this.getCurrentAPY(),
    };
  }
  
  // Instant withdrawal
  async withdraw(wallet: TiltPayWallet, shares?: number) {
    const pos = await this.getPosition(wallet.publicKey);
    const sharesToRedeem = shares ?? pos.shares; // default: all
    
    const tx = await this.vault.buildWithdrawTx({
      depositor: wallet.publicKey,
      shares: sharesToRedeem,
    });
    
    const signed = await wallet.sign(tx);
    return await this.server.submitTransaction(signed);
  }
}
```

## Regulatory Note

DeFindex integration is non-custodial. The user's funds go directly from their Stellar wallet to the DeFindex vault smart contract — Tilt Pay acts only as a UI facilitator, never holding user funds. Tilt Pay passes 100% of the yield to users.

## Resources

- [DeFindex Documentation](https://defindex.io/docs)
- [DeFindex on Stellar](https://stellar.org/ecosystem/defindex)
