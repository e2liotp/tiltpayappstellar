# Threat model: Tilt Pay Stellar rail

Revision of 2026-11-26 (Tranche 2). It replaces the version of 2026-11-23. A French version with the same content is in
[`threat-model.fr.md`](threat-model.fr.md); if the two differ, this one prevails. The checklist published in this repository,
[`docs/security-checklist-tranche2.md`](../docs/security-checklist-tranche2.md) (in French), is the version of 2026-11-23;
it predates this revision.

**Update of 2026-11-27.** The Tranche 2 backend was deployed to production on 2026-11-27 (according to the deployment
manifests), after this review, and later changes followed, among them an address lookup by a third party for the bank
account form and a change in which alerts are sent by e-mail. Those later changes are not covered here. No new review
was made after these deployments: the state table, the "Where" columns and the statements about production describe
2026-11-26 unless they give another date, and have not been re-verified in production. The evidence files cited below
are not published in this repository yet; they are available on request.

## 0. How to read this document

- It is **not** a security attestation. It does not replace an external audit, and no external audit of the Soroban
  contract has been completed.
- **The source code is private.** File names, test names and commit hashes are given for a reviewer who has access
  (on request to the Tilt Pay team). What can be checked from outside is marked **public** in the evidence columns.
- **Publication rule.** A weakness that is still open in production is not described in this public version. Where a
  vector or a control has one, its status says **open item**. Missing detail does not mean the risk is low. This public
  version therefore does not list every residual risk.
- Statements about the code were checked on 2026-11-26 by reading the code at the commits below and by running tests.
  This revision was prepared with an AI coding assistant. The team has not signed it yet; the checklist published
  here predates it.
- Operating parameters (ceilings, rate limits, thresholds, hosting) are intentionally left out.
- The Tranche 2 backend was deployed to testnet on 2026-11-26, after that review. The state columns were updated because
  the deployed source tree is the one of the candidate; no new code review was made.

### Code states

| Tag | State | Commit | Deployed |
| --- | --- | --- | --- |
| **P** | Production backend (Stellar public network) | backend `eb22ba5` | Yes on 2026-11-26, according to the deployment manifests; replaced on 2026-11-27 |
| **T** | Testnet backend deployed on 2026-11-26: the Tranche 2 backend | backend `20a588f` (same source tree as `8c08d40`) | Yes on 2026-11-26, on testnet only at that date, according to the deployment manifests and new public behaviour. The running image was not inspected |
| **C** | Tranche 2 candidate | backend `8c08d40`, mobile app `83ae2a5` | Backend: on testnet (as T) since 2026-11-26, in production since 2026-11-27 (running commit not verified). App: a testnet build was produced; no distribution or device test is claimed |
| **App** | Mobile app code before the candidate (last commit setting a build number) | mobile app `0cd5b57` | Which build users run was not verified. Later app builds exist; they are not covered by this review |
| **Contract** | Soroban Tap-to-Pay contract, **testnet only** | source `3b8057c`, extra tests `7dfeef7`, wasm `acd620e5…7264` | On testnet. **No contract is configured in production** |
| Previous testnet | Testnet backend before 2026-11-26, older than production | backend `35ccce7` | No longer deployed; cited where a run or a behaviour dates from it |

"Where" columns below use P, T, C and App. A control marked **T, C** and not P is in the source deployed on testnet,
**not in production** on 2026-11-26; it was not necessarily exercised on the server (what was observed there: § 7 and § 9). A control
that exists only in the candidate app is not claimed as being in service.

## 1. Official attack vectors: summary

| # | Vector | Section | Status |
| --- | --- | --- | --- |
| V1 | Replay attacks, nonce validation | § 4.1 | Mitigated for the movement of funds; open item |
| V2 | Reentrancy | § 4.2 | Mitigated on the testnet contract (platform rule, tested) |
| V3 | Integer overflow | § 4.3 | Mitigated; residual risk stated |
| V4 | Privy key compromise scenarios | § 4.4 | Partially mitigated: structural trust; key rotation and response not exercised; open item |
| V5 | Bridge API failure modes | § 4.5 | Mitigated for integrity of money movements; availability and data risks remain; open item |
| V6 | DeFindex API failure modes | § 4.6 | Partially mitigated; no fallback when the provider is down; open items |
| V7 | Front-running on Stellar DEX swaps | § 4.7 | Loss bounded by the signed minimum received; exposure up to the tolerance remains; open items |
| V8 | Tap-to-Pay BLE / NFC layer | § 4.8 | Partially mitigated; open items |

## 2. Scope

In scope: the mobile app on the Stellar rail; the API for the Stellar, Bridge and Apple / Google sign-in parts;
embedded Stellar wallets provided by **Privy**; the **sponsor** account (reserves and network fees paid for the user,
fee-bump envelopes); the Soroban **Tap-to-Pay** contract; **Earn** through **DeFindex** vaults; asset swaps through the
Stellar DEX (SDEX) and the third-party router **Stellar Broker**; sponsored trustlines; virtual accounts and
withdrawals through **Bridge**; the BLE / NFC exchange between two phones.

Out of scope: the earlier wallet rail and the migration from it, the business platform and SDK, hosting and operations,
and the internal security of Privy, Bridge, DeFindex, Stellar Broker and the Stellar network.

## 3. Assets and trust boundaries

| Asset | Where it lives | Effect of a compromise |
| --- | --- | --- |
| Users' USDC | Users' Stellar accounts (Privy embedded wallets) | Direct loss for the user |
| Users' Earn shares | DeFindex vault, under the user's wallet | Loss if the vault or its strategy is affected |
| Key that attests user identity to Privy | Secrets manager, API memory | Signing sessions opened in a user's name (§ 4.4) |
| Sponsor account key | Secrets manager, API memory | Loss of the sponsor's XLM; signature of fee envelopes; no signing power over users' accounts |
| Tap-to-Pay contract administrator key | Kept outside the API | Change of the contract fee, within the bounds fixed by the contract |
| Fee collector accounts | The API only knows their addresses | The API cannot spend collected fees |
| Provider API credentials | Secrets manager | Calls in our name, quota exhaustion, access to provider data |
| Webhook verification key (Bridge) | API configuration | Integrity of deposit and withdrawal events |
| Sessions, PIN, device secrets | User device, API database (hashed) | Account takeover, hence use of the wallet |
| Payment intents and signed envelopes | API database | Double send if idempotency breaks |
| Personal and banking data | API database, Bridge | Data leak (§ 4.5) |
| Availability of payments, swaps, Earn, Tap-to-Pay | API, sponsor, Horizon, Soroban RPC | Users blocked |

```
                 (1) TLS + Tilt Pay session
  Mobile app  ─────────────────────────────►  Tilt Pay API  ──(4)──►  Stellar (Horizon, Soroban RPC)
   │   │   ▲                                   │  │  │  │
   │   │   └──(9) BLE / NFC ── other phone     │  │  │  └──(5)──►  DeFindex (transaction built by a third party)
   │   └─(3) Privy SDK: signature of a hash    │  │  └─────(6)──►  swap router (quote, third-party transaction)
   │                                           │  └────────(2)──►  Privy (server API; Privy reads our public keys)
   └─(8) Apple / Google identity token ───────►└───────────(7)◄─►  Bridge (API + signed webhooks)
```

| # | Boundary | What is not trusted |
| --- | --- | --- |
| 1 | App to API | Everything the app sends: amounts, addresses, signatures, headers |
| 2 | API to Privy | Privy's answers **are** trusted for wallet identity; Privy trusts the identity tokens signed by the API |
| 3 | App to Privy | The app asks for a signature on a hash it recomputed from the decoded transaction |
| 4 | API to Stellar | Network data is public; the target network is checked again |
| 5 | API to DeFindex | **A transaction returned by DeFindex is treated as hostile** until re-read |
| 6 | API to swap router | A quote is informative; a router-built transaction is re-read as if hostile |
| 7 | API to Bridge | Webhooks are accepted only when signed; funding instructions are re-read; Bridge is trusted for the funding address |
| 8 | App, Apple / Google, API | Identity token verified by the server (issuer, audience, nonce, single use) |
| 9 | Phone to phone | The local radio link is **not** an authentication channel |

The app calls only the API, except for signing in the Privy SDK and Apple / Google sign-in. The API calls Stellar,
Privy, DeFindex, the swap router and Bridge (see the update note for a third party added later). Tilt Pay does not hold the users' wallet keys; § 4.4 states the limit of that
sentence.

## 4. Official attack vectors

### 4.1 V1: replay attacks and nonce validation

Production has **no Tap-to-Pay contract configured** (public configuration, checked on 2026-11-26): a production Tap
payment settles as two classic payments (merchant, fee) in one atomic transaction. The contract nonce applies to the
testnet contract only.

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| A settled contract payment is submitted again | Per-payer nonce, strictly increasing, in persistent storage, bounded to ledger time plus 24 h; payer authorization bound to the call arguments; a failed payment does not consume the nonce | Contract | 33 of 33 contract tests. **Public, live testnet:** the nonce of settled payment [`58889f7a…`](https://stellar.expert/explorer/testnet/tx/58889f7a5b2fbdda5a1bbe65ed43ce5226d7d972cefda24aa48a53a627630550) is refused with `Error(Contract, #5)` while a fresh nonce is accepted (simulation) |
| The same payment is requested twice (double tap, retry) | Mandatory idempotency key with a fingerprint of the request (conflict if reused with other parameters); one active intent per source account; one active **or confirmed** intent per payment request, enforced by unique database indexes | P, T, C | `stellar_service.spec.ts` ("replays the same instruction without preparing another transaction", "rejects changed amounts under the same key", "reserves a source sequence across concurrent requests") |
| A signed payment or activation envelope is sent to the network again | Stellar account sequence numbers and time bounds; the exact envelope and hashes are stored **before** broadcasting; only that envelope is resubmitted; an unknown outcome stays unknown until reconciled | P, T, C | `stellar_service.spec.ts` ("persists the exact signed envelope and hashes before broadcasting", "only one concurrent submit broadcasts and confirmed retries are idempotent", "timeouts remain unknown and block another payment until reconciliation") |
| The client substitutes another transaction at submission | The client sends only a signature; the API checks that it signs the hash of the **stored** transaction | P, T, C | `stellar_crypto.spec.ts` ("rejects another signer, a wrong network and a modified persisted hash") |
| A webhook or a social sign-in token is replayed | See § 4.5 and § 5.4 | P | See those sections |

Residual risk:

- A nonce protects a signed call, not a business intent: two payments built with two nonces and both signed will both
  execute. Preventing that is the application's job (request-level uniqueness above).
- The nonce comes from the server clock; it is safe while one intent is active per payer.
- Nonces are per contract instance. Behaviour after storage expiry was tested in the local host only.
- **Open item** (§ 6).

Details of the contract tests: `security-evidence-tranche2.md`, § 5.

### 4.2 V2: reentrancy

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| A token contract calls back into `pay`, `set_fee_bps` or the getters during a transfer | The Soroban host refuses a call into a contract already on the call stack; the nonce is written before any token call | Contract | `security.rs`: hostile token calling back directly and through a relay, all refused; control on an instance that is not on the stack succeeds |
| A payer account contract calls `pay` again from its authorization check | Same platform rule | Contract | `payer_account_contract_cannot_reenter_during_check_auth` |
| The token is swapped for a hostile one | Token address set once at initialization; no function changes it or upgrades the code | Contract | **Public, read only:** the testnet instance points to the built-in Stellar Asset Contract of testnet USDC |

Residual risk: the contract has no guard of its own, so protection rests on the platform rule. That rule was exercised
on a local host (protocol 28) while testnet reported protocol 30; no hostile token was deployed on the live network.
Third-party contracts (yield vaults, router) are not covered by these tests.

### 4.3 V3: integer overflow

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| A huge amount wraps the fee computation | Release build with overflow checks: the product traps and the whole transaction is reverted, nonce included | Contract | Tests at `i128::MAX` and at both sides of the exact boundary. **Public, live simulation:** overflowing amounts trap in the deployed wasm |
| Zero or negative amount, excessive fee | Amounts `<= 0` rejected; fee bounded to 75–100 basis points at initialization and at each change | Contract | Contract tests |
| Amount overflow or rounding error in the backend | Amounts are decimal strings with at most 7 decimals, computed as integers (`BigInt`) and bounded to Stellar's signed 64-bit range; amounts passed to the yield provider are refused beyond the safe integer range | P, T, C | `stellar_service.spec.ts` ("preserves one stroop, int64 maximum, and exact Tap fees", "rejects float syntax, excess precision, zero payments, negatives and int64 overflow") |

Residual risk: the contract reports a generic VM trap rather than a typed error, and its safety depends on the build
setting (no explicit checked multiplication). Very small amounts round the fee down to zero. Some values read from
third-party APIs arrive as JSON numbers; the previous testnet backend (`35ccce7`) read the vault share count that way.

### 4.4 V4: Privy key compromise scenarios

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| **4a.** Theft of the key that signs the identity tokens Privy trusts. Its holder could open signing sessions for any user | Key outside the code, read from a secrets manager; short-lived RS256 tokens with fixed issuer and audience; rotation by key identifier, previous keys kept as public keys only; the published key set holds no private material; the API alerts when it issues an unusual number of tokens to one user | P, T, C | `stellar_crypto.spec.ts` ("issues a five-minute RS256 JWT and publishes only public keys…", "rejects private material in previous JWKS"). **Public, live:** `/.well-known/privy-jwks.json` of the testnet API returns only public RSA fields (checked on both environments on 2026-11-26, and again on testnet after the deployment, reading) |
| **4b.** Theft of the application credentials the API uses to call Privy | Kept server side; the app receives public identifiers only | P, T, C | Public configuration endpoint. **The effect of such a theft depends on Privy's authorization model and was not verified** |
| **4c.** A stolen Tilt Pay session is used to obtain an identity token | A valid session is required; the answer is not cached | P, T, C | Code reading |
| **4d.** A user binds someone else's wallet, or a wallet another party can sign | The API looks the Privy user up by a Tilt Pay identifier and requires a Privy Stellar wallet linked to it, not delegated, not imported, signable by the user, without additional signer, not archived, with a matching address. No address declared by the app is trusted | P, T, C | `privy_identity.spec.ts` (4 tests) |
| **4e.** The user's device is compromised | See § 5.1 | App | |
| **4f.** Privy is unavailable | No signature is possible. No fallback (expected with a non-custodial wallet) | all | |
| **4g.** Lost device, wallet recovery | Relies on the wallet provider. **Not described or tested here** | | |

Response if 4a is suspected (**written procedure, never rehearsed**):

1. close the Stellar rail with its server flag, which stops token issuance and the published key set;
2. install a new signing key and publish **only** the new public key (the compromised one is not kept as a previous key);
   how long the provider caches keys was not measured;
3. revoke Tilt Pay sessions; closing a Tilt Pay session does **not** close an already open Privy session;
4. review ledger operations of the affected wallets and inform users.

Residual risk:

- **Structural.** With Privy custom authentication, "non-custodial" holds as long as this key and the API that reads it
  are not compromised.
- Tokens signed outside the API with a stolen key would not appear in the API's own monitoring.
- No hardware protection of the key is claimed. Key rotation has not been proven by an exercise.
- The wallet check runs when the wallet is registered.
- **Open item** (§ 6).

### 4.5 V5: Bridge API failure modes

The Bridge domain code is identical in P, T and C. Whether the feature is open in each environment is not asserted.

| Failure mode | Behaviour | Evidence |
| --- | --- | --- |
| Forged webhook | RSA signature over timestamp and raw body, with a key specific to the endpoint; refused otherwise | `bridge_webhook.spec.ts` |
| Replayed or duplicated webhook | Stored by event identifier; duplicates are flagged and not applied again | same |
| Stale timestamp | Rejected with a client error so that the provider retries with a fresh one | same |
| Lost webhook | Scheduled reconciliation of deposits and withdrawals; the app can ask for a refresh of the history | `bridge_withdrawals.spec.ts` |
| Out-of-order delivery, concurrent workers | Applied in sequence order; events are leased with row locks; a withdrawal state only moves forward | `bridge_webhook.spec.ts`, `bridge_withdrawals.spec.ts` |
| An event that keeps failing | Backoff, reported as stuck, manual replay by authorized staff | `bridge_webhook_replay.spec.ts` |
| Event content | Transfer and customer events only trigger a new read at the provider. Deposit activity is applied from the signed event, and a deposit is marked as received on-chain only once the matching payment is seen on Stellar | code reading, `bridge_webhook.spec.ts` |
| Timeout or conflict on a creation (effect unknown) | Hard timeout; the transfer is searched by reference; the same idempotency key is reused, so no second transfer is created | `bridge_withdrawals.spec.ts` ("a timeout after the provider acted finds the transfer instead of creating another") |
| Rate limit, server error, outage, rejected credentials | Typed errors; clients receive a generic message for server-side failures; no redirect is followed, so the API key does not travel to another host. No alternative provider | `bridge_adapter.spec.ts` |
| Unknown transfer state | Raised as an error; the withdrawal is left untouched | `bridge_withdrawals.spec.ts` |
| Unusable funding instructions (other network or currency, memo that cannot be sent, other amount, other source) | The withdrawal fails **before** the user pays. A text memo asked by the provider is **accepted** and must be on the payment | same |
| Payment that does not match the withdrawal | Only an exact payment (address, amount, asset, memo), from the user's wallet, before expiry, once, can fund it | same |
| Withdrawal to another user's bank account | Bank account and withdrawal filtered by owner; idempotency key required | same |
| Data at rest | The API stores provider references, **and also** the account holder name, bank name, last four characters, deposit instructions and the webhook events as received | code reading |

Residual risk: Bridge is trusted for the funding address and deposit statuses; fiat operations stop while Bridge is
down; a database compromise would expose the stored banking and identity fields; no failure drill was run against a
deployed environment for this revision. **Open item** (§ 6).

### 4.6 V6: DeFindex API failure modes

DeFindex builds the deposit or withdrawal transaction, the user signs it in the app, and the API submits it to Stellar
inside a fee-bump envelope paid by the sponsor. The feature is closed unless a server flag opens it.

| Failure mode | Behaviour | Where | Evidence |
| --- | --- | --- | --- |
| Compromised or faulty provider returns another contract, function, beneficiary, amount or extra operation | The server re-reads the transaction before returning it **and** at submission: classic envelope, source = wallet, exactly one contract call to the configured vault, `deposit` or `withdraw`, expected arguments, requested amount or shares when preparing, beneficiary = wallet. Anything unknown is refused. The app re-reads it again before signing (single call, vault, function, amount or shares, beneficiary) | P, T, C, App | `stellar_xdr_guard.spec.ts`, `stellar_xdr_guard_minimums.spec.ts`, `stellar_defindex_real_xdr.spec.ts` (real provider transactions) |
| Hostile Soroban authorizations | Each entry: credentials of the wallet, root call identical to the vault call, sub-calls restricted to one transfer of the vault asset from the wallet to the vault, not above the deposit; none on withdrawal | P, T, C | `stellar_xdr_guard_minimums.spec.ts` |
| Timeout, HTTP error, network cut, unexpected response shape | Hard timeout; generic error without provider name; detail kept in server logs; API key never in the error; unreadable response fails closed | P, T, C | `stellar_defi.spec.ts` |
| Rate limiting (HTTP 429, observed on testnet) | The yield rate is cached briefly. **T and C only:** bounded retries on calls without side effects, never on submission | cache: P, T, C; retries: **T, C** | `stellar_defindex_rate_limit.spec.ts` (C) |
| Unknown result of a submission (timeout, server error) | Not treated as a refusal; the deposit stays counted until reconciled | P, T, C | `stellar_earn_net_position.spec.ts` |
| Provider state lags after an operation | Reconciliation of recorded principal against the vault position, with a grace delay | P, T, C | same |
| Provider unavailable when the user wants to withdraw | The app cannot build a withdrawal. **There is no fallback that calls the vault contract directly.** Funds remain in the vault under the user's wallet. Exposure limits never block a withdrawal | P, T, C | code reading |
| Deposits beyond the intended exposure | Per-user and global limits, required when Earn is open, counted under a database lock, including a deposit sent straight to the submission route. **P, T and C** count net deposited principal (the previous testnet backend counted deposits over a rolling window). These are backend bookkeeping safeguards, not on-chain limits. **Open item** (§ 6) | P, T, C | `stellar_earn_net_position.spec.ts` |
| Provider API key leak | Secrets manager; never returned; read only when Earn is open | P, T, C | `stellar_defi.spec.ts` |

Residual risk: the vault, its strategy and whoever can manage it are trusted, and their market and contract risk is
carried by the user. On the testnet vault used for the deliverable, investing idle deposits is a manager action. No
provider outage was staged on a deployed environment. **Open items** (§ 6).

Testnet evidence of normal operation: `tranche2-earn-testnet.md` (backend
level, local keys; it does not exercise provider failures).

### 4.7 V7: front-running on Stellar DEX swaps

A swap is a path payment (strict send) from the user's wallet to itself. Another market participant can trade on the
same books or pools between the quote and the execution. The official Stellar documentation says that transactions are
[prioritized by fee for inclusion and that the apply order is shuffled after consensus to create uncertainty for
competing transactions](https://developers.stellar.org/docs/learn/fundamentals/transactions/transaction-lifecycle).
This reduces predictability; it is **not** a protection we rely on.

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| The price moves against the user before execution, whether by chance or by a trade placed ahead | The signed transaction carries a minimum amount received (`destMin`), computed from a slippage tolerance bounded by the server. Below it the network fails the whole transaction, fee payment included | P, T, C | **Public, testnet:** [`ca8e6d7a…`](https://stellar.expert/explorer/testnet/tx/ca8e6d7adc5b694c23cfdaf848c6f9bff01f8057214e3ac7cd076bb979c4a817) failed (`op_under_dest_min`) after a second account moved the price; [`6875656e…`](https://stellar.expert/explorer/testnet/tx/6875656e348ea37f446b49fa5493bf5c958bfbaf545f31f3bfe515d6d28e208b) succeeded with a new quote. `tranche2-swaps.md`, § 3 |
| A signed transaction is held and executed much later | Short expiry; a transaction without expiry or valid too long is refused by the server and by the app | P, T, C, App | `stellar_swap_send_guard.spec.ts`, app swap tests |
| Server-side or router tampering: other destination, asset, amount, extra operation, contract route | Re-read when preparing and when submitting: one strict-send from the wallet to itself (preceded by the exact fee payment to the configured collector when a fee is due), allowed assets only, positive minimum, expiry. The app re-reads it before signing and refuses a minimum under a floor derived from the displayed estimate | P, T, C, App | `stellar_swap_send_guard.spec.ts` (20 tests), app swap tests |
| Misleading quote | The amounts that execute are those of the re-read, signed transaction; the network enforces its minimum | P, T, C | same |
| Transaction built by Stellar Broker (source = a provider channel account) | Separate guard; the user signs it. The sponsor does not add a signature to the inner transaction: it signs the **fee-bump envelope** that pays its fee, after the guard. Fees travel in a second, verified transaction. In automatic mode, a refusal before any signature falls back to the DEX | P, T, C | `stellar_swap_send_guard.spec.ts`. **Not exercised on testnet:** this engine runs on the public network only |
| The user is not told why a swap failed | A dedicated `SWAP_SLIPPAGE_EXCEEDED` answer; adjustable tolerance in the candidate app | answer: **T, C**; tolerance: candidate app | `stellar_swap_slippage.spec.ts` (C) |

Residual risk:

- The user can still receive up to the tolerance less than quoted, including because of an adversarial trade placed to
  capture that margin. Transactions are public once submitted; no private submission channel is used.
- A thin market can offer a bad price that is within the tolerance of a bad quote.
- Which swap engine production uses depends on configuration and is not asserted here.
- **Open items** (§ 6).

### 4.8 V8: Tap-to-Pay, BLE and NFC layer

The two phones exchange, by BLE advertisement or NFC, a short **payment request reference**, an amount, a currency and
role flags. No key, session token or signed transaction crosses the radio. The payer's app then fetches the request from
the API and signs a payment with the payer's wallet. Settlement: **P**, two classic payments in one atomic transaction;
**T**, one contract call (§ 4.1 to 4.3). Radio code is unchanged between App and C.

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| The radio exchange is observed | The reference is not a credential: it holds no key or session token and signs nothing. With it, an authenticated user can read the amount and state of the request and, while it is pending, the payee's public tag (added after this review; in production since 2026-11-26 according to the deployment manifests). **Open item** (§ 6) | App, P | `tapToPayPayload` tests; `stellar_service.spec.ts` ("request status by reference is readable by anyone, exposes no merchant detail, and follows expiry"; dates from before the payee tag was added) |
| The amount is altered on the radio | The app compares it with the server's request and refuses a mismatch, then checks that the prepared transaction carries that amount | App | app `stellar` tests |
| A request is replayed or reused | Server-side expiry; one settlement per request (unique index); contract nonce on testnet | P, T, C | § 4.1 |
| A debit without the payer's wallet | No payment exists without a wallet signature made in the payer's app. Local checks on the payer's side are not claimed as complete: **open item** (§ 6) | App | code reading |
| The merchant is shown a false success | The merchant screen shows success only on a status reported by the server | App | code reading (`ReceiveTapToPayScreen`) |
| Imitation or relay of the radio exchange; a nearby device presenting its own request | NFC range, a signal-strength proximity check on the BLE path, and the controls above | App | **Partially mitigated. Open item** (§ 6) |

**What is not claimed:** encryption of the local radio link, authentication of the other phone, or distance bounding.
The statement of earlier architecture documents that the BLE channel is encrypted (ECDH) is **withdrawn**, and so are
their other statements on the security of this exchange and of the signing flow: § 4.8 and § 5.1 are the only claims
made.

## 5. Other threats by component (STRIDE)

S = spoofing, T = tampering, R = repudiation, I = information disclosure, D = denial of service, E = elevation of
privilege.

### 5.1 Mobile app

| | Threat | Mitigation | Residual risk |
| --- | --- | --- | --- |
| T | A compromised server or network attacker makes the user sign something else | The app decodes the transaction with the network **fixed in its build**, checks operations and amounts, recomputes the hash it asks to sign, and refuses a fee-bump envelope (app tests) | These checks are a second line of defence against faulty or altered transactions. They do **not** make the app independent of the backend: some values it checks against come from the backend. The user does not see the raw transaction. **Open item** (§ 6) |
| S | Unlocked or stolen device | Biometric or app PIN checks on part of the sensitive actions | These are local checks, not server controls, and no claim is made that every action is covered. **Open item** |
| I | Secrets read from the device | Session tokens and device secret in the system secure storage; sessions expire | A rooted or jailbroken device is not covered |
| T | Modified or scripted app | Amount, asset and ownership rules are enforced again by the server | **No device attestation is claimed for this rail** (the server has an optional check at sign-up, off by default) |

### 5.2 API

| | Threat | Mitigation | Residual risk |
| --- | --- | --- | --- |
| E | Acting on another user's intent, request or wallet | Reads and writes filtered by user and network; Stellar routes require an authenticated Stellar-rail account and a server flag (a closed feature answers as unknown) | **Open item** (§ 6) |
| S | Payment to a technical account or to oneself | Refused; a technical account cannot be registered as a wallet | |
| T | Horizon pointing at another network; fake drivers in production | Network passphrase compared before preparing and submitting; fake Stellar and Bridge drivers refused in production | |
| T | Amount above the allowed ceiling | Configurable per-payment ceiling; an unreadable value blocks everything | Without a configured ceiling there is none |
| D | Expensive call abuse | Per-user and per-address rate limits | Address limits depend on the proxy configuration. **Open item** (§ 6) |
| I | Internal detail or provider name in an error | Generic server errors; provider detail only in logs and error tracking | |
| R | Disputed payment | Inner and envelope hashes kept; history built from the ledger | No signed server audit log |

### 5.3 Sponsor and fee-bump envelopes

The sponsor pays reserves and network fees. The current code (P, T, C) can also send a **configurable starting
XLM balance** at wallet activation; the server re-reads that transaction before co-signing and the app bounds the
amount. The sponsor is never added as a signer of a user account.

| | Threat | Mitigation | Residual risk |
| --- | --- | --- | --- |
| T | A submission route used as a free relay | A guard specific to each use (Earn, swap, trustline) before the sponsor signs; source signature checked; fee-bump input refused; fee capped per transaction | Each accepted send costs the sponsor a fee |
| E | Sponsored trustline abused | Re-read before co-signature: exactly three operations, allowed asset only | |
| D | Sponsor drained or blocked (mass sign-up, repeated sends, abandoned activations) | One-time code at sign-up, optional allow list, short life of unsigned activations, bounded attempts, monitoring rules | One sponsor is a single limited resource: if it runs out, activations, payments, swaps and Earn stop. **Open item** (§ 6) |
| I | Sponsor key leak | Secrets manager; never returned | Loss of the sponsor's XLM |

### 5.4 Apple / Google sign-in

Closed by server flags unless opened (not asserted here).

| | Threat | Mitigation |
| --- | --- | --- |
| S | Stolen or replayed identity token | Signature, issuer, audience verified; nonce required; each accepted token used once |
| S | Account reached through a recycled or relay e-mail | Identity = provider and stable provider identifier, never the e-mail; no account merging |
| E | Social account without a verified phone getting a wallet | Verified phone and PIN required, also enforced by a database constraint |
| S | Guessing the PIN behind a challenge | Single-use challenge, consumed even on a wrong PIN, bound to the device; attempt limits (**open item**, § 6) |
| S | PIN-less sign-in from an unauthorized device | Separate flag; requires an already trusted, non-revoked device and its secret. Part of the user-presence proof can only be checked in the app |

### 5.5 Soroban contract, other points

Single initialization signed by the declared administrator (deployment and initialization must happen together); the
administrator can change the fee within the fixed bounds without delay; no upgrade function, so a fix means a new
address; storage lifetime must be extended if the contract stays idle; **no completed external audit**
([audit scope](../docs/audit-scope-tap-to-pay.md); its sentence calling the hardened version "not deployed" is out of
date: that bytecode is the testnet contract named above).

## 6. Priority residual risks and open items

1. **Trust in the identity key held by the API** (§ 4.4): the real limit of the non-custodial model.
2. **Open items.** Internal review has identified weaknesses that are still open in production. They are tracked
   privately, are to be fixed before being described, and some are not addressed by the candidate. Some of them matter
   for the safety of user funds: this document must not be read as saying that only minor points remain.
3. **Deployment gap.** The Tranche 2 backend runs on testnet since 2026-11-26 and in production since 2026-11-27.
   Controls marked T, C without P were not in service in production when reviewed and have not been re-verified there. On
   the testnet deployment only public routes and part of the monitoring were observed. Controls of the candidate app are
   not claimed as being in service.
4. **Sponsor as a single resource** (§ 5.3).
5. **Contract without external audit** (§ 5.5).
6. **Trust in third parties** that build transactions or report statuses (§ 4.5 to 4.7).
7. **End-to-end tests from the app with the embedded wallet** on testnet are not part of the evidence of this revision.

## 7. Monitoring related to these vectors

| Where | What exists | Verification |
| --- | --- | --- |
| P | Scheduled health check with alert rules, among them: failed payment and activation submissions, stuck intents, wallets not ready, activation conflicts, identity token issuance, rejected Bridge webhooks, Tap contract unavailable, network mismatch, server error rate, social token anomalies, sponsor rules (some need a configured threshold) | Code and unit tests. Alert delivery not verified |
| T, C | Adds sponsored-send failures, settlement latency, wallet creation failures, yield share price and published rate sampling, Tap contract event journal, alert history | Exercised against the public testnet from a **local** instance, partly with injected data, then **partly** observed on the testnet deployment (scheduled checks, contract journal, yield sampling): `tranche2-observability.md`, § 10. Other rules not triggered there; alert delivery not verified. Not verified in production |

There is no complete central log collection and no signed audit log.

## 8. Assumptions

- Privy enforces the wallet policy it reports (not delegated, no additional signer).
- The configured yield vaults, and the way they can be managed or updated, are reviewed before Earn is opened.
- The distributed app contains the transaction inspector and refuses what it does not recognize.
- Secrets are readable only by the running API and by the people in charge of operations.
- The contract administrator key is kept outside the API.
- Sensitive features stay closed until reviewed and explicitly opened.

## 9. Evidence index (runs of 2026-11-26)

| Check | Result |
| --- | --- |
| Contract tests, commit `7dfeef7` | 33 passed, 0 failed |
| Contract rebuild, same source | wasm SHA-256 `acd620e5…7264`, equal to the deployed testnet bytecode (one machine) |
| Read-only checks on the live testnet contract | 19 of 19 (report, **public**) |
| Backend unit tests | P `eb22ba5`: 2873 passed, 4 skipped. Previous testnet `35ccce7`: 2572 passed, 4 skipped. C `8c08d40` (source tree of T): 2979 passed, 10 skipped |
| Mobile app tests, payment, swap, Earn and radio folders | `0cd5b57`: 1167 passed. `83ae2a5`: 1354 passed |
| CI of the deployed testnet commit `20a588f` | Lint, types, tests, migrations and build succeeded (private CI) |
| Testnet deployment, after this review | Public routes, signed health, 3 contract payments: observability § 10 |
| Not run by this review | Database integration tests (outside the CI above), device tests, any authenticated payment, swap or yield call on a deployed environment |

Raw excerpts: `tranche2-security-review-2026-11-26.txt`.

## 10. Corrections to the version of 2026-11-23 and to earlier public documents

| Earlier statement | Correct statement |
| --- | --- |
| A PIN is requested for actions that move money | Local checks cover part of the sensitive actions (§ 5.1) |
| Device attestation is available | Not claimed for this rail (§ 5.1) |
| App checks protect against a compromised server | Second line of defence only (§ 5.1) |
| A withdrawal is refused if a memo is required | A text memo is accepted and must be on the payment (§ 4.5) |
| The API keeps only references to identity and banking data | It also stores some banking and identity fields and the events as received (§ 4.5) |
| Earn limits use a rolling window | Net principal in P, T and C; rolling window only in the previous testnet backend `35ccce7` (§ 4.6) |
| Description of the checks on Earn transactions | Replaced by the list in § 4.6 |
| Values read from the yield provider are cached | Only the yield rate is cached (§ 4.6) |
| The sponsor only pays reserves and fees | It can also send a starting XLM balance (§ 5.3) |
| The server never signs a router transaction | The sponsor signs the fee-bump envelope that wraps it (§ 4.7) |
| The server picks the swap engine with a fallback | Depends on configuration, not asserted (§ 4.7) |
| Abnormal token issuance is monitored | Only tokens issued through the API (§ 4.4) |
| BLE exchange encrypted with ECDH, and other security properties of the proximity and signing flows (architecture and Tap-to-Pay documents) | Withdrawn (§ 4.8, § 5.1) |
| Wallet recovery scenarios are covered | Not described or tested here (§ 4.4) |
| The hardened contract is not deployed (audit scope document) | It is the testnet contract (§ 5.5) |

Where another public document of this repository differs from this one on a security statement, this one prevails.

## 11. Keeping this document up to date

Update it for every new provider, every route that prepares or submits a transaction, every new secret, every change of
the default of a sensitive feature, and every deployment that moves a control from C to P or T. A security flaw is fixed
before being described here; it is then added with the reference of its fix.
