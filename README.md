# Tilt Pay — POC (Stellar Testnet)

Proof of concept d'une app de paiement mobile ("Tilt Pay") sur le réseau **Stellar Testnet**, construit pour accompagner une demande de grant. Web app mobile-first (React + Vite), sans backend applicatif : tout passe directement par les briques officielles de l'écosystème Stellar.

## Briques Stellar utilisées

Le grant demandant explicitement de s'appuyer sur les outils de l'écosystème Stellar, voici ce qui est réellement branché (pas de simulation) :

| Brique | Usage dans ce POC |
|---|---|
| **Soroban** (smart contracts) | `contracts/tiltpay-token` : un contrat Rust SEP-41 (fungible token) écrit à la main, compilé en wasm et **déployé sur Testnet**. Le "USDC" de l'app est ce contrat — balances, transferts et mint passent par des invocations de contrat (Soroban RPC), pas par des paiements Horizon classiques. |
| **`stellar-cli`** | Utilisé pour compiler (`stellar contract build`), déployer (`stellar contract deploy`), initialiser/miner (`stellar contract invoke`) et générer les bindings TypeScript (`stellar contract bindings typescript`) du contrat. |
| **`@stellar/stellar-sdk`** | SDK client (v16) : génération de wallets, paiements XLM classiques via Horizon, appels au contrat Soroban via `contract.Client`/`AssembledTransaction`, décodage d'événements RPC. |
| **Stellar Wallets Kit** ([stellarwalletskit.dev](https://stellarwalletskit.dev/)) | `src/lib/walletsKit.ts` : permet de connecter un wallet **Freighter** ou **xBull** existant en alternative au flow "numéro de téléphone" — utile pour tester avec un wallet testnet déjà en main. Fun fact : c'est la même lib qu'utilise [lab.stellar.org](https://lab.stellar.org/). |
| **Stellar Laboratory** ([lab.stellar.org](https://lab.stellar.org/)) | Utilisé pendant le dev pour inspecter les transactions/XDR du contrat déployé (le lien est directement fourni par `stellar contract deploy`, ex: `lab.stellar.org/r/testnet/contract/CAEB...`). Outil de debug, pas une dépendance de l'app. |
| **Friendbot / Horizon Testnet** | Financement initial en XLM des nouveaux wallets, paiements XLM classiques, historique des transactions XLM. |

**Scaffold Stellar** : le générateur de projet complet (`stellar scaffold init`) n'a pas été utilisé pour ne pas casser le frontend React/Vite déjà en place, mais l'esprit de l'outil — contrat Rust versionné + bindings TypeScript générés automatiquement via `stellar contract bindings typescript` — est bien celui suivi ici (voir `src/contracts/tiltpay-usdc/`, généré puis importé tel quel dans l'app).

## Fonctionnalités

- **Connexion / création de compte par numéro de téléphone** (aucun mot de passe). Le code OTP est simulé et affiché à l'écran (aucun vrai SMS envoyé).
- **Alternative** : connexion directe à un wallet existant (Freighter/xBull) via Stellar Wallets Kit, sans passer par le téléphone.
- Création automatique d'un compte Stellar (paire de clés), financement en XLM via Friendbot, mint initial de 250 USDC via le contrat Soroban.
- Écran "Ton wallet est prêt" (inspiré des captures fournies), avec sauvegarde optionnelle de la clé secrète.
- Tableau de bord : solde total, actifs XLM/USDC, bouton "Ajouter" (faucet de test via le contrat), activité récente.
- **Envoi** de XLM (Horizon classique) ou USDC (contrat Soroban) vers une adresse Stellar (`G...`), écran de revue, lien Stellar Expert.
- **Réception** : adresse + QR code, valable pour les deux actifs.
- Historique des transactions, fusionnant paiements Horizon (XLM) et événements de contrat Soroban (USDC).
- Profil (export clé secrète pour les wallets custodiaux, déconnexion, reset démo).

## Le contrat Soroban (`contracts/tiltpay-token`)

Contrat Rust utilisant `soroban-sdk`, implémentant l'interface SEP-41 (token fongible) : `initialize`, `mint` (admin uniquement — c'est notre faucet de démo), `transfer`, `transfer_from`, `approve`/`allowance`, `burn`/`burn_from`, `balance`, `decimals`/`name`/`symbol`. 5 tests unitaires (`contracts/tiltpay-token/src/test.rs`) couvrent mint, transfer, solde insuffisant, approve/transfer_from et les métadonnées.

Déployé sur Testnet : `CAEBMZXXVRVA6HDA2WMZY7UCJSUS4AORXYCTHIOEUGUES2NNHFWP2YV5` (admin = l'émetteur de démo ci-dessous).

Pour rebuild/redéployer :
```bash
cd contracts/tiltpay-token
cargo test                                            # tests unitaires (host local)
cargo build --target wasm32v1-none --release          # build wasm
stellar contract deploy \
  --wasm ../../target/wasm32v1-none/release/tiltpay_token.wasm \
  --source tiltpay-issuer --network testnet --alias tiltpay-usdc
stellar contract bindings typescript \
  --contract-id tiltpay-usdc --network testnet \
  --output-dir ../../src/contracts/tiltpay-usdc --overwrite
```

Note toolchain : nécessite Rust 1.84+ et la cible `wasm32v1-none` (`rustup target add wasm32v1-none`) — la cible `wasm32-unknown-unknown` classique n'est plus supportée par l'environnement Soroban avec les compilateurs Rust récents.

## Choix techniques importants

- **Stack** : React + TypeScript + Vite, `@stellar/stellar-sdk` v16, `react-router-dom`, `qrcode.react`, `@creit.tech/stellar-wallets-kit`. Web app mobile-first plutôt que React Native, pour un POC rapide à partager (lien navigateur) — voir `.claude/launch.json` pour lancer le serveur de dev.
- **Émetteur/admin de démo** : le contrat est administré par un compte testnet dédié (voir `src/lib/config.ts`), financé une fois via Friendbot, dont la clé secrète est volontairement embarquée côté client — acceptable uniquement parce qu'il s'agit d'un compte testnet sans aucune valeur réelle et que l'app n'a pas de backend. Ne jamais reproduire ça avec une clé admin mainnet.
- **Deux modes de wallet** : (1) custodial "par téléphone" — clé secrète générée et stockée en `localStorage` (`src/lib/storage.ts`), signature locale ; (2) externe via Stellar Wallets Kit — la clé ne quitte jamais Freighter/xBull, l'app ne fait que demander une signature. Les deux implémentent la même interface `Signer` (`src/lib/signer.ts`), donc `sendPayment`/`transferUsdc` ne savent pas à qui elles parlent.
- **OTP simulé** : le code à 6 chiffres est généré côté client et affiché directement dans une bannière — remplaçable par un vrai provider SMS sans changer le reste du flux (voir `src/screens/OtpVerify.tsx`).
- **Fenêtre d'activité Soroban** : `getEvents` sur le RPC public testnet retourne silencieusement 0 résultat si la plage demandée dépasse ~10-11k ledgers (constaté empiriquement, alors que la rétention annoncée est ~7 jours) — `lib/sorobanUsdc.ts` reste volontairement sous cette limite (9000 ledgers, ~12h) pour l'historique récent.

## Lancer le projet

```bash
npm install
npm run dev
```

Puis ouvrir l'URL affichée (idéalement dans un viewport mobile — le layout est contraint à 430px de large).

## Structure

```
contracts/tiltpay-token/   # Contrat Soroban (Rust) : le token USDC de démo
src/
  contracts/tiltpay-usdc/  # Bindings TypeScript générés par stellar-cli pour le contrat
  lib/                     # config, Horizon/XLM (stellar.ts), contrat Soroban (sorobanUsdc.ts),
                            # Signer unifié (signer.ts), Wallets Kit (walletsKit.ts), storage.ts
  context/                 # WalletContext : session téléphone OU wallet externe, soldes
  screens/                 # Welcome, PhoneEntry, OtpVerify, WalletReady, Home, Send, Receive, Activity, Settings
  components/              # MobileFrame, BottomNav, Toast
```

## Limites connues (POC)

- Pas de vrai envoi de SMS (OTP affiché à l'écran).
- Wallet "par téléphone" : clé privée en `localStorage`, sans chiffrement — ne pas utiliser avec de vrais fonds. Le wallet externe (Freighter/xBull) n'a pas ce problème.
- Le contrat USDC est notre propre déploiement de démo, pas un token USDC "officiel" — le mint via "Ajouter" ne fonctionne qu'avec notre contrat.
- Pas de gestion multi-device pour le wallet téléphone : il est lié au navigateur/appareil où il a été créé (stocké en local, par numéro de téléphone).
- Je n'ai pas pu tester visuellement le flow "Connecter un wallet existant" dans un vrai navigateur avec l'extension Freighter/xBull installée (limite de l'environnement de dev utilisé pour ce POC) — la logique de signature a été validée par les tests du contrat et par des transactions réelles sur testnet avec le wallet custodial, mais pas ce chemin de connexion spécifique.
