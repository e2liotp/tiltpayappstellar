# Checklist de sécurité, tranche 2

Révision du 2026-11-26, relue contre [`security/threat-model.fr.md`](../security/threat-model.fr.md). Traduction de
[`security-checklist-tranche2.md`](security-checklist-tranche2.md) ; en cas d'écart, la version anglaise prévaut.

**Signée le 2026-11-27 par Florian Warther (COO), avec les réserves inscrites sous « Signature ».** La signature du
2026-11-23 portait sur la version précédente, conservée dans l’historique de ce dépôt. Cette liste ne remplace pas un
audit externe.

**Mise à jour du 2026-11-27.** Le backend tranche 2 a été déployé en production le 2026-11-27, après cette relecture, et
d’autres changements ont suivi. Les lignes et les affirmations sur la production décrivent le 2026-11-26 et n’ont pas été
revérifiées. Les fichiers de preuves cités ici ne sont pas encore publiés dans ce dépôt ; ils sont disponibles sur
demande.

## Comment la lire

- `[x]` : vérifié le 2026-11-26 par la revue qui a préparé cette révision (un assistant de code par IA, pour le compte
  de l'équipe), dans les états du code indiqués dans « Où », par lecture du code et, quand des tests ou des lectures
  publiques sont cités, par leur exécution.
- `[ ]` : pas fait, pas vérifié par cette revue, ou portant encore un point ouvert. **Point ouvert** désigne une
  faiblesse suivie en privé jusqu'à sa correction (règle de publication, modèle de menaces § 0).
- Un `[x]` dit que le contrôle décrit existe et se comporte comme indiqué. Il ne dit pas que le vecteur entier est clos.
- La relecture a eu lieu **avant** le déploiement testnet du 2026-11-26. La colonne « Où » a été mise à jour ensuite parce
  que l'arbre source déployé est celui de C ; cela ne signifie pas que le contrôle a été exercé sur le serveur. **Aucune
  case n'a été ajoutée.**
- **Où** : **P** backend de production `eb22ba5` ; **T** backend testnet déployé le 2026-11-26, `20a588f` (même arbre
  source que `8c08d40` ; l'ancien backend testnet était `35ccce7`) ; **C** candidat (backend `8c08d40`, sur le testnet
  seulement ; app `83ae2a5`, build testnet produit, aucune diffusion revendiquée) ; **App** code de l'app `0cd5b57` ;
  **Contrat** contrat testnet (wasm `acd620e5…7264`). Aucun contrat Tap-to-Pay n'est configuré en production.
- Code, tests et noms de fichiers renvoient à des dépôts privés (accès sur demande). Les preuves publiques sont marquées
  **public**.

## Vecteurs d'attaque officiels

| ID | Vecteur | Parade | Preuve | Où | Statut |
| --- | --- | --- | --- | --- | --- |
| V1.1 | Rejeu | Nonce par payeur strictement croissant dans le contrat | Tests du contrat 33/33 ; simulation **publique** : nonce consommé refusé (`Error(Contract, #5)`), nonce neuf accepté ; 19/19 contrôles en lecture seule | Contrat | [x] |
| V1.2 | Rejeu | Clé d'idempotence et empreinte ; une intention active par source ; une intention active ou confirmée par demande (index uniques) | Code ; `stellar_service.spec.ts` dans les passes unitaires de P, T, C | P, T, C | [x] |
| V1.3 | Rejeu | Paiements et activations : enveloppe et hashes enregistrés avant diffusion ; seule l'enveloppe enregistrée est renvoyée ; résultats inconnus réconciliés | Code ; `stellar_service.spec.ts` | P, T, C | [x] |
| V1.4 | Rejeu, substitution | Seule une signature est acceptée, vérifiée contre la transaction stockée | `stellar_crypto.spec.ts` | P, T, C | [x] |
| V1.5 | Rejeu | Tous les points liés au rejeu sont clos | Point ouvert | P | [ ] |
| V2.1 | Réentrance | Règle de l'hôte ; nonce écrit avant les appels au jeton | `security.rs`, 5 tests de réentrance, témoin compris | Contrat | [x] |
| V2.2 | Réentrance | Jeton fixé à l'initialisation ; l'instance testnet utilise le contrat d'actif intégré | Contrôle **public** en lecture seule | Contrat | [x] |
| V2.3 | Réentrance | Jeton hostile essayé sur le réseau | Pas fait (hôte local seulement) | Contrat | [ ] |
| V3.1 | Débordement | Le contrôle de débordement arrête et annule ; montants `<= 0` refusés ; frais 75–100 pb | Tests du contrat ; simulations **publiques** ; wasm reconstruit au même hash | Contrat | [x] |
| V3.2 | Débordement | Montants entiers bornés à 64 bits signés ; montants envoyés au fournisseur de rendement bornés à l'entier sûr | Code ; `stellar_service.spec.ts` | P, T, C | [x] |
| V4.1 | Clé Privy | Jetons d'identité RS256 de courte durée, émetteur et audience fixés ; ensemble de clés publié sans matériel privé | `stellar_crypto.spec.ts` ; lecture **publique** de l'ensemble de clés sur les deux environnements | P, T, C | [x] |
| V4.2 | Rattachement du wallet | Wallet vérifié à l'enregistrement (lié à l'identité Tilt Pay, contrôlé par la personne, sans signataire en plus) | `privy_identity.spec.ts` (4/4) | P, T, C | [x] |
| V4.3 | Session volée | Le jeton d'identité exige une session valide ; réponse non mise en cache | Code | P | [x] |
| V4.4 | Stockage de la clé | Clé de signature fournie par un gestionnaire de secrets (nom de variable trouvé dans le manifeste de production ; valeur jamais lue) | Manifeste de déploiement | P | [x] |
| V4.5 | Rotation | Rotation exercée et prouvée | Pas fait | tous | [ ] |
| V4.6 | Compromission | Procédure de réponse répétée | Écrite dans le modèle de menaces, jamais répétée | tous | [ ] |
| V4.7 | Identifiants applicatifs Privy | Effet d'un vol analysé | Non vérifié | tous | [ ] |
| V4.8 | Récupération | Récupération d'un wallet sur un nouvel appareil testée | Pas fait | tous | [ ] |
| V5.1 | Bridge : webhooks forgés, rejoués, anciens | Signature, dédoublonnage, horodatages anciens refusés | `bridge_webhook.spec.ts` | P, T, C | [x] |
| V5.2 | Bridge : délai, conflit | Recherche par référence, même clé d'idempotence, pas de second transfert | `bridge_withdrawals.spec.ts` | P, T, C | [x] |
| V5.3 | Bridge : événements perdus ou en échec | Réconciliation, attente croissante, signalement, rejeu par le personnel | `bridge_withdrawals.spec.ts`, `bridge_webhook_replay.spec.ts` | P, T, C | [x] |
| V5.4 | Bridge : instructions ou paiement erronés | Instructions inutilisables refusées avant paiement ; paiement exact exigé ; filtre par propriétaire | `bridge_withdrawals.spec.ts` | P, T, C | [x] |
| V5.5 | Bridge : points restants | Tous les points suivis sur ce vecteur sont clos | Point ouvert | P | [ ] |
| V5.6 | Panne Bridge | Exercice de panne sur un environnement déployé | Pas fait | | [ ] |
| V6.1 | DeFindex : transaction hostile | Relecture avant restitution et à l'envoi : un appel au coffre configuré, fonction attendue, source et bénéficiaire | `stellar_xdr_guard.spec.ts`, `stellar_defindex_real_xdr.spec.ts` | P, T, C | [x] |
| V6.2 | DeFindex : autorisations hostiles | Identifiants du wallet, même appel racine, seul sous-appel en liste blanche | `stellar_xdr_guard_minimums.spec.ts` | P, T, C | [x] |
| V6.3 | DeFindex : erreurs | Délai ferme, erreur générique, clé jamais dans les erreurs, échec fermé sur réponse illisible | `stellar_defi.spec.ts` | P, T, C | [x] |
| V6.4 | DeFindex : limite de débit | Nouveaux essais bornés sur les appels sans effet | `stellar_defindex_rate_limit.spec.ts` (11/11) | T, C | [x] |
| V6.5 | DeFindex : points restants | Tous les points suivis sur ce vecteur sont clos | Points ouverts | P, App | [ ] |
| V6.6 | Panne DeFindex | Indisponibilité démontrée sur un testnet déployé | Pas fait ; aucun secours par appel direct du contrat | | [ ] |
| V7.1 | Front-running SDEX | Minimum reçu signé, appliqué par le réseau | Échec **public** sur testnet [`ca8e6d7a…`](https://stellar.expert/explorer/testnet/tx/ca8e6d7adc5b694c23cfdaf848c6f9bff01f8057214e3ac7cd076bb979c4a817), relu sur Horizon | réseau testnet | [x] |
| V7.2 | Échange altéré ou périmé | Garde serveur à la préparation et à l'envoi, échéance courte, actifs autorisés, frais exacts | `stellar_swap_send_guard.spec.ts` (20/20) | P, T, C | [x] |
| V7.3 | Échange altéré | L'app relit la transaction avant signature et applique un plancher de minimum | Tests d'échange de l'app | App, C | [x] |
| V7.4 | Glissement dépassé | Réponse dédiée `SWAP_SLIPPAGE_EXCEEDED` | `stellar_swap_slippage.spec.ts` (5/5) | T, C | [x] |
| V7.5 | SDEX : points restants | Tous les points suivis sur ce vecteur sont clos | Points ouverts | App | [ ] |
| V7.6 | Routeur (Stellar Broker) | Exercé de bout en bout et prouvé | Pas fait ; réseau public seulement | | [ ] |
| V8.1 | BLE / NFC : observation | La radio ne porte ni clé, ni jeton de session, ni transaction signée | Code ; tests du message radio | App, C | [x] |
| V8.2 | BLE / NFC : montant altéré | Écart avec la demande du serveur refusé | Tests de l'app (`stellar/tap`) | App, C | [x] |
| V8.3 | BLE / NFC : demande réutilisée | Expiration serveur ; un règlement par demande | Code ; `stellar_service.spec.ts` | P, T, C | [x] |
| V8.4 | BLE / NFC : côté payeur | Tous les points suivis côté payeur fermés | Point ouvert | App, C | [ ] |
| V8.5 | BLE / NFC : faux succès | Succès commerçant seulement sur un état rapporté par le serveur | Code (`ReceiveTapToPayScreen`) | App, C | [x] |
| V8.6 | BLE / NFC : imitation, relais, appareil malveillant | Couche de proximité durcie et close | Point ouvert | App, C | [ ] |
| V8.7 | BLE / NFC : appareils | Essai à deux appareils de cette révision | Pas fait pour cette révision | | [ ] |

## Contrôles transverses

| ID | Contrôle | Preuve | Où | Statut |
| --- | --- | --- | --- | --- |
| X1 | Earn et échanges fermés sans drapeau ; routes fermées en 404 ; la clé du fournisseur de rendement n'est pas lue quand c'est fermé | Code ; `stellar_defi.spec.ts` | P | [x] |
| X2 | Les routes Stellar exigent un compte authentifié du rail ; les routes qui préparent un montant sont limitées en débit | Code (routes et contrôleurs) | P | [x] |
| X3 | Erreurs serveur génériques ; détail fournisseur dans les journaux et le suivi d'erreurs | Code (gestionnaire d'exceptions) ; tests | P | [x] |
| X4 | Tolérance de glissement bornée par le serveur ; actifs en liste blanche seulement | Code ; tests d'échange | P, T, C | [x] |
| X5 | Le plafond de paiement configuré s'applique aussi aux dépôts de rendement | Code (préparation et envoi) | P | [x] |
| X6 | Pilotes factices Stellar et Bridge refusés en production ; réseau Horizon vérifié avant préparation et envoi | Code | P | [x] |
| X7 | Stockage et rotation prouvés pour **tous** les secrets | Pas fait | tous | [ ] |
| X8 | Contrôle de présence sur toute action qui déplace des fonds | Non revendiqué ; point ouvert | App | [ ] |

## Supervision et processus

| ID | Point | Preuve | Où | Statut |
| --- | --- | --- | --- | --- |
| M1 | Contrôle de santé planifié avec règles d'alerte, couvert par des tests | Code (planificateur, règles) ; passes unitaires | P, T, C | [x] |
| M2 | Chemins de supervision ajoutés en tranche 2, couverts par des tests unitaires | Passe unitaire de C | T, C | [x] |
| M3 | Supervision ajoutée exercée contre le testnet public | Décrit dans `tranche2-observability.md` ; **non rejoué par cette revue** | C, instance locale | [ ] |
| M4 | Supervision vérifiée sur un testnet déployé, réception des alertes comprise | Partiel seulement : observabilité § 10. Plusieurs règles non déclenchées là ; réception des alertes non vérifiée | T | [ ] |
| M5 | Chaque vecteur officiel du modèle de menaces a au moins une ligne ci-dessus | Ce document | | [x] |
| M6 | Candidat déployé sur testnet et revérifié là-bas | Backend déployé le 2026-11-26 ; revérifié en partie seulement (routes publiques, partie de la supervision). App non testée | T | [ ] |
| M7 | Échange et rendement testés depuis l'app avec le wallet intégré sur testnet | Non prouvé | | [ ] |
| M8 | Modèle de menaces interne réaligné sur cette version dans le dépôt du code | Pas fait | | [ ] |
| M9 | Publication de cette révision du modèle de menaces | À faire par le propriétaire | | [ ] |
| M10 | Audit externe du contrat Soroban | Non achevé ([périmètre](audit-scope-tap-to-pay.md)) | Contrat | [ ] |

## Exécutions à l'appui de cette révision (2026-11-26)

| Exécution | Résultat |
| --- | --- |
| Tests du contrat, `7dfeef7` | 33 réussis |
| Reconstruction du contrat | wasm de même SHA-256 que le bytecode déployé sur testnet |
| Contrôles testnet en lecture seule | 19/19 (rapport **public**) |
| Tests unitaires backend | P 2873 réussis, 4 ignorés ; ancien testnet `35ccce7` 2572 réussis, 4 ignorés ; C 2979 réussis, 10 ignorés |
| CI du commit testnet déployé `20a588f` | Lint, types, tests, migrations et build réussis (CI privée) |
| Testnet déployé, après cette relecture | Observabilité § 10 ; ne coche aucune case |
| Tests de l'app (dossiers paiement, échange, Earn, radio) | `0cd5b57` 1167 réussis ; `83ae2a5` 1354 réussis |
| Non exécutés par cette relecture | Tests d'intégration en base, essais sur appareil |

Extraits : `tranche2-security-review-2026-11-26.txt`.

## Signature

Rempli par la personne qui a relu cette liste.

| Champ | Valeur |
| --- | --- |
| Nom | Florian Warther |
| Fonction | COO |
| Date | 2026-11-27 |
| États du code couverts (commits) | backend `20a588f`, application `83ae2a5`, contrat `3b8057c` |
| Réserves | 24 lignes ouvertes. État du 2026-11-26, avant la mise en production du 2026-11-27. Aucun audit externe. |
| Signature | Florian Warther, 2026-11-27 (exemplaire signé conservé par l’équipe) |
