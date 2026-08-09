# Stellar Broker Integration — In-App Swaps

## Overview

Tilt Pay integrates **Stellar Broker** to enable direct asset swaps on the Stellar DEX from within the app. Users convert between USDC, XLM, and EURC without leaving the Tilt Pay interface.

## Supported Pairs

| From | To | Typical Spread |
|------|----|---------------|
| USDC | XLM | 0.1-0.3% |
| USDC | EURC | 0.1-0.2% |
| XLM | USDC | 0.1-0.3% |
| EURC | USDC | 0.1-0.2% |

## Implementation

```typescript
// sdk/src/swap.ts
import * as StellarSdk from '@stellar/stellar-sdk';

export class StellarSwap {
  private server = new StellarSdk.Horizon.Server('https://horizon.stellar.org');
  
  readonly USDC = new StellarSdk.Asset('USDC', 'GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN');
  readonly EURC = new StellarSdk.Asset('EURC', 'GDHU6WRG4IEQXM5NZ4BMPKOXHW76MZM4Y2IEMFDVXBSDP6SJY4ITNPP');
  readonly XLM = StellarSdk.Asset.native();
  
  // Get best quote for a swap
  async getQuote(
    fromAsset: StellarSdk.Asset,
    toAsset: StellarSdk.Asset,
    sendAmount: string
  ): Promise<SwapQuote> {
    const paths = await this.server
      .strictSendPaths(fromAsset, sendAmount, [toAsset])
      .call();
    
    if (!paths.records.length) throw new Error('No swap path found');
    
    const best = paths.records[0];
    return {
      fromAsset,
      toAsset,
      sendAmount,
      receiveAmount: best.destination_amount,
      path: best.path,
      pricePerUnit: (
        parseFloat(best.destination_amount) / parseFloat(sendAmount)
      ).toFixed(7),
      validUntil: Date.now() + 30_000,
    };
  }
  
  // Execute swap with slippage protection
  async executeSwap(
    wallet: TiltPayWallet,
    quote: SwapQuote,
    slippagePct: number = 0.5
  ) {
    if (Date.now() > quote.validUntil) {
      throw new Error('Quote expired — please refresh');
    }
    
    const minReceive = (
      parseFloat(quote.receiveAmount) * (1 - slippagePct / 100)
    ).toFixed(7);
    
    const account = await this.server.loadAccount(wallet.publicKey);
    
    const tx = new StellarSdk.TransactionBuilder(account, {
      fee: StellarSdk.BASE_FEE,
      networkPassphrase: StellarSdk.Networks.PUBLIC,
    })
    .addOperation(StellarSdk.Operation.pathPaymentStrictSend({
      sendAsset: quote.fromAsset,
      sendAmount: quote.sendAmount,
      destination: wallet.publicKey, // swap to self
      destAsset: quote.toAsset,
      destMin: minReceive,
      path: quote.path,
    }))
    .setTimeout(30)
    .build();
    
    const signed = await wallet.sign(tx);
    return await this.server.submitTransaction(signed);
  }
}

interface SwapQuote {
  fromAsset: StellarSdk.Asset;
  toAsset: StellarSdk.Asset;
  sendAmount: string;
  receiveAmount: string;
  path: StellarSdk.Asset[];
  pricePerUnit: string;
  validUntil: number;
}
```

## Resources
- [Stellar DEX Documentation](https://developers.stellar.org/docs/learn/fundamentals/stellar-consensus-protocol)
- [Stellar Broker](https://stellarbroker.com)
