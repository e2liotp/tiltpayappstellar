# Modèle de menaces : rail Stellar de Tilt Pay

Révision du 2026-11-28 (tranche 2). Elle remplace la version du 2026-11-26. Traduction de
[`threat-model.md`](threat-model.md) ; en cas d'écart, la version anglaise prévaut. La
[checklist](../docs/security-checklist-tranche2.fr.md) publiée dans ce dépôt correspond à cette révision et a été signée le 2026-11-29 avec réserves.

**Sur quoi repose cette révision.** Le backend en production depuis le 2026-11-28 (`92c6a75`, image exécutée relevée
côté hébergement), le build 148 de l'application mobile (`5d39d27`), et des révisions plus récentes de l'application (`d33a535`), livrées dans les builds 149 (testnet) et 150, envoyés à TestFlight le 2026-11-28. Sur le build 149, le Tap-to-Pay a été essayé le jour même sur deux téléphones sur testnet ; **les autres modifications de l'app ne sont pas revendiquées comme vérifiées ici**. Les affirmations ajoutées ou modifiées le 2026-11-28 ont été vérifiées ce jour-là. Les autres sont reprises de la
relecture du 2026-11-26 ; les tests backend qui les appuient ont été rejoués le 2026-11-28 sur le source de production,
mais leur code n'a pas été entièrement relu. Un tiers a été ajouté après la première relecture pour la recherche
d'adresse du formulaire de compte bancaire ; il n'est pas couvert ici. Les fichiers de preuves cités plus bas ne sont pas
publiés dans ce dépôt ; ils sont disponibles sur demande.

## 0. Comment lire ce document

- Ce n'est **pas** une attestation de sécurité. Il ne remplace pas un audit externe, et aucun audit externe du contrat
  Soroban n'est achevé.
- **Le code source est privé.** Les noms de fichiers, de tests et les hashes de commits sont donnés à un relecteur qui y
  a accès (sur demande à l'équipe Tilt Pay). Ce qui est vérifiable de l'extérieur est marqué **public**.
- **Règle de publication.** Les faiblesses ouvertes sont listées au § 6 : menace, effet et état. **Le détail
  d'exploitation est volontairement retiré** tant qu'elles sont ouvertes. Quand un vecteur ou un contrôle en a une, son
  état porte la mention **point ouvert**.
- Cette révision a été préparée avec un assistant de code par IA travaillant pour l'équipe.
- Les paramètres d'exploitation (plafonds, limites de débit, seuils, hébergement) sont volontairement absents.

### États du code

| Repère | État | Commit | Déployé |
| --- | --- | --- | --- |
| **P** | Backend de production (réseau public Stellar) | backend `92c6a75` | Oui depuis le 2026-11-28 ; image exécutée vérifiée sur les deux sites, contrôles de santé publics répondus |
| **T** | Backend testnet | backend `4da30b6` (même arbre source que `92c6a75`) | Oui depuis le 2026-11-28 ; image exécutée vérifiée |
| **App** | Application mobile, build 148 | application `5d39d27` | Soumis à TestFlight et utilisé sur un appareil le 2026-11-27. Le build utilisé par chaque personne n'a pas été vérifié |
| **Contrat** | Contrat Soroban Tap-to-Pay, **testnet seulement** | source `3b8057c`, tests ajoutés `7dfeef7`, wasm `acd620e5…7264` | Sur testnet. **Aucun contrat n'est configuré en production** |

La colonne « Où » utilise P, T, App et Contrat. Un contrôle de l'application n'est revendiqué que pour le build 148.

## 1. Vecteurs officiels : synthèse

| # | Vecteur | Section | État |
| --- | --- | --- | --- |
| V1 | Rejeu, validation du nonce | § 4.1 | Traité pour le mouvement des fonds ; point ouvert |
| V2 | Réentrance | § 4.2 | Traité sur le contrat testnet (règle de la plateforme, testée) |
| V3 | Débordement d'entier | § 4.3 | Traité ; risque résiduel indiqué |
| V4 | Compromission de clé Privy | § 4.4 | Partiel : confiance structurelle ; rotation exercée sur testnet, réponse à une compromission en partie seulement ; point ouvert |
| V5 | Pannes de l'API Bridge | § 4.5 | Traité pour l'intégrité des mouvements d'argent ; risques de disponibilité et de données ; point ouvert |
| V6 | Pannes de l'API DeFindex | § 4.6 | Partiel ; aucun secours si le fournisseur est en panne ; points ouverts |
| V7 | Front-running sur les échanges SDEX | § 4.7 | Perte bornée par le minimum reçu signé ; exposition jusqu'à la tolérance ; points ouverts |
| V8 | Couche Tap-to-Pay BLE / NFC | § 4.8 | Partiel ; points ouverts |

## 2. Périmètre

Dans le périmètre : l'application mobile sur le rail Stellar ; l'API pour les parties Stellar, Bridge et connexion Apple /
Google ; les wallets Stellar intégrés de **Privy** ; le compte **sponsor** (réserves et frais réseau payés pour
l'utilisateur, enveloppes *fee bump*) ; le contrat Soroban **Tap-to-Pay** ; le rendement **Earn** par des coffres
**DeFindex** ; les échanges par le marché de Stellar (SDEX) et par le routeur tiers **Stellar Broker** ; les lignes de
confiance sponsorisées ; les comptes virtuels et retraits via **Bridge** ; l'échange BLE / NFC entre deux téléphones.

Hors périmètre : le rail précédent et la migration depuis celui-ci, la plateforme B2B et le SDK, l'hébergement et
l'exploitation, la sécurité interne de Privy, Bridge, DeFindex, Stellar Broker et du réseau Stellar.

## 3. Actifs et frontières de confiance

| Actif | Où il vit | Effet d'une compromission |
| --- | --- | --- |
| USDC des utilisateurs | Comptes Stellar (wallets intégrés Privy) | Perte directe pour l'utilisateur |
| Parts Earn | Coffre DeFindex, au nom du wallet de l'utilisateur | Perte si le coffre ou sa stratégie est touché |
| Clé qui atteste l'identité des utilisateurs auprès de Privy | Gestionnaire de secrets, mémoire de l'API | Sessions de signature ouvertes au nom d'un utilisateur (§ 4.4) |
| Clé du sponsor | Gestionnaire de secrets, mémoire de l'API | Perte du XLM du sponsor ; signature d'enveloppes de frais ; aucun pouvoir de signature sur les comptes des utilisateurs |
| Clé administrateur du contrat | Hors de l'API | Modification des frais, dans les bornes du contrat |
| Comptes collecteurs | L'API ne connaît que leurs adresses | L'API ne peut pas dépenser les frais perçus |
| Identifiants des fournisseurs | Gestionnaire de secrets | Appels en notre nom, quota épuisé, accès aux données du fournisseur |
| Clé de vérification des webhooks Bridge | Configuration de l'API | Intégrité des événements de dépôt et de retrait |
| Sessions, PIN, secrets d'appareil | Appareil, base de l'API (hachés) | Prise de contrôle du compte, donc usage du wallet |
| Intentions de paiement et enveloppes signées | Base de l'API | Double envoi si l'idempotence casse |
| Données personnelles et bancaires | Base de l'API, Bridge | Fuite de données (§ 4.5) |
| Disponibilité des paiements, échanges, Earn, Tap-to-Pay | API, sponsor, Horizon, Soroban RPC | Utilisateurs bloqués |

```
                 (1) TLS + session Tilt Pay
  App mobile  ─────────────────────────────►  API Tilt Pay  ──(4)──►  Stellar (Horizon, Soroban RPC)
   │   │   ▲                                   │  │  │  │
   │   │   └──(9) BLE / NFC ── autre appareil  │  │  │  └──(5)──►  DeFindex (transaction construite par un tiers)
   │   └─(3) SDK Privy : signature d'un hash   │  │  └─────(6)──►  routeur d'échange (devis, transaction tierce)
   │                                           │  └────────(2)──►  Privy (API serveur ; Privy lit nos clés publiques)
   └─(8) jeton d'identité Apple / Google ─────►└───────────(7)◄─►  Bridge (API + webhooks signés)
```

| # | Frontière | Ce qui n'est pas digne de confiance |
| --- | --- | --- |
| 1 | App vers API | Tout ce que l'app envoie : montants, adresses, signatures, en-têtes |
| 2 | API vers Privy | Les réponses de Privy **sont** crues pour l'identité du wallet ; Privy croit les jetons d'identité signés par l'API |
| 3 | App vers Privy | L'app fait signer un hash qu'elle a recalculé à partir de la transaction décodée |
| 4 | API vers Stellar | Données publiques ; le réseau visé est revérifié |
| 5 | API vers DeFindex | **La transaction rendue par DeFindex est traitée comme hostile** jusqu'à relecture |
| 6 | API vers routeur | Un devis est informatif ; une transaction du routeur est relue comme hostile |
| 7 | API vers Bridge | Webhooks acceptés seulement signés ; instructions de financement relues ; Bridge est cru pour l'adresse de financement |
| 8 | App, Apple / Google, API | Jeton d'identité vérifié par le serveur (émetteur, audience, nonce, usage unique) |
| 9 | Téléphone à téléphone | Le lien radio local n'est **pas** un canal d'authentification |

L'app n'appelle que l'API, sauf pour la signature dans le SDK Privy et la connexion Apple / Google. L'API appelle
Stellar, Privy, DeFindex, le routeur et Bridge (voir la note de tête pour un tiers ajouté depuis). Tilt Pay ne détient pas les clés des wallets des utilisateurs ; le § 4.4 donne
la limite de cette phrase.

## 4. Vecteurs d'attaque officiels

### 4.1 V1 : rejeu et validation du nonce

La production n'a **aucun contrat Tap-to-Pay configuré** (configuration publique, relue le 2026-11-28) : un paiement
Tap en production se règle par deux paiements classiques (commerçant, frais) dans une transaction atomique. Le nonce du
contrat ne s'applique qu'au contrat testnet.

| Scénario | Parade | Où | Preuve |
| --- | --- | --- | --- |
| Un paiement réglé par le contrat est renvoyé | Nonce par payeur strictement croissant, en stockage persistant, borné à l'horloge du ledger plus 24 h ; autorisation du payeur liée aux arguments ; un paiement en échec ne consomme pas le nonce | Contrat | 33 tests sur 33. **Public, testnet :** le nonce du paiement réglé [`58889f7a…`](https://stellar.expert/explorer/testnet/tx/58889f7a5b2fbdda5a1bbe65ed43ce5226d7d972cefda24aa48a53a627630550) est refusé en `Error(Contract, #5)` alors qu'un nonce neuf est accepté (simulation) |
| Le même paiement est demandé deux fois (double appui, nouvel essai) | Clé d'idempotence obligatoire avec empreinte de la demande (conflit si réutilisée autrement) ; une intention active par compte source ; pour une demande de paiement, **une seule intention signée** à la fois (en cours d'envoi, inconnue ou confirmée), imposée par des index uniques en base. Préparer un paiement ne réserve pas à lui seul la demande | P, T | `stellar_service.spec.ts` (« replays the same instruction without preparing another transaction », « rejects changed amounts under the same key », « reserves a source sequence across concurrent requests »), `stellar_request_squatting.spec.ts` |
| Une enveloppe signée de paiement ou d'activation est renvoyée au réseau | Numéros de séquence Stellar et bornes de temps ; enveloppe et hashes enregistrés **avant** la diffusion ; seule cette enveloppe est renvoyée ; un résultat inconnu reste inconnu jusqu'à réconciliation | P, T | `stellar_service.spec.ts` (« persists the exact signed envelope and hashes before broadcasting », « only one concurrent submit broadcasts and confirmed retries are idempotent », « timeouts remain unknown and block another payment until reconciliation ») |
| Le client substitue une autre transaction à l'envoi | Le client n'envoie qu'une signature ; l'API vérifie qu'elle signe le hash de la transaction **stockée** | P, T | `stellar_crypto.spec.ts` (« rejects another signer, a wrong network and a modified persisted hash ») |
| Rejeu d'un webhook ou d'un jeton de connexion sociale | Voir § 4.5 et § 5.4 | P | Voir ces sections |

Risque résiduel :

- Le nonce protège un appel signé, pas une intention d'achat : deux paiements construits avec deux nonces et tous deux
  signés s'exécutent. L'empêcher relève de l'application (unicité par demande ci-dessus).
- Le nonce vient de l'horloge du serveur ; il est sûr tant qu'une seule intention est active par payeur.
- Les nonces sont propres à chaque instance du contrat. L'expiration du stockage n'a été testée que sur l'hôte local.
- **Point ouvert** (§ 6).

Détail des tests du contrat : `security-evidence-tranche2.md`, § 5.

### 4.2 V2 : réentrance

| Scénario | Parade | Où | Preuve |
| --- | --- | --- | --- |
| Un contrat de jeton rappelle `pay`, `set_fee_bps` ou les lectures pendant un transfert | L'hôte Soroban refuse tout appel vers un contrat déjà dans la pile ; le nonce est écrit avant tout appel au jeton | Contrat | `security.rs` : jeton hostile rappelant directement et via un relais, tout est refusé ; le témoin sur une instance hors pile réussit |
| Un compte-contrat payeur rappelle `pay` depuis son contrôle d'autorisation | Même règle de la plateforme | Contrat | `payer_account_contract_cannot_reenter_during_check_auth` |
| Le jeton est remplacé par un jeton hostile | Adresse fixée à l'initialisation ; aucune fonction ne la change ni ne met le code à jour | Contrat | **Public, lecture seule :** l'instance testnet pointe vers le contrat d'actif Stellar intégré de l'USDC testnet |

Le 2026-11-28, la même attaque a été essayée **sur le testnet** (protocole 30) avec un jeton hostile et de nouvelles
instances du même bytecode : 53 contrôles sur 53 réussis, tous les rappels vers l'instance en cours ont été refusés.
**Public**, deux des 36 transactions (un refus absorbé, puis un paiement qui échoue) : [`923fc134…`](https://stellar.expert/explorer/testnet/tx/923fc1345f5bae5ba33f8536c67e15d82d168ec609c310ad83c6e5d6ccce0071), [`6fcbec27…`](https://stellar.expert/explorer/testnet/tx/6fcbec27abf0cf63e1ca8a81fcd1d19379215cbd364a1ec2bf8073d851476fe5).

Risque résiduel : le contrat n'a pas de garde propre, la protection repose sur la règle de la plateforme. Les contrats
tiers (coffres, routeur) ne sont pas couverts par ces tests.

### 4.3 V3 : débordement d'entier

| Scénario | Parade | Où | Preuve |
| --- | --- | --- | --- |
| Un montant énorme fait boucler le calcul des frais | Build avec contrôle de débordement : le produit provoque un arrêt et toute la transaction est annulée, nonce compris | Contrat | Tests à `i128::MAX` et de part et d'autre de la borne exacte. **Public, simulation :** les montants débordants arrêtent le wasm déployé |
| Montant nul ou négatif, frais excessifs | Montants `<= 0` refusés ; frais bornés à 75–100 points de base à l'initialisation et à chaque modification | Contrat | Tests du contrat |
| Débordement ou erreur d'arrondi côté backend | Montants en chaînes décimales à 7 décimales au plus, calculés en entiers (`BigInt`) et bornés à l'entier signé 64 bits de Stellar ; un montant transmis au fournisseur de rendement au-delà de l'entier sûr est refusé | P, T | `stellar_service.spec.ts` (« preserves one stroop, int64 maximum, and exact Tap fees », « rejects float syntax, excess precision, zero payments, negatives and int64 overflow ») |

Risque résiduel : le contrat rend un arrêt générique et non une erreur typée, et sa sûreté dépend de l'option de
compilation (pas de multiplication contrôlée explicite). Sur de très petits montants, les frais s'arrondissent à zéro.
Certaines valeurs d'API tierces arrivent en nombres JSON.

### 4.4 V4 : scénarios de compromission de clé Privy

| Scénario | Parade | Où | Preuve |
| --- | --- | --- | --- |
| **4a.** Vol de la clé qui signe les jetons d'identité que Privy croit. Son détenteur pourrait ouvrir des sessions de signature pour n'importe quel utilisateur | Clé hors du code, lue dans un gestionnaire de secrets ; jetons RS256 de courte durée, émetteur et audience fixés ; rotation par identifiant de clé, anciennes clés conservées en public seulement ; l'ensemble publié ne contient aucun matériel privé ; l'API alerte quand elle émet un nombre inhabituel de jetons pour un utilisateur | P, T | `stellar_crypto.spec.ts` (« issues a five-minute RS256 JWT and publishes only public keys… », « rejects private material in previous JWKS »). **Public :** `/.well-known/privy-jwks.json` de l'API testnet ne rend que des champs RSA publics (vérifié sur les deux environnements le 2026-11-26, puis de nouveau sur le testnet après le déploiement, relevé) |
| **4b.** Vol des identifiants applicatifs avec lesquels l'API appelle Privy | Conservés côté serveur ; l'app ne reçoit que des identifiants publics. D'après la documentation du fournisseur (lue le 2026-11-28, rien essayé), ces identifiants seuls ne permettent ni de signer avec un wallet dont l'utilisateur est l'unique propriétaire, ni de l'exporter, ni d'en changer le propriétaire | P, T | Point de configuration public ; analyse `v4-7-privy-app-credentials.md`. Elle ne conclut **pas** qu'un tel vol est sans effet : **point ouvert** (§ 6) |
| **4c.** Une session Tilt Pay volée sert à obtenir un jeton d'identité | Session valide exigée ; réponse non mise en cache | P, T | Lecture du code |
| **4d.** Un utilisateur rattache le wallet d'un autre | L'API retrouve l'utilisateur Privy par un identifiant Tilt Pay et exige un wallet Stellar Privy lié à lui, non délégué, non importé, signable par l'utilisateur, sans signataire additionnel, non archivé, à l'adresse concordante. Aucune adresse déclarée par l'app n'est crue. Ces contrôles ne sont pas revendiqués comme couvrant toutes les façons dont un tiers pourrait contrôler un wallet : **point ouvert** (§ 6) | P, T | `privy_identity.spec.ts` (4 tests) |
| **4e.** L'appareil de l'utilisateur est compromis | Voir § 5.1 | App | |
| **4f.** Privy indisponible | Aucune signature possible. Pas de secours (attendu pour un wallet non-custodial) | tous | |
| **4g.** Appareil perdu, récupération du wallet | Repose sur le fournisseur de wallets. **Ni décrite ni testée ici** | | |

Réponse en cas de soupçon sur 4a (**procédure écrite, jamais répétée**) :

1. fermer le rail Stellar par son drapeau serveur, ce qui arrête l'émission de jetons et l'ensemble de clés publié ;
2. installer une nouvelle clé de signature et publier **seulement** la nouvelle clé publique (la clé compromise n'est pas
   conservée comme ancienne clé) ; la durée de cache chez le fournisseur n'a pas été mesurée ;
3. révoquer les sessions Tilt Pay ; couper une session Tilt Pay ne ferme **pas** une session Privy déjà ouverte ;
4. relire les opérations du ledger des wallets touchés et informer les personnes.

Risque résiduel :

- **Structurel.** Avec l'authentification personnalisée de Privy, « non-custodial » vaut tant que cette clé et l'API qui
  la lit ne sont pas compromises.
- Des jetons signés hors de l'API avec une clé volée n'apparaîtraient pas dans la supervision de l'API.
- Aucune protection matérielle de la clé n'est revendiquée. La rotation a été exercée sur testnet
  (28 et 29/11), un paiement ayant été signé après une nouvelle connexion sous la nouvelle clé ; le retrait de l'ancienne clé n'a pas été revérifié depuis l'app. Un exercice local avec des clés jetables (28 sur 28, le vérificateur n'était pas le fournisseur)
  a montré qu'une clé retirée reste acceptée tant qu'un vérificateur garde l'ancien ensemble en cache ; la durée de cache
  chez le fournisseur n'a pas été mesurée.
- Le contrôle du wallet a lieu à son enregistrement.
- **Point ouvert** (§ 6).

### 4.5 V5 : pannes de l'API Bridge

P et T exécutent le même code Bridge. L'ouverture de la fonction dans chaque environnement n'est pas
affirmée.

| Panne | Comportement | Preuve |
| --- | --- | --- |
| Webhook forgé | Signature RSA sur l'horodatage et le corps brut, clé propre au point de réception ; refus sinon | `bridge_webhook.spec.ts` |
| Webhook rejoué ou en double | Enregistré par identifiant d'événement ; le doublon est signalé et non réappliqué | idem |
| Horodatage trop ancien | Refus en erreur client pour que le fournisseur renvoie avec un horodatage neuf | idem |
| Webhook perdu | Réconciliation planifiée des dépôts et retraits ; l'app peut demander la relecture de l'historique | `bridge_withdrawals.spec.ts` |
| Livraison désordonnée, traitements concurrents | Application dans l'ordre de séquence ; événements réservés par verrou de ligne ; un état de retrait n'avance que vers l'avant | `bridge_webhook.spec.ts`, `bridge_withdrawals.spec.ts` |
| Événement qui échoue en boucle | Attente croissante, signalement comme bloqué, rejeu manuel par le personnel habilité | `bridge_webhook_replay.spec.ts` |
| Contenu des événements | Les événements de transfert et de client déclenchent seulement une relecture chez le fournisseur. L'activité de dépôt est appliquée depuis l'événement signé, et un dépôt n'est marqué reçu sur la chaîne qu'après observation du paiement sur Stellar | lecture du code, `bridge_webhook.spec.ts` |
| Délai dépassé ou conflit sur une création (effet inconnu) | Délai ferme couvrant toute la réponse ; un corps coupé ou illisible reste une issue inconnue ; le transfert est recherché par référence ; la même clé d'idempotence est réutilisée, donc pas de second transfert | `bridge_withdrawals.spec.ts` (« a timeout after the provider acted finds the transfer instead of creating another »), `bridge_adapter_deadline.spec.ts` |
| Limitation de débit, erreur serveur, panne, identifiants refusés | Erreurs typées ; message générique au client pour les échecs côté serveur ; aucune redirection suivie, la clé d'API ne part donc pas vers un autre hôte. Pas de fournisseur de remplacement | `bridge_adapter.spec.ts` |
| État de transfert inconnu | Erreur levée ; le retrait n'est pas modifié | `bridge_withdrawals.spec.ts` |
| Instructions de financement inutilisables (autre réseau ou devise, mémo impossible à envoyer, autre montant, autre source) | Le retrait échoue **avant** que l'utilisateur paie. Un mémo texte demandé par le fournisseur est **accepté** et doit figurer sur le paiement | idem |
| Paiement non conforme au retrait | Seul un paiement exact (adresse, montant, actif, mémo), depuis le wallet de l'utilisateur, avant expiration, une seule fois, peut le financer | idem |
| Retrait vers le compte bancaire d'un autre | Compte et retrait filtrés par propriétaire ; clé d'idempotence obligatoire | idem |
| Données conservées | L'API conserve les références du fournisseur **et aussi** le nom du titulaire, le nom de la banque, les quatre derniers caractères, les instructions de dépôt et les événements tels que reçus. Une expurgation quotidienne des événements traités depuis plus de 90 jours a été activée en production le 2026-11-28 (rien d'assez ancien sur testnet ; premier passage observé en production le 2026-11-29, rien d’assez ancien non plus) | lecture du code, `bridge_webhook_retention.spec.ts` |

Risque résiduel : Bridge est cru pour l'adresse de financement et les statuts de dépôt ; les opérations en monnaie
s'arrêtent pendant une panne ; une compromission de la base exposerait les champs bancaires et d'identité conservés ;
un premier exercice de panne a été mené sur testnet le 2026-11-28 (appels refusés proprement, lectures servies) ; la création de retrait et les webhooks n'y ont pas été exercés. Une démonstration locale de panne avec les vrais
adaptateurs a réussi (154 contrôles sur 154, sur l'ancien source de production `107a0a0`). **Point ouvert** (§ 6).

### 4.6 V6 : pannes de l'API DeFindex

DeFindex construit la transaction de dépôt ou de retrait, l'utilisateur la signe dans l'app, et l'API la soumet à
Stellar sous une enveloppe *fee bump* payée par le sponsor. La fonction reste fermée tant qu'un drapeau serveur ne
l'ouvre pas.

| Panne | Comportement | Où | Preuve |
| --- | --- | --- | --- |
| Fournisseur compromis ou erroné : autre contrat, fonction, bénéficiaire, montant ou opération en plus | Le serveur relit la transaction avant de la rendre **et** à l'envoi : enveloppe classique, source = wallet, un seul appel vers le coffre configuré, `deposit` ou `withdraw`, arguments attendus, montant ou parts demandés à la préparation, bénéficiaire = wallet. Tout inconnu est refusé. L'app la relit avant de signer (appel unique, coffre, fonction, montant ou parts, bénéficiaire) | P, T, App | `stellar_xdr_guard.spec.ts`, `stellar_xdr_guard_minimums.spec.ts`, `stellar_defindex_real_xdr.spec.ts` (vraies transactions du fournisseur) |
| Autorisations Soroban hostiles | Chaque entrée : identifiants du wallet, appel racine identique à l'appel du coffre, sous-appels limités à un transfert de l'actif du coffre, du wallet vers le coffre, au plus le dépôt ; aucun au retrait | P, T | `stellar_xdr_guard_minimums.spec.ts` |
| Délai dépassé, erreur HTTP, coupure, forme de réponse inattendue | Délai ferme ; erreur générique sans nom de fournisseur ; détail dans les journaux serveur ; clé d'API jamais dans l'erreur ; réponse illisible = échec fermé | P, T | `stellar_defi.spec.ts` |
| Limitation de débit (HTTP 429, observé sur testnet) | Le taux de rendement est mis en cache brièvement. Nouveaux essais bornés sur les appels sans effet, jamais à l'envoi | P, T | `stellar_defindex_rate_limit.spec.ts` |
| Résultat d'un envoi inconnu (délai, erreur serveur) | Non traité comme un refus ; le dépôt reste compté jusqu'à réconciliation | P, T | `stellar_earn_net_position.spec.ts` |
| État du fournisseur en retard après une opération | Réconciliation du principal enregistré avec la position du coffre, avec délai de grâce | P, T | idem |
| Fournisseur indisponible au moment d'un retrait | L'app ne peut pas construire de retrait. **Aucun secours n'appelle directement le contrat du coffre.** Les fonds restent dans le coffre au nom du wallet. Les plafonds ne bloquent jamais un retrait | P, T | lecture du code |
| Dépôts au-delà de l'exposition voulue | Plafonds par utilisateur et global, obligatoires quand Earn est ouvert, comptés sous verrou en base, y compris pour un dépôt envoyé directement à la route d'envoi. Les plafonds portent sur le principal net déposé, et l'alerte d'exposition est calculée dessus. Ce sont des garde-fous de registre côté backend, pas des limites sur la chaîne | P, T | `stellar_earn_net_position.spec.ts` |
| Une enveloppe Earn signée est renvoyée | Le hash de la transaction intérieure est conservé : un dépôt ou un retrait n'est compté qu'une fois. Vaut pour les enregistrements créés depuis cette règle | P, T | `stellar_earn_replay.spec.ts` |
| Un retrait ou un dépôt construit avec un minimum trop bas | À la préparation et à l'envoi, le minimum d'un retrait doit valoir au moins la valeur des parts vendues au prix de part tout juste lu, moins la tolérance demandée, moins une petite marge de dérive ; un prix illisible ferme l'opération (les fonds restent dans le coffre). Un dépôt est contrôlé avec la même tolérance. Vérifié avec des transactions construites par le fournisseur testnet (14 envois sur 14, backend local) et par un retrait depuis l'app sur le réseau principal (2026-11-28, build de développement) ; le prix vient du même fournisseur | P, T | `stellar_earn_withdraw.spec.ts`, `stellar_xdr_guard.spec.ts`, `testnet-monitoring-2026-11-28.md` § 5.2 |
| Des lectures de position répétées épuisent le quota, ou un gain trompeur | Cache court jamais servi juste après une opération, limite de débit propre ; le gain est indiqué inconnu quand il ne peut pas être calculé de façon fiable | P, T | `stellar_earn_position_cache.spec.ts` |
| Fuite de la clé d'API | Gestionnaire de secrets ; jamais rendue ; lue seulement quand Earn est ouvert | P, T | `stellar_defi.spec.ts` |

Risque résiduel : le coffre, sa stratégie et ceux qui peuvent le gérer sont crus, et leur risque de marché et de contrat
est porté par l'utilisateur. Sur le coffre testnet utilisé pour le livrable, investir les dépôts en attente est une
action du gestionnaire. Aucune panne du fournisseur n'a été provoquée sur un environnement déployé. **Points ouverts**
(§ 6).

Preuve testnet du fonctionnement nominal : `tranche2-earn-testnet.md`
(niveau backend, clés locales ; les pannes du fournisseur n'y sont pas exercées).

### 4.7 V7 : front-running sur les échanges SDEX

Un échange est un *path payment* (montant envoyé fixe) du wallet de l'utilisateur vers lui-même. Un autre acteur peut
traiter sur les mêmes carnets ou pools entre le devis et l'exécution. La documentation officielle de Stellar indique que
les transactions sont [priorisées par les frais pour l'inclusion, et que l'ordre d'application est mélangé après le
consensus pour créer de l'incertitude entre transactions
concurrentes](https://developers.stellar.org/docs/learn/fundamentals/transactions/transaction-lifecycle). Cela réduit la
prévisibilité ; ce **n'est pas** une protection sur laquelle nous comptons.

| Scénario | Parade | Où | Preuve |
| --- | --- | --- | --- |
| Le prix évolue contre l'utilisateur avant l'exécution, par hasard ou par un ordre placé devant | La transaction signée porte un montant minimum reçu (`destMin`), calculé à partir d'une tolérance de glissement bornée par le serveur. En dessous, le réseau fait échouer toute la transaction, paiement des frais compris | P, T | **Public, testnet :** [`ca8e6d7a…`](https://stellar.expert/explorer/testnet/tx/ca8e6d7adc5b694c23cfdaf848c6f9bff01f8057214e3ac7cd076bb979c4a817) a échoué (`op_under_dest_min`) après qu'un second compte a déplacé le prix ; [`6875656e…`](https://stellar.expert/explorer/testnet/tx/6875656e348ea37f446b49fa5493bf5c958bfbaf545f31f3bfe515d6d28e208b) a réussi avec un nouveau devis. `tranche2-swaps.md`, § 3 |
| Une transaction signée est retenue puis exécutée bien plus tard | Échéance courte ; une transaction sans échéance ou valable trop longtemps est refusée par le serveur et par l'app | P, T, App | `stellar_swap_send_guard.spec.ts`, tests d'échange de l'app |
| Altération par le serveur ou le routeur : autre destinataire, actif, montant, opération en plus, passage par un contrat | Relecture à la préparation et à l'envoi : un seul échange du wallet vers lui-même (précédé du paiement exact des frais au collecteur configuré quand des frais sont dus), actifs autorisés, minimum positif, échéance. L'app relit avant de signer et refuse un minimum sous un plancher dérivé de l'estimation affichée | P, T, App | `stellar_swap_send_guard.spec.ts` (20 tests), tests d'échange de l'app |
| Devis trompeur | Les montants exécutés sont ceux de la transaction relue et signée ; le réseau applique son minimum | P, T | idem |
| Transaction construite par Stellar Broker (source = compte de canal du fournisseur) | Garde distincte ; l'utilisateur la signe. Le sponsor n'ajoute pas de signature à la transaction intérieure : il signe l'**enveloppe de frais** qui la paie, après la garde. Les frais de service passent par une seconde transaction vérifiée. En mode automatique, un refus avant toute signature revient au SDEX | P, T | `stellar_swap_send_guard.spec.ts`. **Non exercé sur testnet :** ce moteur ne tourne que sur le réseau public |
| La personne ne sait pas pourquoi l'échange a échoué | Réponse dédiée `SWAP_SLIPPAGE_EXCEEDED` ; tolérance réglable dans l'application | réponse : P, T ; tolérance : App | `stellar_swap_slippage.spec.ts` |

Risque résiduel :

- La personne peut recevoir jusqu'à la tolérance de moins que le devis, y compris à cause d'un ordre adverse placé pour
  capter cette marge. Les transactions sont publiques dès leur soumission ; aucun canal de soumission privé n'est utilisé.
- Un marché peu liquide peut offrir un mauvais prix resté dans la tolérance d'un mauvais devis.
- Le moteur utilisé en production dépend de la configuration et n'est pas affirmé ici.
- **Points ouverts** (§ 6).

### 4.8 V8 : Tap-to-Pay, couche BLE et NFC

Les deux téléphones échangent, par annonce BLE ou par NFC, une courte **référence de demande de paiement**, un montant,
une devise et des indicateurs de rôle. Aucune clé, aucun jeton de session et aucune transaction signée ne passent par la
radio. L'app du payeur relit ensuite la demande auprès de l'API et signe un paiement avec le wallet du payeur.
Règlement : **P**, deux paiements classiques dans une transaction atomique ; **T**, un appel de contrat (§ 4.1 à 4.3).
L'application décrite ici est le build 148 ; une modification plus récente est dans les builds 149 et 150 et n'est pas décrite. Sur le build 149, deux téléphones ont réalisé trois paiements testnet le 2026-11-28, chacun rapproché par le backend ; la liaison radio utilisée n'a pas été relevée. Une décision plus récente de l'équipe retire l'avertissement et le plafond de montant côté app affichés sans contact NFC vérifié ; ce changement n'est dans aucun build envoyé.

| Scénario | Parade | Où | Preuve |
| --- | --- | --- | --- |
| L'échange radio est observé | La référence n'est pas un identifiant d'accès : elle ne contient ni clé ni jeton de session et ne signe rien. Avec elle, un utilisateur authentifié peut lire montant et état de la demande et, tant qu'elle est en attente, le tag public du bénéficiaire. La lire, ou préparer un paiement dessus, ne réserve pas la demande. **Point ouvert** (§ 6) | App, P | tests `tapToPayPayload` ; `stellar_service.spec.ts`, `stellar_request_squatting.spec.ts` |
| Le payeur est débité sans voir ce qu'il paie | L'app lit le montant et le bénéficiaire au serveur, les affiche, et demande la biométrie ou le PIN avant tout débit | App, P | `SendTapToPayScreen.test.tsx` de l'app (exécuté le 2026-11-28) ; aucun essai à deux appareils de cette révision |
| Le montant est altéré sur la radio | L'app le compare à la demande du serveur et refuse un écart, puis vérifie que la transaction préparée porte ce montant | App | tests `stellar` de l'app |
| Une demande est rejouée ou réutilisée | Expiration côté serveur ; un seul règlement par demande (index unique) ; nonce du contrat sur testnet | P, T | § 4.1 |
| Un débit sans le wallet du payeur | Aucun paiement sans signature du wallet dans l'app du payeur. Les contrôles locaux côté payeur ne sont pas revendiqués comme complets : **point ouvert** (§ 6) | App | lecture du code |
| Un faux succès montré au commerçant | L'écran du commerçant n'affiche le succès que sur un état rapporté par le serveur | App | lecture du code (`ReceiveTapToPayScreen`) |
| Imitation ou relais de l'échange radio ; un appareil proche présentant sa propre demande | Portée NFC, contrôle de proximité par force du signal sur le chemin BLE, et les contrôles ci-dessus | App | **Partiel. Point ouvert** (§ 6) |

**Ce qui n'est pas revendiqué :** le chiffrement du lien radio local, l'authentification de l'autre téléphone, le
contrôle de distance. L'affirmation de documents d'architecture antérieurs selon laquelle le canal BLE est chiffré
(ECDH) est **retirée**, de même que leurs autres affirmations sur la sécurité de cet échange et du parcours de
signature : les § 4.8 et § 5.1 sont les seules affirmations faites.

## 5. Autres menaces par composant (STRIDE)

S = usurpation, T = altération, R = répudiation, I = divulgation, D = déni de service, E = élévation de privilège.

### 5.1 Application mobile

| | Menace | Parade | Risque résiduel |
| --- | --- | --- | --- |
| T | Un serveur compromis ou une attaque réseau fait signer autre chose | L'app décode la transaction avec le réseau **fixé dans son build**, contrôle opérations et montants, recalcule le hash qu'elle fait signer et refuse une enveloppe *fee bump* (tests de l'app) | Ces contrôles sont une seconde ligne de défense contre des transactions fautives ou altérées. Ils **ne** rendent **pas** l'app indépendante du backend : certaines valeurs de référence viennent de lui. La personne ne voit pas la transaction brute. **Point ouvert** (§ 6) |
| S | Appareil déverrouillé ou volé | Contrôles biométriques ou PIN de l'app sur une partie des actions sensibles | Contrôles locaux, pas des contrôles serveur ; aucune couverture de toutes les actions n'est revendiquée. **Point ouvert** |
| I | Secrets lus sur l'appareil | Jetons de session et secret d'appareil dans le stockage sécurisé du système ; sessions à durée limitée | Un appareil rooté ou jailbreaké n'est pas couvert |
| T | App modifiée ou pilotée par script | Les règles de montant, d'actif et de propriété sont refaites côté serveur | **Aucune attestation d'appareil n'est revendiquée pour ce rail** (le serveur a un contrôle facultatif à l'inscription, désactivé par défaut) |

### 5.2 API

| | Menace | Parade | Risque résiduel |
| --- | --- | --- | --- |
| E | Agir sur l'intention, la demande ou le wallet d'un autre | Lectures et écritures filtrées par utilisateur et réseau ; routes Stellar réservées à un compte authentifié du rail, derrière un drapeau (fonction fermée = route inconnue) | **Point ouvert** (§ 6) |
| S | Paiement vers un compte technique ou vers soi-même | Refusé ; un compte technique ne peut pas être enregistré comme wallet | |
| T | Horizon pointé sur un autre réseau ; pilotes factices en production | Passphrase comparée avant préparation et soumission ; pilotes factices Stellar et Bridge refusés en production | |
| S | Pilote simulé de code à usage unique en production | Refusé au démarrage en production | |
| I | Documentation interne de l’API exposée | Fermée en production (route inconnue ; vérifié le 2026-11-28) | |
| T | Montant au-dessus du plafond permis | Plafond par paiement configurable ; une valeur illisible bloque tout | Sans plafond configuré, il n'y en a pas |
| D | Abus d'appels coûteux | Limites par utilisateur et par adresse | Les limites par adresse dépendent de la configuration du proxy. **Point ouvert** (§ 6) |
| I | Détail interne ou nom de fournisseur dans une erreur | Erreurs serveur génériques ; détail fournisseur seulement dans les journaux et le suivi d'erreurs | |
| R | Contestation d'un paiement | Hashes de la transaction et de l'enveloppe conservés ; historique tiré du ledger | Pas de journal d'audit serveur signé |
| I | Données personnelles conservées dans le journal des requêtes | Masquage des secrets et des champs d'identité et bancaires, routes sensibles exclues, codes d'erreur conservés pour les alertes (`redact_payload.spec.ts`) | Le masquage porte sur une liste de champs. **Point ouvert** (§ 6) |

### 5.3 Sponsor et enveloppes *fee bump*

Le sponsor paie réserves et frais réseau. Le code actuel (P, T) peut aussi verser un **solde XLM de départ
configurable** à l'activation du wallet ; le serveur relit cette transaction avant de la co-signer et l'app borne le
montant. Le sponsor n'est jamais ajouté comme signataire d'un compte utilisateur.

| | Menace | Parade | Risque résiduel |
| --- | --- | --- | --- |
| T | Une route d'envoi sert de relais gratuit | Garde propre à chaque usage (Earn, échange, ligne de confiance) avant la signature du sponsor ; signature de la source vérifiée ; *fee bump* en entrée refusé ; frais plafonnés par transaction | Chaque envoi accepté coûte des frais au sponsor |
| E | Ligne de confiance sponsorisée détournée | Relecture avant co-signature : exactement trois opérations, actif autorisé seulement | |
| D | Sponsor vidé ou bloqué (inscriptions en masse, envois répétés, activations abandonnées) | Code à usage unique à l'inscription, liste d'autorisation possible, courte durée des activations non signées, tentatives bornées, règles de supervision | Un seul sponsor est une ressource limitée : s'il s'épuise, activations, paiements, échanges et Earn s'arrêtent. **Point ouvert** (§ 6) |
| I | Fuite de la clé du sponsor | Gestionnaire de secrets ; jamais renvoyée | Perte du XLM du sponsor |

### 5.4 Connexion Apple / Google

Fermée par drapeaux serveur tant qu'elle n'est pas ouverte (non affirmé ici).

| | Menace | Parade |
| --- | --- | --- |
| S | Jeton d'identité volé ou rejoué | Signature, émetteur, audience vérifiés ; nonce obligatoire ; chaque jeton accepté une seule fois |
| S | Accès à un compte par un e-mail recyclé ou relais | Identité = fournisseur et identifiant stable, jamais l'e-mail ; pas de fusion |
| E | Compte social sans téléphone vérifié recevant un wallet | Téléphone vérifié et PIN obligatoires, imposés aussi par une contrainte en base |
| S | Deviner le PIN derrière un défi | Défi à usage unique, consommé même si le PIN est faux, lié à l'appareil ; essais réservés de façon atomique en base, des requêtes parallèles n'en ajoutent donc pas, y compris au changement de PIN (`pin_cooldown.spec.ts`) ; **point ouvert**, § 6 |
| S | Connexion sans PIN depuis un appareil non autorisé | Drapeau distinct ; exige un appareil déjà de confiance, non révoqué, et son secret. Une partie de la preuve de présence n'est vérifiable que dans l'app |

### 5.5 Contrat Soroban, autres points

Initialisation unique signée par l'administrateur déclaré (déploiement et initialisation doivent aller ensemble) ;
l'administrateur peut changer les frais dans les bornes, sans délai ; pas de fonction de mise à jour, une correction
impose une nouvelle adresse ; la durée de vie du stockage doit être prolongée si le contrat reste inactif ; **aucun
audit externe achevé** ([périmètre d'audit](../docs/audit-scope-tap-to-pay.md) ; sa phrase disant la version durcie
« non déployée » est périmée : ce bytecode est celui du contrat testnet cité plus haut).

## 6. Risques résiduels prioritaires et points ouverts

1. **Confiance dans la clé d'identité détenue par l'API** (§ 4.4) : la vraie limite du modèle non-custodial.
2. **Points ouverts** (tableau ci-dessous). Certains comptent pour la sécurité des fonds des utilisateurs : ce document
   ne doit pas être lu comme disant qu'il ne reste que des points mineurs.
3. **Écart de déploiement.** Les corrections backend du 2026-11-28 sont en production. Les modifications de
   l'application fusionnées après le build 148 sont dans les builds 149 et 150 ; seul le Tap-to-Pay a été essayé de nouveau sur deux téléphones (build 149), le reste n'est pas revendiqué. Sur testnet, la
   supervision a été vérifiée en partie (§ 7) ; les échanges depuis l'app sur testnet ne couvrent qu'une paire ; un essai
   Tap-to-Pay à deux appareils a été fait sur le build 149.
4. **Le sponsor est une ressource unique** (§ 5.3).
5. **Contrat sans audit externe** (§ 5.5).
6. **Confiance dans les tiers** qui construisent des transactions ou rapportent des statuts (§ 4.5 à 4.7).
7. **Les essais de bout en bout depuis l'app avec le wallet intégré** sur testnet couvrent un dépôt et un retrait de
   rendement (2026-11-27, build de développement), des échanges sur une paire (2026-11-28) et le Tap-to-Pay entre deux téléphones
   (2026-11-28, build 149) ; pas toutes les fonctions.
8. **Garde de retrait Earn sur le réseau public** : observée sur un seul retrait.

### 6.1 Faiblesses ouvertes

Menace, effet et état au 2026-11-28. Le détail d'exploitation est retiré.

| # | Faiblesse ouverte | Effet | État et parade prévue |
| --- | --- | --- | --- |
| O1 | La présence de la personne n'est pas exigée sur toute action qui déplace des fonds, et le serveur ne la vérifie pas | Une personne tenant un appareil déverrouillé peut pouvoir déplacer des fonds | Ouvert. La biométrie s'applique quand elle est activée ; dans les builds 149 et 150, le PIN de l'app ne couvre que Tap-to-Pay, remboursement et sortie de caisse ; la biométrie sinon le PIN sur toute action d'argent est rétablie dans le source de l'app, non compilée. Pas de contrôle renforcé côté serveur |
| O2 | L'app s'en remet au backend pour certaines valeurs qu'elle signe, dont le destinataire | Un backend compromis pourrait détourner un paiement | Réduit : sponsor et collecteur de frais inscrits dans la dernière révision de l'app (builds 149 et 150). Le destinataire vient toujours du serveur |
| O3 | L'échange radio local peut être imité ou relayé | Le payeur peut se voir présenter la demande d'un tiers | Réduit en partie ; non exclu. Un avertissement et un plafond côté app présents dans les builds 149 et 150 sont retirés par une décision plus récente de l'équipe (pas encore compilée). Destinataire et montant sont affichés avant confirmation |
| O4 | La liaison à l'appareil n'est pas imposée à toutes les sessions | Une session volée est plus facile à réutiliser | Ouvert. L'imposer demande une migration des clients |
| O5 | Un tiers peut retarder temporairement une demande de paiement | Disponibilité d'un paiement, aucun mouvement de fonds | Réduit ; ouvert |
| O6 | La minimisation des données est incomplète : conservation des événements fournisseurs et des traces de requêtes, masquage par champs, informations d'annuaire visibles entre comptes | Exposition plus large si un compte ou la base est compromis | Réduit en partie (limite de débit, masquage élargi, expurgation quotidienne activée). Conservation et minimisation à compléter |
| O7 | Le durcissement de l'authentification entre services internes n'est pas terminé | Garantie d'intégrité plus faible entre services internes | Réduit (rejeux identiques refusés) ; l'étape restante dépend du service appelant |
| O8 | Les règles de propriété du wallet ne sont pas toutes imposées (§ 4.4) | Un wallet pourrait être contrôlé d'une façon non détectée | Observation seule ; refus à décider après essais avec de vrais wallets |
| O9 | Les règles d'alerte n'ont pas été exercées en production (une sonde de santé externe tourne toutes les 30 minutes depuis le 2026-11-28) | Une panne couverte par une règle pourrait rester inaperçue plus longtemps que prévu | Sonde externe en place ; exercice des règles en production à faire |
| O10 | Les constats de la revue interne d'infrastructure n'ont pas tous été revérifiés | Risque résiduel inconnu sur l'hébergement | À revérifier |
| O11 | Les plafonds de montant ont été fortement relevés le 2026-11-28, par décision de l'équipe | Une panne, une compromission ou un appareil proche malveillant n'est plus borné par un montant faible | Accepté par l'équipe. Des plafonds serveur restent en place ; destinataire et montant sont affichés avant confirmation |

## 7. Supervision liée à ces vecteurs

| Où | Ce qui existe | Vérification |
| --- | --- | --- |
| P, T | Contrôle de santé planifié avec des règles d'alerte sur : échecs de soumission, intentions bloquées, latence de règlement, échecs de création de wallet et conflits d'activation, émission de jetons d'identité, sponsor, devis et routeur d'échange, fournisseur de rendement, taux et prix de part, flux et webhooks fiat, événements du contrat Tap, tâches planifiées et arrêt du planificateur, réseau discordant, erreurs serveur, anomalies de connexion sociale. Certaines règles demandent un seuil configuré. Les alertes qu'un tiers pourrait déclencher seul sont comptées par origine ou séparées, pour que le bruit ne masque pas une panne. Point de santé signé, page de santé autonome, historique des alertes | Code et tests unitaires. Sur le **testnet déployé** (2026-11-28), de nombreuses règles ont été déclenchées puis résolues, dont l'échec de création de wallet, la comparaison de rendement sur des relevés réels et les paiements au contrat faits hors plateforme (`testnet-monitoring-2026-11-28.md`). **Non prouvés là :** le taux d'échec des transactions et le rapprochement d'un événement du contrat avec un paiement du backend (montrés tous deux sur une instance locale). La réception des e-mails d'alerte a été confirmée par l'équipe le 2026-11-28 (déclaration, sans capture). Cinq paiements depuis l'app ont été confirmés sur testnet le même jour (`testnet-payments-2026-11-28.md`). Les règles n'ont pas été exercées en production |

Il n'y a ni collecte centrale complète des journaux ni journal d'audit signé.

## 8. Hypothèses

- Privy applique la politique de wallet qu'il annonce (non délégué, pas de signataire additionnel).
- Les coffres configurés, et la façon dont ils sont gérés ou mis à jour, sont revus avant d'ouvrir Earn.
- L'app distribuée contient l'inspecteur de transactions et refuse ce qu'elle ne reconnaît pas.
- Les secrets ne sont lisibles que par l'API en exécution et par les personnes chargées de l'exploitation.
- La clé administrateur du contrat est conservée hors de l'API.
- Les fonctions sensibles restent fermées tant qu'elles n'ont pas été relues et ouvertes explicitement.

## 9. Index des preuves

| Contrôle | Date | Résultat |
| --- | --- | --- |
| Tests unitaires et d'intégration backend, source de production | 28/11 | 3161 unitaires réussis, 10 ignorés ; 999 d'intégration réussis, 3 ignorés |
| Tests de l'app, source du build 148 `5d39d27` | 28/11 | 3985 réussis |
| Tests de l'app, source des builds 149 et 150 (`d33a535` et le changement de numéro) | 28/11 | 4186 réussis |
| Tests du contrat, commit `7dfeef7` ; reconstruction égale au bytecode déployé sur testnet | 26/11 | 33 réussis |
| Contrôles en lecture seule sur le contrat testnet | 26/11 | 19 sur 19 (rapport, **public**) |
| Jeton hostile sur le testnet | 28/11 | 53 sur 53 (transactions **publiques**) |
| Supervision sur le testnet déployé | 28/11 | Partielle, voir § 7 |
| Garde de retrait Earn, fournisseur testnet, backend local ; un retrait sur le réseau principal | 28/11 | 14 envois confirmés sur 14 ; 1 sur 1 |
| Rotation de la clé d'identité, locale, clés jetables | 28/11 | 28 sur 28 ; exercice testnet partiel, voir plus bas |
| Pannes de fournisseurs sur le testnet déployé (Bridge, DeFindex) | 28/11 | Erreurs génériques, lectures toujours servies, reprise ; chemins liés à un wallet non exercés |
| Rotation et compromission de la clé d’identité sur le testnet déployé | 28 et 29/11 | Rotation : paiement signé après connexion sous la nouvelle clé, clé d’origine rétablie ; retrait de l’ancienne clé non revérifié depuis l’app. Compromission **partielle** : clé volée refusée |
| Panne de fournisseur, locale, source `107a0a0` | 28/11 | 154 sur 154 ; exercice déployé : voir plus bas |
| Non exécutés | | Essais à deux appareils, audit externe, exercice de supervision en production |

## 10. Corrections de la version du 2026-11-23 et de documents publics antérieurs

| Affirmation antérieure | Affirmation correcte |
| --- | --- |
| Un PIN est demandé pour les actions qui déplacent de l'argent | Des contrôles locaux couvrent une partie des actions sensibles (§ 5.1) |
| Une attestation d'appareil est disponible | Non revendiquée pour ce rail (§ 5.1) |
| Les contrôles de l'app protègent contre un serveur compromis | Seconde ligne de défense seulement (§ 5.1) |
| Un retrait est refusé si un mémo est exigé | Un mémo texte est accepté et doit figurer sur le paiement (§ 4.5) |
| L'API ne garde que des références des données d'identité et bancaires | Elle conserve aussi certains champs bancaires et d'identité et les événements reçus (§ 4.5) |
| Les plafonds Earn portent sur une fenêtre glissante | Principal net (§ 4.6) |
| Description des contrôles des transactions Earn | Remplacée par la liste du § 4.6 |
| Les valeurs lues chez le fournisseur de rendement sont mises en cache | Seul le taux de rendement l'est (§ 4.6) |
| Le sponsor ne paie que réserves et frais | Il peut aussi verser un solde XLM de départ (§ 5.3) |
| Le serveur ne signe jamais une transaction du routeur | Le sponsor signe l'enveloppe de frais qui la contient (§ 4.7) |
| Le serveur choisit le moteur d'échange avec repli | Dépend de la configuration, non affirmé (§ 4.7) |
| L'émission anormale de jetons est surveillée | Seulement les jetons émis par l'API (§ 4.4) |
| Échange BLE chiffré par ECDH, et autres propriétés de sécurité des parcours de proximité et de signature (documents d'architecture et Tap-to-Pay) | Retiré (§ 4.8, § 5.1) |
| Les scénarios de récupération de wallet sont couverts | Ni décrits ni testés ici (§ 4.4) |
| Le contrat durci n'est pas déployé (document de périmètre d'audit) | C'est le contrat testnet (§ 5.5) |

Quand un autre document public de ce dépôt diffère de celui-ci sur une affirmation de sécurité, celui-ci prévaut.

## 11. Tenue du document

Le mettre à jour à chaque nouveau fournisseur, nouvelle route qui prépare ou soumet une transaction, nouveau secret,
changement de valeur par défaut d'une fonction sensible, et à chaque déploiement ou build qui change où un
contrôle est en service. Une faille ouverte est listée au § 6.1 sans détail d'exploitation ; une fois corrigée, elle passe dans la section concernée avec la référence de son correctif.
