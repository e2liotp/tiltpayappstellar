# Security checklist, Tranche 2

Revision of 2026-11-26, reviewed against [`security/threat-model.md`](../security/threat-model.md). French version:
[`security-checklist-tranche2.fr.md`](security-checklist-tranche2.fr.md).

**Signed on 2026-11-27 by Florian Warther (COO), with the reservations recorded under Sign-off.** The signature of
2026-11-23 applied to the previous version, kept in the history of this repository. This list does not replace an
external audit.

**Update of 2026-11-27.** The Tranche 2 backend was deployed to production on 2026-11-27, after this review, and later
changes followed. Rows and statements about production describe 2026-11-26 and were not re-verified. The evidence files
cited here are not published in this repository yet; they are available on request.

## How to read it

- `[x]`: verified on 2026-11-26 by the review that prepared this revision (an AI coding assistant, working for the
  team), at the code states listed in "Where", by reading the code and, where tests or public reads are named, by running
  them.
- `[ ]`: not done, not verified by this review, or still carrying an open item. **Open item** means a weakness tracked
  privately until it is fixed (publication rule, threat model § 0).
- A `[x]` says the described control exists and behaves as stated. It does not say the whole vector is closed.
- The review ran **before** the testnet deployment of 2026-11-26. "Where" was updated afterwards because the deployed
  source tree is the one of C; it does not mean the control was exercised on the server. **No box was added.**
- **Where**: **P** production backend `eb22ba5`; **T** testnet backend deployed on 2026-11-26, `20a588f` (same source
  tree as `8c08d40`; the previous testnet backend was `35ccce7`); **C** candidate (backend `8c08d40`, on testnet only;
  app `83ae2a5`, testnet build produced, no distribution claimed); **App** app code `0cd5b57`; **Contract** testnet
  contract (wasm `acd620e5…7264`). No Tap-to-Pay contract is configured in production.
- Source code, tests and file names refer to private repositories (access on request). Public evidence is marked
  **public**.

## Official attack vectors

| ID | Vector | Mitigation | Evidence | Where | Status |
| --- | --- | --- | --- | --- | --- |
| V1.1 | Replay | Per-payer strictly increasing nonce in the contract | Contract tests 33/33; **public** live simulation: consumed nonce refused (`Error(Contract, #5)`), fresh nonce accepted; 19/19 read-only checks | Contract | [x] |
| V1.2 | Replay | Idempotency key and fingerprint; one active intent per source; one active or confirmed intent per payment request (unique indexes) | Code; `stellar_service.spec.ts` in the unit runs of P, T, C | P, T, C | [x] |
| V1.3 | Replay | Payments and activations: envelope and hashes stored before broadcast; only the stored envelope is resubmitted; unknown outcomes reconciled | Code; `stellar_service.spec.ts` | P, T, C | [x] |
| V1.4 | Replay, substitution | Only a signature is accepted, checked against the stored transaction | `stellar_crypto.spec.ts` | P, T, C | [x] |
| V1.5 | Replay | All replay-related items closed | Open item | P | [ ] |
| V2.1 | Reentrancy | Host rule; nonce written before token calls | `security.rs`, 5 reentrancy tests including the control | Contract | [x] |
| V2.2 | Reentrancy | Token fixed at initialization; testnet instance uses the built-in asset contract | **Public**, read-only check | Contract | [x] |
| V2.3 | Reentrancy | Hostile token tried on the live network | Not done (local host only) | Contract | [ ] |
| V3.1 | Integer overflow | Overflow checks trap and revert; amounts `<= 0` rejected; fee 75–100 bps | Contract tests; **public** live simulations; wasm rebuilt with the same hash | Contract | [x] |
| V3.2 | Integer overflow | Integer amounts bounded to signed 64 bits; amounts sent to the yield provider bounded to safe integers | Code; `stellar_service.spec.ts` | P, T, C | [x] |
| V4.1 | Privy key | Short-lived RS256 identity tokens, fixed issuer and audience; published key set without private material | `stellar_crypto.spec.ts`; **public** key set read on both environments | P, T, C | [x] |
| V4.2 | Privy wallet binding | Wallet verified at registration (linked to the Tilt Pay identity, user-controlled, no extra signer) | `privy_identity.spec.ts` (4/4) | P, T, C | [x] |
| V4.3 | Stolen session | Identity token requires a valid session; answer not cached | Code | P | [x] |
| V4.4 | Key storage | Signing key supplied by a secrets manager (variable name found in the production manifest; value never read) | Deployment manifest | P | [x] |
| V4.5 | Key rotation | Rotation exercised and proven | Not done | all | [ ] |
| V4.6 | Key compromise | Response procedure rehearsed | Written in the threat model, never rehearsed | all | [ ] |
| V4.7 | Privy application credentials | Effect of a theft analysed | Not verified | all | [ ] |
| V4.8 | Recovery | Wallet recovery on a new device tested | Not done | all | [ ] |
| V5.1 | Bridge: forged, replayed, stale webhooks | Signature, event deduplication, stale timestamps rejected | `bridge_webhook.spec.ts` | P, T, C | [x] |
| V5.2 | Bridge: timeout, conflict | Lookup by reference, same idempotency key, no second transfer | `bridge_withdrawals.spec.ts` | P, T, C | [x] |
| V5.3 | Bridge: lost or failing events | Reconciliation, backoff, stuck events reported, staff replay | `bridge_withdrawals.spec.ts`, `bridge_webhook_replay.spec.ts` | P, T, C | [x] |
| V5.4 | Bridge: wrong instructions or payment | Unusable funding instructions refused before payment; exact payment required; ownership filtered | `bridge_withdrawals.spec.ts` | P, T, C | [x] |
| V5.5 | Bridge: remaining items | Every item tracked for this vector closed | Open item | P | [ ] |
| V5.6 | Bridge outage | Failure drill on a deployed environment | Not done | | [ ] |
| V6.1 | DeFindex: hostile transaction | Re-read before returning and at submission: one call to the configured vault, expected function, source and beneficiary | `stellar_xdr_guard.spec.ts`, `stellar_defindex_real_xdr.spec.ts` | P, T, C | [x] |
| V6.2 | DeFindex: hostile authorizations | Wallet credentials, same root call, allow-listed sub-call only | `stellar_xdr_guard_minimums.spec.ts` | P, T, C | [x] |
| V6.3 | DeFindex: errors | Timeout, generic error, provider key never in errors, fail closed on unreadable answers | `stellar_defi.spec.ts` | P, T, C | [x] |
| V6.4 | DeFindex: rate limit | Bounded retries on calls without side effects | `stellar_defindex_rate_limit.spec.ts` (11/11) | T, C | [x] |
| V6.5 | DeFindex: remaining items | Every item tracked for this vector closed | Open items | P, App | [ ] |
| V6.6 | DeFindex outage | Unavailability demonstrated on a deployed testnet | Not done; no direct-contract fallback exists | | [ ] |
| V7.1 | SDEX front-running | Signed minimum received enforced by the network | **Public** testnet failure [`ca8e6d7a…`](https://stellar.expert/explorer/testnet/tx/ca8e6d7adc5b694c23cfdaf848c6f9bff01f8057214e3ac7cd076bb979c4a817), read on Horizon | testnet network | [x] |
| V7.2 | Tampered or stale swap | Server guard at preparation and submission, short expiry, allowed assets, exact fee | `stellar_swap_send_guard.spec.ts` (20/20) | P, T, C | [x] |
| V7.3 | Tampered swap | App re-reads the transaction before signing and applies a minimum floor | App swap tests | App, C | [x] |
| V7.4 | Slippage failure | Dedicated `SWAP_SLIPPAGE_EXCEEDED` answer | `stellar_swap_slippage.spec.ts` (5/5) | T, C | [x] |
| V7.5 | SDEX: remaining items | Every item tracked for this vector closed | Open items | App | [ ] |
| V7.6 | Router path (Stellar Broker) | Exercised end to end and evidenced | Not done; public network only | | [ ] |
| V8.1 | BLE / NFC: observation | Radio carries no key, session token or signed transaction | Code; radio payload tests | App, C | [x] |
| V8.2 | BLE / NFC: altered amount | Mismatch with the server request refused | App tests (`stellar/tap`) | App, C | [x] |
| V8.3 | BLE / NFC: reused request | Server expiry; one settlement per request | Code; `stellar_service.spec.ts` | P, T, C | [x] |
| V8.4 | BLE / NFC: payer side | Every item tracked for the payer's side closed | Open item | App, C | [ ] |
| V8.5 | BLE / NFC: false success | Merchant success only from a server-reported status | Code (`ReceiveTapToPayScreen`) | App, C | [x] |
| V8.6 | BLE / NFC: imitation, relay, rogue device | Proximity layer hardened and closed | Open item | App, C | [ ] |
| V8.7 | BLE / NFC: devices | Two-device test of this revision | Not done in this revision | | [ ] |

## Cross-cutting controls

| ID | Control | Evidence | Where | Status |
| --- | --- | --- | --- | --- |
| X1 | Earn and swaps closed unless a flag opens them; closed routes answer 404; the yield provider key is not read when closed | Code; `stellar_defi.spec.ts` | P | [x] |
| X2 | Stellar routes require an authenticated Stellar-rail account; routes that prepare amounts are rate limited | Code (routes and controllers) | P | [x] |
| X3 | Server errors are generic; provider detail stays in logs and error tracking | Code (exception handler); tests | P | [x] |
| X4 | Swap slippage tolerance bounded by the server; allow-listed assets only | Code; swap tests | P, T, C | [x] |
| X5 | The configured payment ceiling also applies to yield deposits | Code (preparation and submission) | P | [x] |
| X6 | Fake Stellar and Bridge drivers refused in production; Horizon network checked before preparing and submitting | Code | P | [x] |
| X7 | Key storage and rotation proven for **all** secrets | Not done | all | [ ] |
| X8 | User-presence checks on every action that moves funds | Not claimed; open item | App | [ ] |

## Monitoring and process

| ID | Point | Evidence | Where | Status |
| --- | --- | --- | --- | --- |
| M1 | Scheduled health check with alert rules, covered by tests | Code (scheduler, rules); unit runs | P, T, C | [x] |
| M2 | Added monitoring paths of Tranche 2, covered by unit tests | Unit run of C | T, C | [x] |
| M3 | Added monitoring exercised against the public testnet | Described in `tranche2-observability.md`; **not re-run by this review** | C, local instance | [ ] |
| M4 | Monitoring verified on a deployed testnet, alert delivery included | Partial only: observability § 10. Several rules not triggered there; alert delivery not verified | T | [ ] |
| M5 | Every official vector of the threat model has at least one row above | This document | | [x] |
| M6 | Candidate deployed to testnet and re-verified there | Backend deployed on 2026-11-26; re-verified only in part (public routes, part of the monitoring). App not tested | T | [ ] |
| M7 | Swap and Earn tested from the app with the embedded wallet on testnet | Not evidenced | | [ ] |
| M8 | Internal threat model realigned with this version in the code repository | Not done | | [ ] |
| M9 | This revision of the threat model published | To be done by the owner | | [ ] |
| M10 | External audit of the Soroban contract | Not completed ([scope](audit-scope-tap-to-pay.md)) | Contract | [ ] |

## Runs behind this revision (2026-11-26)

| Run | Result |
| --- | --- |
| Contract tests, `7dfeef7` | 33 passed |
| Contract rebuild | wasm SHA-256 equal to the deployed testnet bytecode |
| Read-only testnet checks | 19/19 (**public** report) |
| Backend unit tests | P 2873 passed, 4 skipped; previous testnet `35ccce7` 2572 passed, 4 skipped; C 2979 passed, 10 skipped |
| CI of the deployed testnet commit `20a588f` | Lint, types, tests, migrations and build succeeded (private CI) |
| Testnet deployment, after this review | Observability § 10; it does not tick any box |
| App tests (payment, swap, Earn, radio folders) | `0cd5b57` 1167 passed; `83ae2a5` 1354 passed |
| Not run by this review | Database integration tests, device tests |

Excerpts: `tranche2-security-review-2026-11-26.txt`.

## Sign-off

Filled in by the person who reviewed this list.

| Field | Value |
| --- | --- |
| Name | Florian Warther |
| Role | COO |
| Date | 2026-11-27 |
| Code states covered (commits) | backend `20a588f`, app `83ae2a5`, contract `3b8057c` |
| Reservations | 24 rows open. State of 2026-11-26, before the production deployment of 2026-11-27. No external audit. |
| Signature | Florian Warther, 2026-11-27 (signed copy kept by the team) |
