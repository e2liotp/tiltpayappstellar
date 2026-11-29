# Security checklist, Tranche 2

Revision of 2026-11-28, **signed on 2026-11-29 with reservations**, reviewed against [`security/threat-model.md`](../security/threat-model.md). French
version: [`security-checklist-tranche2.fr.md`](security-checklist-tranche2.fr.md).

The signature of 2026-11-27 applies to an earlier version, kept in the history of the public repository. This list does
not replace an external audit. The evidence files cited here are not published in this repository; they are available on
request.

## How to read it

- `[x]`: verified by a review made by an AI coding assistant working for the team, on 2026-11-26 or 2026-11-28, by
  reading the code and, where tests or public reads are named, by running them. The backend tests named ran again on
  2026-11-28 on the production source tree. Rows whose evidence is code reading or a manifest only (V4.3, V4.4, V8.5, X2,
  X3, X5) were read again on 2026-11-28.
- `[ ]`: not done, not proven, or still carrying an open item. **Open item** means a weakness tracked privately until it
  is fixed (publication rule, threat model § 0).
- V8.7 rests instead on a run on two phones by a team member, read on the testnet chain and in the backend database.
- V4.8 and M6 rest on a statement of Florian Warther, without capture.
- A `[x]` says the described control exists and behaves as stated. It does not say the whole vector is closed.
- **Where**: **P** production backend `909f684`; **T** testnet backend `dfac843` (same source tree); **App** mobile app
  build 148, `5d39d27`; **Contract** testnet contract (wasm `acd620e5…7264`). No Tap-to-Pay contract is configured in
  production.
- Source code, tests and file names refer to private repositories (access on request). Public evidence is marked
  **public**.

## Official attack vectors

| ID | Vector | Mitigation | Evidence | Where | Status |
| --- | --- | --- | --- | --- | --- |
| V1.1 | Replay | Per-payer strictly increasing nonce in the contract | Contract tests 33/33; **public** live simulation: consumed nonce refused (`Error(Contract, #5)`), fresh nonce accepted; 19/19 read-only checks | Contract | [x] |
| V1.2 | Replay | Idempotency key and fingerprint; one active intent per source; one signed intent (submitting, unknown or confirmed) per payment request (unique indexes) | Code; `stellar_service.spec.ts`, `stellar_request_squatting.spec.ts`; run of 2026-11-28 | P, T | [x] |
| V1.3 | Replay | Payments and activations: envelope and hashes stored before broadcast; only the stored envelope is resubmitted; unknown outcomes reconciled | Code; `stellar_service.spec.ts` | P, T | [x] |
| V1.4 | Replay, substitution | Only a signature is accepted, checked against the stored transaction | `stellar_crypto.spec.ts` | P, T | [x] |
| V1.5 | Replay | All replay-related items closed | Open item | P | [ ] |
| V2.1 | Reentrancy | Host rule; nonce written before token calls | `security.rs`, 5 reentrancy tests including the control | Contract | [x] |
| V2.2 | Reentrancy | Token fixed at initialization; testnet instance uses the built-in asset contract | **Public**, read-only check | Contract | [x] |
| V2.3 | Reentrancy | Hostile token tried on the live network | Hostile token and new instances of the same bytecode on the live testnet, 2026-11-28: 53 of 53 checks, every callback into the running instance refused. **Public**: [`923fc134…`](https://stellar.expert/explorer/testnet/tx/923fc1345f5bae5ba33f8536c67e15d82d168ec609c310ad83c6e5d6ccce0071), [`6fcbec27…`](https://stellar.expert/explorer/testnet/tx/6fcbec27abf0cf63e1ca8a81fcd1d19379215cbd364a1ec2bf8073d851476fe5) (note `v2-3-reentrancy-testnet.md`). Public network not used | testnet network | [x] |
| V3.1 | Integer overflow | Overflow checks trap and revert; amounts `<= 0` rejected; fee 75–100 bps | Contract tests; **public** live simulations; wasm rebuilt with the same hash | Contract | [x] |
| V3.2 | Integer overflow | Integer amounts bounded to signed 64 bits; amounts sent to the yield provider bounded to safe integers | Code; `stellar_service.spec.ts` | P, T | [x] |
| V4.1 | Privy key | Short-lived RS256 identity tokens, fixed issuer and audience; published key set without private material | `stellar_crypto.spec.ts`; **public** key set read on both environments | P, T | [x] |
| V4.2 | Privy wallet binding | Wallet verified at registration (linked to the Tilt Pay identity, user-controlled, no extra signer) | `privy_identity.spec.ts` (4/4) | P, T | [x] |
| V4.3 | Stolen session | Identity token requires a valid session; answer not cached | Code, read again on 2026-11-28 | P | [x] |
| V4.4 | Key storage | Signing key supplied by a secrets manager (variable name found in the production manifest; value never read) | Deployment manifest, read again on 2026-11-28 | P | [x] |
| V4.5 | Key rotation | Rotation exercised and proven | Identity key rotated on the deployed testnet with a throwaway key, 2026-11-28 to 29: a payment signed after a new sign-in under the new key, then original key restored (`testnet-identity-rotation-2026-11-29.md`). Retirement of the old key not re-checked from the app (`testnet-drills-2026-11-28.md` § 2) | T | [x] |
| V4.6 | Key compromise | Response procedure rehearsed | Rehearsed in part on the deployed testnet, 2026-11-28: rail closed, sessions revoked, key replaced, stolen key refused against the published set. **Not done:** provider cache, provider sessions, ledger review, user notice (`testnet-drills-2026-11-28.md` § 3) | T | [ ] |
| V4.7 | Privy application credentials | Effect of a theft analysed | Analysis from provider documentation and code, 2026-11-28; dashboard settings not read, nothing tried; open item | all | [ ] |
| V4.8 | Recovery | Wallet recovery on a new device tested | Tried by Florian Warther and working (statement of 2026-11-28, no capture; environment not recorded; `declarations-2026-11-28.md`) | all | [x] |
| V5.1 | Bridge: forged, replayed, stale webhooks | Signature, event deduplication, stale timestamps rejected | `bridge_webhook.spec.ts` | P, T | [x] |
| V5.2 | Bridge: timeout, conflict | Lookup by reference, same idempotency key, no second transfer | `bridge_withdrawals.spec.ts` | P, T | [x] |
| V5.3 | Bridge: lost or failing events | Reconciliation, backoff, stuck events reported, staff replay | `bridge_withdrawals.spec.ts`, `bridge_webhook_replay.spec.ts` | P, T | [x] |
| V5.4 | Bridge: wrong instructions or payment | Unusable funding instructions refused before payment; exact payment required; ownership filtered | `bridge_withdrawals.spec.ts` | P, T | [x] |
| V5.5 | Bridge: remaining items | Every item tracked for this vector closed | Open. Redaction of old provider events ran in production on 2026-11-29, nothing old enough yet (`prod-bridge-redaction-2026-11-29.md`). Remaining: data minimisation; withdrawal creation and webhooks not drilled on a deployed environment | P | [ ] |
| V5.6 | Bridge outage | Failure drill on a deployed environment | Provider made unreachable, then unanswering, on the deployed testnet, 2026-11-28: 503 and 504 with generic messages, stored data still served, recovery. Withdrawal creation not exercised there; local demonstration 154 of 154 (`testnet-drills-2026-11-28.md` § 1) | T | [x] |
| V6.1 | DeFindex: hostile transaction | Re-read before returning and at submission: one call to the configured vault, expected function, source and beneficiary | `stellar_xdr_guard.spec.ts`, `stellar_defindex_real_xdr.spec.ts` | P, T | [x] |
| V6.2 | DeFindex: hostile authorizations | Wallet credentials, same root call, allow-listed sub-call only | `stellar_xdr_guard_minimums.spec.ts` | P, T | [x] |
| V6.3 | DeFindex: errors | Timeout, generic error, provider key never in errors, fail closed on unreadable answers | `stellar_defi.spec.ts` | P, T | [x] |
| V6.4 | DeFindex: rate limit | Bounded retries on calls without side effects | `stellar_defindex_rate_limit.spec.ts` (11/11) | P, T | [x] |
| V6.5 | DeFindex: remaining items | Every item tracked for this vector closed | Tracked items corrected in production and in app build 149; Earn ledger reconciled on production on 2026-11-28 (0 positions, no error) (`prod-reconcile-earn-2026-11-28.md`). Older app builds lack the app checks | P, App | [x] |
| V6.6 | DeFindex outage | Unavailability demonstrated on a deployed testnet | Provider made unreachable, then unanswering, on the deployed testnet, 2026-11-28: rate answers 502, sample keeps the price, alert opened and notified, recovery. Position and withdrawal preparation not exercised there; no direct-contract fallback exists (`testnet-drills-2026-11-28.md` § 1) | T | [x] |
| V7.1 | SDEX front-running | Signed minimum received enforced by the network | **Public** testnet failure [`ca8e6d7a…`](https://stellar.expert/explorer/testnet/tx/ca8e6d7adc5b694c23cfdaf848c6f9bff01f8057214e3ac7cd076bb979c4a817), read on Horizon | testnet network | [x] |
| V7.2 | Tampered or stale swap | Server guard at preparation and submission, short expiry, allowed assets, exact fee | `stellar_swap_send_guard.spec.ts` (20/20) | P, T | [x] |
| V7.3 | Tampered swap | App re-reads the transaction before signing and applies a minimum floor | App swap tests | App | [x] |
| V7.4 | Slippage failure | Dedicated `SWAP_SLIPPAGE_EXCEEDED` answer | `stellar_swap_slippage.spec.ts` (5/5) | P, T | [x] |
| V7.5 | SDEX: remaining items | Every item tracked for this vector closed | App swap tests and `stellar_swap_slippage.spec.ts`, re-run on 2026-11-28; distribution of the app build not asserted; app-wide items stay under X8 | P `909f684`, App `5d39d27` | [x] |
| V7.6 | Router path (Stellar Broker) | Exercised end to end and evidenced | **Public**: three swaps from the app (build 148) on the public network, 2026-11-27, [`f5fcbc57…`](https://stellar.expert/explorer/public/tx/f5fcbc57597b6af08e8ccc8f8c33ad9f1c847cbb4f9f3e34bf6ea95b64bb97e7), [`5f339dcc…`](https://stellar.expert/explorer/public/tx/5f339dcc121115cc60e05aaa909aba68ec44a8ce9a2e709e751822bd13795df4), [`50911229…`](https://stellar.expert/explorer/public/tx/50911229e9f3a0ce7e2427b446b14811e70bcec53a110d2f63ff723e5dd7f43b), read on Horizon on 2026-11-28. Not on testnet (engine runs on the public network only) | public network | [x] |
| V8.1 | BLE / NFC: observation | Radio carries no key, session token or signed transaction | Code; radio payload tests | App | [x] |
| V8.2 | BLE / NFC: altered amount | Mismatch with the server request refused | App tests (`stellar/tap`) | App | [x] |
| V8.3 | BLE / NFC: reused request | Server expiry; one settlement per request | Code; `stellar_service.spec.ts` | P, T | [x] |
| V8.4 | BLE / NFC: payer side | Every item tracked for the payer's side closed | Open item. Tap-to-Pay was run on build 149 on 2026-11-28. A later decision of the team removes the warning and the app-side amount limit shown without verified NFC contact; that change is not in a submitted build | App | [ ] |
| V8.5 | BLE / NFC: false success | Merchant success only from a server-reported status | Code (`ReceiveTapToPayScreen`, build 148 source), read again on 2026-11-28 | App | [x] |
| V8.6 | BLE / NFC: imitation, relay, rogue device | Proximity layer hardened and closed | Open item; imitation or relay of the radio exchange is not excluded. A later decision of the team removes the warning and the app-side amount limit; the per-payment limit is now the server one (raised on 2026-11-28) | App | [ ] |
| V8.7 | BLE / NFC: devices | Two-device test of this revision | Two phones on testnet build 149, 2026-11-28: three payments confirmed and matched, one unpaid request with no signature (`testnet-tap-to-pay-2026-11-28.md`). Radio link (NFC or Bluetooth) not recorded | | [x] |
| V8.8 | BLE / NFC: payer consent | The payer sees the amount and the payee read from the server, then confirms with biometrics or PIN before any debit | App `SendTapToPayScreen.test.tsx`, run on 2026-11-28 on build 148 source. No two-device test (V8.7) | App `5d39d27`, P `909f684` | [x] |

## Cross-cutting controls

| ID | Control | Evidence | Where | Status |
| --- | --- | --- | --- | --- |
| X1 | Earn and swaps closed unless a flag opens them; closed routes answer 404; the yield provider key is not read when closed | Code; `stellar_defi.spec.ts` | P | [x] |
| X2 | Stellar routes require an authenticated Stellar-rail account; routes that prepare amounts are rate limited | Code (routes and controllers), read again on 2026-11-28. Public by design: configuration and public key set. Wallet and migration routes also serve an account of the earlier rail while it migrates | P | [x] |
| X3 | Server errors are generic; provider detail stays in logs and error tracking | Code (exception handler); tests; read again on 2026-11-28 | P | [x] |
| X4 | Swap slippage tolerance bounded by the server; allow-listed assets only | Code; swap tests | P, T | [x] |
| X5 | The configured payment ceiling also applies to yield deposits | Code (preparation, and the transaction guard at submission), read again on 2026-11-28 | P | [x] |
| X6 | Fake Stellar and Bridge drivers refused in production; Horizon network checked before preparing and submitting | Code | P | [x] |
| X7 | Key storage and rotation proven for **all** secrets | Not done. Not named by a Tranche 2 criterion (team's reading); only one identity key rotated, on testnet (V4.5) | all | [ ] |
| X8 | User-presence checks on every action that moves funds | Open item. Biometrics, else the app PIN, on every inventoried money action is restored in the app source (4146 tests passed locally); not in a submitted build; no server-side check | App | [ ] |

## Monitoring and process

| ID | Point | Evidence | Where | Status |
| --- | --- | --- | --- | --- |
| M1 | Scheduled health check with alert rules, covered by tests | Code (scheduler, rules); unit runs | P, T | [x] |
| M2 | Added monitoring paths of Tranche 2, covered by unit tests | Unit run of 2026-11-28 on the production source tree | P, T | [x] |
| M3 | Added monitoring exercised against the public testnet | Local instance of the deployed testnet source, real testnet transactions, 2026-11-28 (`testnet-monitoring-2026-11-28.md` § 5.1) | local instance | [x] |
| M4 | Monitoring verified on a deployed testnet, alert delivery included | Partial: many rules triggered on the testnet deployment on 2026-11-28; e-mail reception confirmed by Florian Warther on 2026-11-28 (statement, no capture attached). Contract events matched to three app payments there (`testnet-tap-to-pay-2026-11-28.md`). Transaction failure rate rule not proven there (`testnet-monitoring-2026-11-28.md` §§ 2 to 6) | T | [ ] |
| M5 | Every official vector of the threat model has at least one row above | This document | | [x] |
| M6 | Candidate deployed to testnet and re-verified there | Backend on testnet from the same source tree as production; app testnet build 149 tested by Florian Warther on 2026-11-28 (statement, `declarations-2026-11-28.md`; payments, swaps and Tap-to-Pay evidenced separately). Changes made after build 149 are not built | T | [x] |
| M7 | Swap and Earn tested from the app with the embedded wallet on testnet | One yield deposit and withdrawal from the app on testnet, 2026-11-27 (development build); three swaps from the app on testnet, USDC and XLM in both directions, 2026-11-28 (`testnet-app-swaps-2026-11-28.md`). EURC not exercised | T | [x] |
| M8 | Internal threat model realigned with this version in the code repository | Realigned on 2026-11-28 in the private code repository (commit `9d18540`, merged into the main branch). Later publication edits of the same day are not copied there |  | [x] |
| M9 | This revision of the threat model published | Published on 2026-11-28 ([commit `4ff123c`](https://github.com/e2liotp/tiltpayappstellar/commit/4ff123c)) | public repository | [x] |
| M10 | External audit of the Soroban contract | Not completed. Planned with the Tranche 3 audit (architecture, security process) ([scope](audit-scope-tap-to-pay.md)) | Contract | [ ] |

## Runs behind this revision

| Run | Date | Result |
| --- | --- | --- |
| Backend unit and integration tests, production source tree | 11-28 | 3161 unit passed, 10 skipped; 999 integration passed, 3 skipped |
| App tests, build 148 source `5d39d27` | 11-28 | 3985 passed |
| App tests, release revision `0b4e487` (no build, ticks no box) | 11-28 | 4166 passed |
| Hostile token on the live testnet | 11-28 | 53 of 53 |
| Monitoring on the testnet deployment and a local instance | 11-28 | Partial on the deployment (M4) |
| Key rotation drill and provider outage demonstration, local | 11-28 | 28 of 28; 154 of 154 |
| Outage, rotation and compromise exercises on the deployed testnet | 11-28 to 29 | Outages (V5.6, V6.6) and rotation (V4.5) done; compromise partial (V4.6) |
| Contract tests `7dfeef7`, rebuild, 19 read-only testnet checks | 11-26 | 33 passed; same bytecode; 19 of 19 |
| Tap-to-Pay between two phones, testnet build 149 | 11-28 | 3 payments confirmed and matched (V8.7) |
| Not run | | External audit |

## Sign-off

Filled in by the person who reviewed this list.

| Field | Value |
| --- | --- |
| Name | Florian Warther |
| Role | COO |
| Date | 2026-11-29 |
| Code states covered (commits) | backend `909f684`, app `5d39d27` (V8.7: build 149, `d33a535`), contract `3b8057c` |
| Reservations | 10 rows open, two of them outside Tranche 2 in the team's reading (X7, M10). No external audit. |
| Signature | Signed on the PDF version of this list (not published here) |
