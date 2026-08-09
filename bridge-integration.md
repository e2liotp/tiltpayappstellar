# Bridge Integration — Fiat On/Off-Ramp

## Overview

Tilt Pay uses **Bridge by Stripe** to issue USD and EUR virtual IBANs (vIBANs) and enable seamless fiat ↔ USDC conversion on Stellar.

## Supported Operations

| Operation | Method | Fee | Settlement |
|-----------|--------|-----|-----------|
| Deposit EUR | SEPA | Free | Instant |
| Deposit USD | ACH | $2.00 | T+1 |
| Withdraw EUR | SEPA | Free | Instant |
| Withdraw USD | ACH | $2.00 | T+1 |

## Architecture

```
User deposits €100 via SEPA
    → Bridge receives EUR in virtual account
    → Bridge mints 100 USDC on Stellar
    → Tilt Pay wallet credited: +100 USDC

User withdraws $50 USDC
    → Tilt Pay burns 50 USDC on Stellar
    → Bridge sends $50 via ACH to user bank
    → Bank account credited within 1 business day
```

## Implementation

```typescript
// sdk/src/onramp.ts
import Bridge from '@bridge-xyz/node-sdk';

export class TiltPayOnRamp {
  private bridge = new Bridge({ apiKey: process.env.BRIDGE_API_KEY });
  
  // Create a virtual IBAN for a user
  async createVirtualAccount(
    userId: string,
    currency: 'USD' | 'EUR',
    stellarPublicKey: string
  ) {
    return await this.bridge.virtualAccounts.create({
      customer_id: userId,
      source: { currency },
      destination: {
        payment_rail: 'stellar',
        currency: 'usdc',
        to_address: stellarPublicKey,
      },
    });
  }
  
  // Handle incoming deposit webhook from Bridge
  async handleDepositWebhook(event: BridgeWebhookEvent) {
    if (event.type !== 'virtual_account.payment.processed') return;
    
    const { customer_id, amount, currency } = event.data;
    
    // Bridge automatically mints USDC on Stellar
    // We just update our internal records
    await this.db.transactions.create({
      userId: customer_id,
      type: 'deposit',
      amount,
      currency,
      status: 'completed',
      stellarTxHash: event.data.stellar_transaction_hash,
    });
    
    await this.notifyUser(customer_id, 'deposit_received', amount);
  }
  
  // Initiate withdrawal
  async withdraw(
    userId: string,
    amountUSDC: string,
    destinationIBAN: string
  ) {
    return await this.bridge.transfers.create({
      amount: amountUSDC,
      on_behalf_of: userId,
      source: {
        payment_rail: 'stellar',
        currency: 'usdc',
        from_address: await this.getUserStellarAddress(userId),
      },
      destination: {
        payment_rail: 'sepa',
        currency: 'eur',
        iban: destinationIBAN,
      },
    });
  }
}
```

## Resources
- [Bridge Documentation](https://docs.bridge.xyz)
- [Bridge Stellar Integration](https://docs.bridge.xyz/stellar)
