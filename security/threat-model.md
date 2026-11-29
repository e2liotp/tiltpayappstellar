# Threat model: Tilt Pay Stellar rail

Revision of 2026-11-28 (Tranche 2). It replaces the version of 2026-11-26. A French version with the same content is in
[`threat-model.fr.md`](threat-model.fr.md); if the two differ, this one prevails. The
[checklist](../docs/security-checklist-tranche2.md) published in this repository matches this revision and was signed on
2026-11-29 with reservations.

**What this revision is based on.** The backend in production since 2026-11-28 (`92c6a75`, running image read on the
hosting side), the mobile app build 148 (`5d39d27`), and later app revisions (`d33a535`) shipped in builds 149 (testnet) and 150, submitted to TestFlight on 2026-11-28. On build 149, Tap-to-Pay was tried on two phones on testnet that day; **the other app changes are not claimed as verified here**. Statements added or changed on 2026-11-28
were checked on that day. Others are carried over from the review of 2026-11-26; the backend tests that support them
ran again on 2026-11-28 on the production source tree, but their code was not all read again. A third party was added
after the first review for the address lookup of the bank account form; it is not covered here. The evidence files
cited below are not published in this repository; they are available on request.

## 0. How to read this document

- It is **not** a security attestation. It does not replace an external audit, and no external audit of the Soroban
  contract has been completed.
- **The source code is private.** File names, test names and commit hashes are given for a reviewer who has access
  (on request to the Tilt Pay team). What can be checked from outside is marked **public** in the evidence columns.
- **Publication rule.** Open weaknesses are listed in § 6 as threat, effect and state. **Exploitation detail is
  deliberately withheld** while they are open. Where a vector or a control has one, its status says **open item**.
- This revision was prepared with an AI coding assistant working for the team.
- Operating parameters (ceilings, rate limits, thresholds, hosting) are intentionally left out.

### Code states

| Tag | State | Commit | Deployed |
| --- | --- | --- | --- |
| **P** | Production backend (Stellar public network) | backend `92c6a75` | Yes, since 2026-11-28; running image checked on both sites, public health checks answered |
| **T** | Testnet backend | backend `4da30b6` (same source tree as `92c6a75`) | Yes, since 2026-11-28; running image checked |
| **App** | Mobile app, build 148 | mobile app `5d39d27` | Submitted to TestFlight and used on a device on 2026-11-27. Which build each user runs was not verified |
| **Contract** | Soroban Tap-to-Pay contract, **testnet only** | source `3b8057c`, extra tests `7dfeef7`, wasm `acd620e5…7264` | On testnet. **No contract is configured in production** |

"Where" columns below use P, T, App and Contract. A control of the app is claimed for build 148 only.

## 1. Official attack vectors: summary

| # | Vector | Section | Status |
| --- | --- | --- | --- |
| V1 | Replay attacks, nonce validation | § 4.1 | Mitigated for the movement of funds; open item |
| V2 | Reentrancy | § 4.2 | Mitigated on the testnet contract (platform rule, tested) |
| V3 | Integer overflow | § 4.3 | Mitigated; residual risk stated |
| V4 | Privy key compromise scenarios | § 4.4 | Partially mitigated: structural trust; key rotation exercised on testnet, compromise response only in part; open item |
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
Privy, DeFindex, the swap router and Bridge (see the note at the top for a third party added later). Tilt Pay does not hold the users' wallet keys; § 4.4 states the limit of that
sentence.

## 4. Official attack vectors

### 4.1 V1: replay attacks and nonce validation

Production has **no Tap-to-Pay contract configured** (public configuration, read again on 2026-11-28): a production Tap
payment settles as two classic payments (merchant, fee) in one atomic transaction. The contract nonce applies to the
testnet contract only.

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| A settled contract payment is submitted again | Per-payer nonce, strictly increasing, in persistent storage, bounded to ledger time plus 24 h; payer authorization bound to the call arguments; a failed payment does not consume the nonce | Contract | 33 of 33 contract tests. **Public, live testnet:** the nonce of settled payment [`58889f7a…`](https://stellar.expert/explorer/testnet/tx/58889f7a5b2fbdda5a1bbe65ed43ce5226d7d972cefda24aa48a53a627630550) is refused with `Error(Contract, #5)` while a fresh nonce is accepted (simulation) |
| The same payment is requested twice (double tap, retry) | Mandatory idempotency key with a fingerprint of the request (conflict if reused with other parameters); one active intent per source account; for a payment request, **one signed intent** at a time (being submitted, unknown or confirmed), enforced by unique database indexes. Preparing a payment does not by itself reserve a request | P, T | `stellar_service.spec.ts` ("replays the same instruction without preparing another transaction", "rejects changed amounts under the same key", "reserves a source sequence across concurrent requests"), `stellar_request_squatting.spec.ts` |
| A signed payment or activation envelope is sent to the network again | Stellar account sequence numbers and time bounds; the exact envelope and hashes are stored **before** broadcasting; only that envelope is resubmitted; an unknown outcome stays unknown until reconciled | P, T | `stellar_service.spec.ts` ("persists the exact signed envelope and hashes before broadcasting", "only one concurrent submit broadcasts and confirmed retries are idempotent", "timeouts remain unknown and block another payment until reconciliation") |
| The client substitutes another transaction at submission | The client sends only a signature; the API checks that it signs the hash of the **stored** transaction | P, T | `stellar_crypto.spec.ts` ("rejects another signer, a wrong network and a modified persisted hash") |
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

On 2026-11-28 the same attack was tried **on the live testnet** (protocol 30) with a hostile token and new instances of
the same bytecode: 53 of 53 checks passed, every callback into the running instance was refused. **Public**, two of the
36 transactions (a swallowed refusal, then a payment that fails): [`923fc134…`](https://stellar.expert/explorer/testnet/tx/923fc1345f5bae5ba33f8536c67e15d82d168ec609c310ad83c6e5d6ccce0071), [`6fcbec27…`](https://stellar.expert/explorer/testnet/tx/6fcbec27abf0cf63e1ca8a81fcd1d19379215cbd364a1ec2bf8073d851476fe5).

Residual risk: the contract has no guard of its own, so protection rests on the platform rule. Third-party contracts
(yield vaults, router) are not covered by these tests.

### 4.3 V3: integer overflow

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| A huge amount wraps the fee computation | Release build with overflow checks: the product traps and the whole transaction is reverted, nonce included | Contract | Tests at `i128::MAX` and at both sides of the exact boundary. **Public, live simulation:** overflowing amounts trap in the deployed wasm |
| Zero or negative amount, excessive fee | Amounts `<= 0` rejected; fee bounded to 75–100 basis points at initialization and at each change | Contract | Contract tests |
| Amount overflow or rounding error in the backend | Amounts are decimal strings with at most 7 decimals, computed as integers (`BigInt`) and bounded to Stellar's signed 64-bit range; amounts passed to the yield provider are refused beyond the safe integer range | P, T | `stellar_service.spec.ts` ("preserves one stroop, int64 maximum, and exact Tap fees", "rejects float syntax, excess precision, zero payments, negatives and int64 overflow") |

Residual risk: the contract reports a generic VM trap rather than a typed error, and its safety depends on the build
setting (no explicit checked multiplication). Very small amounts round the fee down to zero. Some values read from
third-party APIs arrive as JSON numbers.

### 4.4 V4: Privy key compromise scenarios

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| **4a.** Theft of the key that signs the identity tokens Privy trusts. Its holder could open signing sessions for any user | Key outside the code, read from a secrets manager; short-lived RS256 tokens with fixed issuer and audience; rotation by key identifier, previous keys kept as public keys only; the published key set holds no private material; the API alerts when it issues an unusual number of tokens to one user | P, T | `stellar_crypto.spec.ts` ("issues a five-minute RS256 JWT and publishes only public keys…", "rejects private material in previous JWKS"). **Public, live:** `/.well-known/privy-jwks.json` of the testnet API returns only public RSA fields (checked on both environments on 2026-11-26, and again on testnet after the deployment, reading) |
| **4b.** Theft of the application credentials the API uses to call Privy | Kept server side; the app receives public identifiers only. According to the provider documentation (read on 2026-11-28, nothing tried), the credentials alone cannot sign with, export or change the owner of a wallet owned by the user alone | P, T | Public configuration endpoint; analysis `v4-7-privy-app-credentials.md`. It does **not** conclude that such a theft is harmless: **open item** (§ 6) |
| **4c.** A stolen Tilt Pay session is used to obtain an identity token | A valid session is required; the answer is not cached | P, T | Code reading |
| **4d.** A user binds someone else's wallet | The API looks the Privy user up by a Tilt Pay identifier and requires a Privy Stellar wallet linked to it, not delegated, not imported, signable by the user, without additional signer, not archived, with a matching address. No address declared by the app is trusted. These checks are not claimed to cover every way another party could control a wallet: **open item** (§ 6) | P, T | `privy_identity.spec.ts` (4 tests) |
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
- No hardware protection of the key is claimed. Key rotation was exercised on testnet (2026-11-28 to 29), a payment being signed after a new sign-in under the new key; retiring the old key was not re-checked from the app. A
  local drill with throwaway keys (28 of 28, the verifier was not the provider) showed that a removed key stays accepted
  while a verifier still caches the old key set; the provider cache duration was not measured.
- The wallet check runs when the wallet is registered.
- **Open item** (§ 6).

### 4.5 V5: Bridge API failure modes

P and T run the same Bridge code. Whether the feature is open in each environment is not asserted.

| Failure mode | Behaviour | Evidence |
| --- | --- | --- |
| Forged webhook | RSA signature over timestamp and raw body, with a key specific to the endpoint; refused otherwise | `bridge_webhook.spec.ts` |
| Replayed or duplicated webhook | Stored by event identifier; duplicates are flagged and not applied again | same |
| Stale timestamp | Rejected with a client error so that the provider retries with a fresh one | same |
| Lost webhook | Scheduled reconciliation of deposits and withdrawals; the app can ask for a refresh of the history | `bridge_withdrawals.spec.ts` |
| Out-of-order delivery, concurrent workers | Applied in sequence order; events are leased with row locks; a withdrawal state only moves forward | `bridge_webhook.spec.ts`, `bridge_withdrawals.spec.ts` |
| An event that keeps failing | Backoff, reported as stuck, manual replay by authorized staff | `bridge_webhook_replay.spec.ts` |
| Event content | Transfer and customer events only trigger a new read at the provider. Deposit activity is applied from the signed event, and a deposit is marked as received on-chain only once the matching payment is seen on Stellar | code reading, `bridge_webhook.spec.ts` |
| Timeout or conflict on a creation (effect unknown) | Hard timeout covering the whole answer; a cut or unreadable body stays an unknown outcome; the transfer is searched by reference; the same idempotency key is reused, so no second transfer is created | `bridge_withdrawals.spec.ts` ("a timeout after the provider acted finds the transfer instead of creating another"), `bridge_adapter_deadline.spec.ts` |
| Rate limit, server error, outage, rejected credentials | Typed errors; clients receive a generic message for server-side failures; no redirect is followed, so the API key does not travel to another host. No alternative provider | `bridge_adapter.spec.ts` |
| Unknown transfer state | Raised as an error; the withdrawal is left untouched | `bridge_withdrawals.spec.ts` |
| Unusable funding instructions (other network or currency, memo that cannot be sent, other amount, other source) | The withdrawal fails **before** the user pays. A text memo asked by the provider is **accepted** and must be on the payment | same |
| Payment that does not match the withdrawal | Only an exact payment (address, amount, asset, memo), from the user's wallet, before expiry, once, can fund it | same |
| Withdrawal to another user's bank account | Bank account and withdrawal filtered by owner; idempotency key required | same |
| Data at rest | The API stores provider references, **and also** the account holder name, bank name, last four characters, deposit instructions and the webhook events as received. A daily redaction of events processed more than 90 days ago was switched on in production on 2026-11-28 (nothing was old enough on testnet; first run observed in production on 2026-11-29, nothing old enough either) | code reading, `bridge_webhook_retention.spec.ts` |

Residual risk: Bridge is trusted for the funding address and deposit statuses; fiat operations stop while Bridge is
down; a database compromise would expose the stored banking and identity fields; a first failure drill ran on testnet on 2026-11-28 (provider calls refused cleanly, reads served); withdrawal creation and webhooks were not drilled against a
deployed environment. A local failure demonstration with the real adapters passed (154 of 154 checks, on the previous
production source `107a0a0`). **Open item** (§ 6).

### 4.6 V6: DeFindex API failure modes

DeFindex builds the deposit or withdrawal transaction, the user signs it in the app, and the API submits it to Stellar
inside a fee-bump envelope paid by the sponsor. The feature is closed unless a server flag opens it.

| Failure mode | Behaviour | Where | Evidence |
| --- | --- | --- | --- |
| Compromised or faulty provider returns another contract, function, beneficiary, amount or extra operation | The server re-reads the transaction before returning it **and** at submission: classic envelope, source = wallet, exactly one contract call to the configured vault, `deposit` or `withdraw`, expected arguments, requested amount or shares when preparing, beneficiary = wallet. Anything unknown is refused. The app re-reads it again before signing (single call, vault, function, amount or shares, beneficiary) | P, T, App | `stellar_xdr_guard.spec.ts`, `stellar_xdr_guard_minimums.spec.ts`, `stellar_defindex_real_xdr.spec.ts` (real provider transactions) |
| Hostile Soroban authorizations | Each entry: credentials of the wallet, root call identical to the vault call, sub-calls restricted to one transfer of the vault asset from the wallet to the vault, not above the deposit; none on withdrawal | P, T | `stellar_xdr_guard_minimums.spec.ts` |
| Timeout, HTTP error, network cut, unexpected response shape | Hard timeout; generic error without provider name; detail kept in server logs; API key never in the error; unreadable response fails closed | P, T | `stellar_defi.spec.ts` |
| Rate limiting (HTTP 429, observed on testnet) | The yield rate is cached briefly. Bounded retries on calls without side effects, never on submission | P, T | `stellar_defindex_rate_limit.spec.ts` |
| Unknown result of a submission (timeout, server error) | Not treated as a refusal; the deposit stays counted until reconciled | P, T | `stellar_earn_net_position.spec.ts` |
| Provider state lags after an operation | Reconciliation of recorded principal against the vault position, with a grace delay | P, T | same |
| Provider unavailable when the user wants to withdraw | The app cannot build a withdrawal. **There is no fallback that calls the vault contract directly.** Funds remain in the vault under the user's wallet. Exposure limits never block a withdrawal | P, T | code reading |
| Deposits beyond the intended exposure | Per-user and global limits, required when Earn is open, counted under a database lock, including a deposit sent straight to the submission route. The limits apply to net deposited principal, and the exposure alert is computed on it too. These are backend bookkeeping safeguards, not on-chain limits | P, T | `stellar_earn_net_position.spec.ts` |
| A signed Earn envelope is sent again | The inner transaction hash is kept: a deposit or withdrawal is counted once. This applies to records created since the rule | P, T | `stellar_earn_replay.spec.ts` |
| A withdrawal or deposit built with a minimum that is too low | When preparing and when sending, a withdrawal minimum must be at least the value of the shares sold at the share price just read, minus the requested tolerance, minus a small drift margin; an unreadable price closes the operation (the funds stay in the vault). A deposit is checked against the same tolerance. Verified with transactions built by the testnet provider (14 of 14 sends, local backend) and by one withdrawal from the app on the public network (2026-11-28, development build); the price comes from the same provider | P, T | `stellar_earn_withdraw.spec.ts`, `stellar_xdr_guard.spec.ts`, `testnet-monitoring-2026-11-28.md` § 5.2 |
| Repeated position reads exhausting the provider quota, or a misleading gain | Short cache never served right after an operation, own rate limit; the accrued gain is shown as unknown when it cannot be computed reliably | P, T | `stellar_earn_position_cache.spec.ts` |
| Provider API key leak | Secrets manager; never returned; read only when Earn is open | P, T | `stellar_defi.spec.ts` |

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
| The price moves against the user before execution, whether by chance or by a trade placed ahead | The signed transaction carries a minimum amount received (`destMin`), computed from a slippage tolerance bounded by the server. Below it the network fails the whole transaction, fee payment included | P, T | **Public, testnet:** [`ca8e6d7a…`](https://stellar.expert/explorer/testnet/tx/ca8e6d7adc5b694c23cfdaf848c6f9bff01f8057214e3ac7cd076bb979c4a817) failed (`op_under_dest_min`) after a second account moved the price; [`6875656e…`](https://stellar.expert/explorer/testnet/tx/6875656e348ea37f446b49fa5493bf5c958bfbaf545f31f3bfe515d6d28e208b) succeeded with a new quote. `tranche2-swaps.md`, § 3 |
| A signed transaction is held and executed much later | Short expiry; a transaction without expiry or valid too long is refused by the server and by the app | P, T, App | `stellar_swap_send_guard.spec.ts`, app swap tests |
| Server-side or router tampering: other destination, asset, amount, extra operation, contract route | Re-read when preparing and when submitting: one strict-send from the wallet to itself (preceded by the exact fee payment to the configured collector when a fee is due), allowed assets only, positive minimum, expiry. The app re-reads it before signing and refuses a minimum under a floor derived from the displayed estimate | P, T, App | `stellar_swap_send_guard.spec.ts` (20 tests), app swap tests |
| Misleading quote | The amounts that execute are those of the re-read, signed transaction; the network enforces its minimum | P, T | same |
| Transaction built by Stellar Broker (source = a provider channel account) | Separate guard; the user signs it. The sponsor does not add a signature to the inner transaction: it signs the **fee-bump envelope** that pays its fee, after the guard. Fees travel in a second, verified transaction. In automatic mode, a refusal before any signature falls back to the DEX | P, T | `stellar_swap_send_guard.spec.ts`. **Not exercised on testnet:** this engine runs on the public network only |
| The user is not told why a swap failed | A dedicated `SWAP_SLIPPAGE_EXCEEDED` answer; adjustable tolerance in the app | answer: P, T; tolerance: App | `stellar_swap_slippage.spec.ts` |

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
**T**, one contract call (§ 4.1 to 4.3). The app described here is build 148; a later change is in builds 149 and 150 and is not described. On build 149, two phones completed three testnet payments on 2026-11-28, each matched by the backend; the radio link used was not recorded. A later decision of the team removes the warning and the app-side amount limit shown without verified NFC contact; that change is not in a submitted build.

| Scenario | Mitigation | Where | Evidence |
| --- | --- | --- | --- |
| The radio exchange is observed | The reference is not a credential: it holds no key or session token and signs nothing. With it, an authenticated user can read the amount and state of the request and, while it is pending, the payee's public tag. Reading it, or preparing a payment on it, does not reserve the request. **Open item** (§ 6) | App, P | `tapToPayPayload` tests; `stellar_service.spec.ts`, `stellar_request_squatting.spec.ts` |
| The payer is debited without seeing what is paid | The app reads the amount and the payee from the server, displays them, and asks for biometrics or the PIN before any debit | App, P | app `SendTapToPayScreen.test.tsx` (run on 2026-11-28); no two-device test of this revision |
| The amount is altered on the radio | The app compares it with the server's request and refuses a mismatch, then checks that the prepared transaction carries that amount | App | app `stellar` tests |
| A request is replayed or reused | Server-side expiry; one settlement per request (unique index); contract nonce on testnet | P, T | § 4.1 |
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
| S | A simulated one-time code driver in production | Refused at startup in production | |
| I | Internal API documentation exposed | Closed in production (answers as unknown; checked 2026-11-28) | |
| T | Amount above the allowed ceiling | Configurable per-payment ceiling; an unreadable value blocks everything | Without a configured ceiling there is none |
| D | Expensive call abuse | Per-user and per-address rate limits | Address limits depend on the proxy configuration. **Open item** (§ 6) |
| I | Internal detail or provider name in an error | Generic server errors; provider detail only in logs and error tracking | |
| R | Disputed payment | Inner and envelope hashes kept; history built from the ledger | No signed server audit log |
| I | Personal data kept in the request journal | Masking of secrets, identity and banking fields, sensitive routes excluded, error codes kept for alerting (`redact_payload.spec.ts`) | Masking works on a list of fields. **Open item** (§ 6) |

### 5.3 Sponsor and fee-bump envelopes

The sponsor pays reserves and network fees. The current code (P, T) can also send a **configurable starting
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
| S | Guessing the PIN behind a challenge | Single-use challenge, consumed even on a wrong PIN, bound to the device; attempts are reserved atomically in the database, so parallel requests do not add tries, including on PIN change (`pin_cooldown.spec.ts`); **open item**, § 6 |
| S | PIN-less sign-in from an unauthorized device | Separate flag; requires an already trusted, non-revoked device and its secret. Part of the user-presence proof can only be checked in the app |

### 5.5 Soroban contract, other points

Single initialization signed by the declared administrator (deployment and initialization must happen together); the
administrator can change the fee within the fixed bounds without delay; no upgrade function, so a fix means a new
address; storage lifetime must be extended if the contract stays idle; **no completed external audit**
([audit scope](../docs/audit-scope-tap-to-pay.md); its sentence calling the hardened version "not deployed" is out of
date: that bytecode is the testnet contract named above).

## 6. Priority residual risks and open items

1. **Trust in the identity key held by the API** (§ 4.4): the real limit of the non-custodial model.
2. **Open items** (table below). Some of them matter for the safety of user funds: this document must not be read as
   saying that only minor points remain.
3. **Deployment gap.** The backend corrections of 2026-11-28 are in production. App changes merged after build 148 are in builds 149 and 150; only Tap-to-Pay was tried again on two phones (build 149), and the others are not claimed. On testnet, the monitoring was verified in part (§ 7); app swaps on testnet cover one pair only; a two-device
   Tap-to-Pay test was made on build 149.
4. **Sponsor as a single resource** (§ 5.3).
5. **Contract without external audit** (§ 5.5).
6. **Trust in third parties** that build transactions or report statuses (§ 4.5 to 4.7).
7. **End-to-end tests from the app with the embedded wallet** on testnet cover one yield deposit and withdrawal
   (2026-11-27, development build), swaps on one pair (2026-11-28) and Tap-to-Pay between two phones
   (2026-11-28, build 149); not every function.
8. **Earn withdrawal guard on the public network**: observed on one withdrawal only.

### 6.1 Open weaknesses

Threat, effect and state on 2026-11-28. Exploitation detail is withheld.

| # | Open weakness | Effect | State and planned mitigation |
| --- | --- | --- | --- |
| O1 | User presence is not enforced on every action that moves funds, and the server does not verify it | Someone holding an unlocked device may be able to move funds | Open. Biometrics apply where enabled; in builds 149 and 150 the app PIN covers only Tap-to-Pay, refunds and terminal exit; biometrics else PIN on every money action is restored in the app source, not built. Server-side step-up not built |
| O2 | The app relies on the backend for some values it signs, including the payee | A compromised backend could redirect a payment | Reduced: sponsor and fee collector fixed in the latest app revision (builds 149 and 150). Payee still provided by the server |
| O3 | Local radio exchange can be imitated or relayed | A payer may be shown another party's request | Partly reduced; not excluded. A warning and an app-side limit present in builds 149 and 150 are removed by a later team decision (not built yet). Payee and amount are shown before confirmation |
| O4 | Device binding is not enforced for every session | A stolen session is easier to reuse | Open. Enforcement needs a client migration |
| O5 | A third party may temporarily delay a payment request | Availability of one payment, no movement of funds | Reduced; open |
| O6 | Data minimisation is incomplete: retention of provider events and request records, field-based masking, directory information visible between accounts | Wider exposure if an account or the database is compromised | Partly reduced (rate limit, wider masking, daily redaction switched on). Retention and minimisation to be completed |
| O7 | Hardening of internal service authentication is not complete | Weaker integrity guarantee between internal services | Reduced (identical replays refused); remaining step needs the calling service |
| O8 | Wallet ownership rules are not all enforced (§ 4.4) | A wallet could be controlled in a way not detected | Observation only; refusal to be decided after tests with real wallets |
| O9 | Alert rules were not exercised in production (an external health probe runs every 30 minutes since 2026-11-28) | A failure covered by a rule could go unnoticed longer than expected | External probe in place; production exercise of the rules to be done |
| O10 | Not all findings of the internal infrastructure review were verified again | Unknown residual risk on hosting | To be re-verified |
| O11 | Amount ceilings were raised to very high values on 2026-11-28, by decision of the team | A fault, a compromise or a rogue nearby device is no longer bounded by a low amount | Accepted by the team. Server ceilings remain in place; payee and amount are shown before confirmation |

## 7. Monitoring related to these vectors

| Where | What exists | Verification |
| --- | --- | --- |
| P, T | Scheduled health check with alert rules for: failed submissions, stuck intents, settlement latency, wallet creation failures and activation conflicts, identity token issuance, sponsor, swap quotes and router, yield provider, rate and share price, fiat flows and webhooks, Tap contract events, scheduled tasks and scheduler stop, network mismatch, server errors, social sign-in anomalies. Some rules need a configured threshold. Alerts that outsiders could trigger by themselves are counted per origin or separated, so noise does not hide a failure. Signed health endpoint, standalone health page, alert history | Code and unit tests. On the **testnet deployment** (2026-11-28) many rules were triggered and resolved, among them wallet creation failure, yield comparison on real samples and external contract payments (`testnet-monitoring-2026-11-28.md`). **Not proven there:** the transaction failure rate and the matching of a contract event with a backend payment (both shown on a local instance). Reception of alert e-mails was confirmed by the team on 2026-11-28 (statement, no capture). Five payments from the app were confirmed on testnet the same day (`testnet-payments-2026-11-28.md`). Rules were not exercised in production |

There is no complete central log collection and no signed audit log.

## 8. Assumptions

- Privy enforces the wallet policy it reports (not delegated, no additional signer).
- The configured yield vaults, and the way they can be managed or updated, are reviewed before Earn is opened.
- The distributed app contains the transaction inspector and refuses what it does not recognize.
- Secrets are readable only by the running API and by the people in charge of operations.
- The contract administrator key is kept outside the API.
- Sensitive features stay closed until reviewed and explicitly opened.

## 9. Evidence index

| Check | Date | Result |
| --- | --- | --- |
| Backend unit and integration tests, production source tree | 11-28 | 3161 unit passed, 10 skipped; 999 integration passed, 3 skipped |
| Mobile app tests, build 148 source `5d39d27` | 11-28 | 3985 passed |
| Mobile app tests, source of builds 149 and 150 (`d33a535` and its build number change) | 11-28 | 4186 passed |
| Contract tests, commit `7dfeef7`; rebuild equal to the deployed testnet bytecode | 11-26 | 33 passed |
| Read-only checks on the live testnet contract | 11-26 | 19 of 19 (report, **public**) |
| Hostile token on the live testnet | 11-28 | 53 of 53 (transactions **public**) |
| Monitoring on the testnet deployment | 11-28 | Partial, see § 7 |
| Yield withdrawal guard, testnet provider, local backend; one public network withdrawal | 11-28 | 14 of 14 sends confirmed; 1 of 1 |
| Identity key rotation, local, throwaway keys | 11-28 | 28 of 28; testnet exercise in part, see next rows |
| Provider outages on the deployed testnet (Bridge, DeFindex) | 11-28 | Generic errors, reads still served, recovery; wallet-dependent paths not exercised |
| Identity key rotation and compromise on the deployed testnet | 11-28 to 29 | Rotation: payment signed after sign-in under the new key, original restored; old key retirement not re-checked from the app. Compromise **partial**: stolen key refused |
| Provider outage, local, source `107a0a0` | 11-28 | 154 of 154; deployed exercise: see next rows |
| Not run | | Two-device tests, external audit, production monitoring exercise |

## 10. Corrections to the version of 2026-11-23 and to earlier public documents

| Earlier statement | Correct statement |
| --- | --- |
| A PIN is requested for actions that move money | Local checks cover part of the sensitive actions (§ 5.1) |
| Device attestation is available | Not claimed for this rail (§ 5.1) |
| App checks protect against a compromised server | Second line of defence only (§ 5.1) |
| A withdrawal is refused if a memo is required | A text memo is accepted and must be on the payment (§ 4.5) |
| The API keeps only references to identity and banking data | It also stores some banking and identity fields and the events as received (§ 4.5) |
| Earn limits use a rolling window | Net principal (§ 4.6) |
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
the default of a sensitive feature, and every deployment or app build that changes where a control is in service. An open flaw is listed in § 6.1
without exploitation detail; once fixed, it moves to the relevant section with the reference of its fix.
