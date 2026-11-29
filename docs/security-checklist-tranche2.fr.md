# Checklist de sécurité, tranche 2

Révision du 2026-11-28, **signée le 2026-11-29 avec réserves**, relue contre [`security/threat-model.fr.md`](../security/threat-model.fr.md).
Traduction de [`security-checklist-tranche2.md`](security-checklist-tranche2.md) ; en cas d'écart, la version anglaise
prévaut.

La signature du 2026-11-27 vaut pour une version antérieure, conservée dans l'historique du dépôt public. Cette liste ne
remplace pas un audit externe. Les fichiers de preuves cités ici ne sont pas publiés dans ce dépôt ; ils sont disponibles
sur demande.

## Comment la lire

- `[x]` : vérifié par une revue menée par un assistant de code par IA travaillant pour l'équipe, le 2026-11-26 ou le
  2026-11-28, par lecture du code et, quand des tests ou des lectures publiques sont cités, par leur exécution. Les tests
  backend cités ont été rejoués le 2026-11-28 sur le source de production. Les lignes prouvées par la seule lecture du code
  ou d'un manifeste (V4.3, V4.4, V8.5, X2, X3, X5) ont été relues le 2026-11-28.
- `[ ]` : pas fait, pas prouvé, ou portant encore un point ouvert. **Point ouvert** désigne une faiblesse suivie en privé
  jusqu'à sa correction (règle de publication, modèle de menaces § 0).
- V8.7 repose sur un essai à deux téléphones par un membre de l'équipe, relu sur la chaîne testnet et dans la base du backend.
- V4.8 et M6 reposent sur une déclaration de Florian Warther, sans capture.
- Un `[x]` dit que le contrôle décrit existe et se comporte comme indiqué. Il ne dit pas que le vecteur entier est clos.
- **Où** : **P** backend de production `909f684` ; **T** backend testnet `dfac843` (même arbre source) ; **App** build 148
  de l'application mobile, `5d39d27` ; **Contrat** contrat testnet (wasm `acd620e5…7264`). Aucun contrat Tap-to-Pay n'est
  configuré en production.
- Code, tests et noms de fichiers renvoient à des dépôts privés (accès sur demande). Les preuves publiques sont marquées
  **public**.

## Vecteurs d'attaque officiels

| ID | Vecteur | Parade | Preuve | Où | Statut |
| --- | --- | --- | --- | --- | --- |
| V1.1 | Rejeu | Nonce par payeur strictement croissant dans le contrat | Tests du contrat 33/33 ; simulation **publique** : nonce consommé refusé (`Error(Contract, #5)`), nonce neuf accepté ; 19/19 contrôles en lecture seule | Contrat | [x] |
| V1.2 | Rejeu | Clé d'idempotence et empreinte ; une intention active par source ; une seule intention signée (en cours d'envoi, inconnue ou confirmée) par demande (index uniques) | Code ; `stellar_service.spec.ts`, `stellar_request_squatting.spec.ts` ; passe du 2026-11-28 | P, T | [x] |
| V1.3 | Rejeu | Paiements et activations : enveloppe et hashes enregistrés avant diffusion ; seule l'enveloppe enregistrée est renvoyée ; résultats inconnus réconciliés | Code ; `stellar_service.spec.ts` | P, T | [x] |
| V1.4 | Rejeu, substitution | Seule une signature est acceptée, vérifiée contre la transaction stockée | `stellar_crypto.spec.ts` | P, T | [x] |
| V1.5 | Rejeu | Tous les points liés au rejeu sont clos | Point ouvert | P | [ ] |
| V2.1 | Réentrance | Règle de l'hôte ; nonce écrit avant les appels au jeton | `security.rs`, 5 tests de réentrance, témoin compris | Contrat | [x] |
| V2.2 | Réentrance | Jeton fixé à l'initialisation ; l'instance testnet utilise le contrat d'actif intégré | Contrôle **public** en lecture seule | Contrat | [x] |
| V2.3 | Réentrance | Jeton hostile essayé sur le réseau | Jeton hostile et nouvelles instances du même bytecode sur le testnet, le 2026-11-28 : 53 contrôles sur 53, tout rappel vers l'instance en cours refusé. **Public** : [`923fc134…`](https://stellar.expert/explorer/testnet/tx/923fc1345f5bae5ba33f8536c67e15d82d168ec609c310ad83c6e5d6ccce0071), [`6fcbec27…`](https://stellar.expert/explorer/testnet/tx/6fcbec27abf0cf63e1ca8a81fcd1d19379215cbd364a1ec2bf8073d851476fe5) (note `v2-3-reentrancy-testnet.md`). Réseau public non utilisé | réseau testnet | [x] |
| V3.1 | Débordement | Le contrôle de débordement arrête et annule ; montants `<= 0` refusés ; frais 75–100 pb | Tests du contrat ; simulations **publiques** ; wasm reconstruit au même hash | Contrat | [x] |
| V3.2 | Débordement | Montants entiers bornés à 64 bits signés ; montants envoyés au fournisseur de rendement bornés à l'entier sûr | Code ; `stellar_service.spec.ts` | P, T | [x] |
| V4.1 | Clé Privy | Jetons d'identité RS256 de courte durée, émetteur et audience fixés ; ensemble de clés publié sans matériel privé | `stellar_crypto.spec.ts` ; lecture **publique** de l'ensemble de clés sur les deux environnements | P, T | [x] |
| V4.2 | Rattachement du wallet | Wallet vérifié à l'enregistrement (lié à l'identité Tilt Pay, contrôlé par la personne, sans signataire en plus) | `privy_identity.spec.ts` (4/4) | P, T | [x] |
| V4.3 | Session volée | Le jeton d'identité exige une session valide ; réponse non mise en cache | Code, relu le 2026-11-28 | P | [x] |
| V4.4 | Stockage de la clé | Clé de signature fournie par un gestionnaire de secrets (nom de variable trouvé dans le manifeste de production ; valeur jamais lue) | Manifeste de déploiement, relu le 2026-11-28 | P | [x] |
| V4.5 | Rotation | Rotation exercée et prouvée | Clé d'identité tournée sur le testnet déployé avec une clé jetable, les 28 et 29/11 : un paiement signé après une nouvelle connexion sous la nouvelle clé, puis clé d'origine rétablie (`testnet-identity-rotation-2026-11-29.md`). Retrait de l'ancienne clé non revérifié depuis l'app (`testnet-drills-2026-11-28.md` § 2) | T | [x] |
| V4.6 | Compromission | Procédure de réponse répétée | Répétée en partie sur le testnet déployé, le 2026-11-28 : rail fermé, sessions révoquées, clé remplacée, clé volée refusée par l'ensemble publié. **Non fait :** cache du fournisseur, sessions du fournisseur, revue du registre, information des utilisateurs (`testnet-drills-2026-11-28.md` § 3) | T | [ ] |
| V4.7 | Identifiants applicatifs Privy | Effet d'un vol analysé | Analyse d'après la documentation du fournisseur et le code, 2026-11-28 ; réglages du tableau de bord non lus, rien essayé ; point ouvert | tous | [ ] |
| V4.8 | Récupération | Récupération d'un wallet sur un nouvel appareil testée | Essayée par Florian Warther et fonctionnelle (déclaration du 2026-11-28, sans capture ; environnement non relevé ; `declarations-2026-11-28.md`) | tous | [x] |
| V5.1 | Bridge : webhooks forgés, rejoués, anciens | Signature, dédoublonnage, horodatages anciens refusés | `bridge_webhook.spec.ts` | P, T | [x] |
| V5.2 | Bridge : délai, conflit | Recherche par référence, même clé d'idempotence, pas de second transfert | `bridge_withdrawals.spec.ts` | P, T | [x] |
| V5.3 | Bridge : événements perdus ou en échec | Réconciliation, attente croissante, signalement, rejeu par le personnel | `bridge_withdrawals.spec.ts`, `bridge_webhook_replay.spec.ts` | P, T | [x] |
| V5.4 | Bridge : instructions ou paiement erronés | Instructions inutilisables refusées avant paiement ; paiement exact exigé ; filtre par propriétaire | `bridge_withdrawals.spec.ts` | P, T | [x] |
| V5.5 | Bridge : points restants | Tous les points suivis sur ce vecteur sont clos | Ouvert. L’expurgation des anciens événements fournisseur a tourné en production le 29/11, aucun n’étant encore assez ancien (`prod-bridge-redaction-2026-11-29.md`). Restent : la minimisation des données ; la création de retrait et les webhooks non exercés sur un environnement déployé | P | [ ] |
| V5.6 | Panne Bridge | Exercice de panne sur un environnement déployé | Fournisseur rendu injoignable puis muet sur le testnet déployé, le 2026-11-28 : 503 et 504 avec messages génériques, données stockées toujours servies, reprise. Création de retrait non exercée là ; démonstration locale 154 sur 154 (`testnet-drills-2026-11-28.md` § 1) | T | [x] |
| V6.1 | DeFindex : transaction hostile | Relecture avant restitution et à l'envoi : un appel au coffre configuré, fonction attendue, source et bénéficiaire | `stellar_xdr_guard.spec.ts`, `stellar_defindex_real_xdr.spec.ts` | P, T | [x] |
| V6.2 | DeFindex : autorisations hostiles | Identifiants du wallet, même appel racine, seul sous-appel en liste blanche | `stellar_xdr_guard_minimums.spec.ts` | P, T | [x] |
| V6.3 | DeFindex : erreurs | Délai ferme, erreur générique, clé jamais dans les erreurs, échec fermé sur réponse illisible | `stellar_defi.spec.ts` | P, T | [x] |
| V6.4 | DeFindex : limite de débit | Nouveaux essais bornés sur les appels sans effet | `stellar_defindex_rate_limit.spec.ts` (11/11) | P, T | [x] |
| V6.5 | DeFindex : points restants | Tous les points suivis sur ce vecteur sont clos | Points suivis corrigés en production et dans le build 149 de l'app ; registre Earn réconcilié en production le 2026-11-28 (0 position, aucune erreur) (`prod-reconcile-earn-2026-11-28.md`). Les builds plus anciens n'ont pas les contrôles de l'app | P, App | [x] |
| V6.6 | Panne DeFindex | Indisponibilité démontrée sur un testnet déployé | Fournisseur rendu injoignable puis muet sur le testnet déployé, le 2026-11-28 : le taux répond 502, le relevé garde le prix, alerte ouverte et notifiée, reprise. Préparations de position et de retrait non exercées là ; aucun secours par appel direct du contrat (`testnet-drills-2026-11-28.md` § 1) | T | [x] |
| V7.1 | Front-running SDEX | Minimum reçu signé, appliqué par le réseau | Échec **public** sur testnet [`ca8e6d7a…`](https://stellar.expert/explorer/testnet/tx/ca8e6d7adc5b694c23cfdaf848c6f9bff01f8057214e3ac7cd076bb979c4a817), relu sur Horizon | réseau testnet | [x] |
| V7.2 | Échange altéré ou périmé | Garde serveur à la préparation et à l'envoi, échéance courte, actifs autorisés, frais exacts | `stellar_swap_send_guard.spec.ts` (20/20) | P, T | [x] |
| V7.3 | Échange altéré | L'app relit la transaction avant signature et applique un plancher de minimum | Tests d'échange de l'app | App | [x] |
| V7.4 | Glissement dépassé | Réponse dédiée `SWAP_SLIPPAGE_EXCEEDED` | `stellar_swap_slippage.spec.ts` (5/5) | P, T | [x] |
| V7.5 | SDEX : points restants | Tous les points suivis sur ce vecteur sont clos | Tests d’échange de l’application et `stellar_swap_slippage.spec.ts`, relancés le 2026-11-28 ; diffusion du build non affirmée ; les points propres à l’application restent sous X8 | P `909f684`, App `5d39d27` | [x] |
| V7.6 | Routeur (Stellar Broker) | Exercé de bout en bout et prouvé | **Public** : trois échanges depuis l’application (build 148) sur le réseau public, le 2026-11-27, [`f5fcbc57…`](https://stellar.expert/explorer/public/tx/f5fcbc57597b6af08e8ccc8f8c33ad9f1c847cbb4f9f3e34bf6ea95b64bb97e7), [`5f339dcc…`](https://stellar.expert/explorer/public/tx/5f339dcc121115cc60e05aaa909aba68ec44a8ce9a2e709e751822bd13795df4), [`50911229…`](https://stellar.expert/explorer/public/tx/50911229e9f3a0ce7e2427b446b14811e70bcec53a110d2f63ff723e5dd7f43b), lus sur Horizon le 2026-11-28. Pas sur le testnet (moteur réservé au réseau public) | réseau public | [x] |
| V8.1 | BLE / NFC : observation | La radio ne porte ni clé, ni jeton de session, ni transaction signée | Code ; tests du message radio | App | [x] |
| V8.2 | BLE / NFC : montant altéré | Écart avec la demande du serveur refusé | Tests de l'app (`stellar/tap`) | App | [x] |
| V8.3 | BLE / NFC : demande réutilisée | Expiration serveur ; un règlement par demande | Code ; `stellar_service.spec.ts` | P, T | [x] |
| V8.4 | BLE / NFC : côté payeur | Tous les points suivis côté payeur fermés | Point ouvert. Le Tap-to-Pay a tourné sur le build 149 le 2026-11-28. Une décision plus récente de l'équipe retire l'avertissement et le plafond de montant côté app affichés sans contact NFC vérifié ; ce changement n'est dans aucun build envoyé | App | [ ] |
| V8.5 | BLE / NFC : faux succès | Succès commerçant seulement sur un état rapporté par le serveur | Code (`ReceiveTapToPayScreen`, source du build 148), relu le 2026-11-28 | App | [x] |
| V8.6 | BLE / NFC : imitation, relais, appareil malveillant | Couche de proximité durcie et close | Point ouvert ; l'imitation ou le relais de l'échange radio ne sont pas exclus. Une décision plus récente de l'équipe retire l'avertissement et le plafond côté app ; le plafond par paiement est désormais celui du serveur (relevé le 2026-11-28) | App | [ ] |
| V8.7 | BLE / NFC : appareils | Essai à deux appareils de cette révision | Deux téléphones sur le build testnet 149, le 2026-11-28 : trois paiements confirmés et rapprochés, une demande non payée sans signature (`testnet-tap-to-pay-2026-11-28.md`). Liaison radio (NFC ou Bluetooth) non relevée | | [x] |
| V8.8 | BLE / NFC : consentement du payeur | Le payeur voit le montant et le bénéficiaire lus au serveur, puis confirme par biométrie ou PIN avant tout débit | `SendTapToPayScreen.test.tsx` de l'app, exécuté le 2026-11-28 sur le source du build 148. Aucun essai à deux appareils (V8.7) | App `5d39d27`, P `909f684` | [x] |

## Contrôles transverses

| ID | Contrôle | Preuve | Où | Statut |
| --- | --- | --- | --- | --- |
| X1 | Earn et échanges fermés sans drapeau ; routes fermées en 404 ; la clé du fournisseur de rendement n'est pas lue quand c'est fermé | Code ; `stellar_defi.spec.ts` | P | [x] |
| X2 | Les routes Stellar exigent un compte authentifié du rail ; les routes qui préparent un montant sont limitées en débit | Code (routes et contrôleurs), relu le 2026-11-28. Publics par conception : configuration et ensemble de clés publiques. Les routes de wallet et de migration servent aussi un compte de l'ancien rail pendant sa migration | P | [x] |
| X3 | Erreurs serveur génériques ; détail fournisseur dans les journaux et le suivi d'erreurs | Code (gestionnaire d'exceptions) ; tests ; relu le 2026-11-28 | P | [x] |
| X4 | Tolérance de glissement bornée par le serveur ; actifs en liste blanche seulement | Code ; tests d'échange | P, T | [x] |
| X5 | Le plafond de paiement configuré s'applique aussi aux dépôts de rendement | Code (préparation, et garde de transaction à l'envoi), relu le 2026-11-28 | P | [x] |
| X6 | Pilotes factices Stellar et Bridge refusés en production ; réseau Horizon vérifié avant préparation et envoi | Code | P | [x] |
| X7 | Stockage et rotation prouvés pour **tous** les secrets | Pas fait. Non nommé par un critère de la tranche 2 (lecture de l'équipe) ; une seule clé d'identité tournée, sur testnet (V4.5) | tous | [ ] |
| X8 | Contrôle de présence sur toute action qui déplace des fonds | Point ouvert. Biométrie, sinon PIN de l'app, sur toute action d'argent inventoriée : rétabli dans le source de l'app (4146 tests réussis en local) ; dans aucun build envoyé ; aucun contrôle côté serveur | App | [ ] |

## Supervision et processus

| ID | Point | Preuve | Où | Statut |
| --- | --- | --- | --- | --- |
| M1 | Contrôle de santé planifié avec règles d'alerte, couvert par des tests | Code (planificateur, règles) ; passes unitaires | P, T | [x] |
| M2 | Chemins de supervision ajoutés en tranche 2, couverts par des tests unitaires | Passe unitaire du 2026-11-28 sur le source de production | P, T | [x] |
| M3 | Supervision ajoutée exercée contre le testnet public | Instance locale au source du testnet déployé, vraies transactions testnet, 2026-11-28 (`testnet-monitoring-2026-11-28.md` § 5.1) | instance locale | [x] |
| M4 | Supervision vérifiée sur un testnet déployé, réception des alertes comprise | Partiel : de nombreuses règles déclenchées sur le testnet déployé le 2026-11-28 ; réception des e-mails confirmée par Florian Warther le 2026-11-28 (déclaration, sans capture jointe). Événements du contrat rapprochés de trois paiements de l'app (`testnet-tap-to-pay-2026-11-28.md`). Règle du taux d'échec non prouvée là (`testnet-monitoring-2026-11-28.md` §§ 2 à 6) | T | [ ] |
| M5 | Chaque vecteur officiel du modèle de menaces a au moins une ligne ci-dessus | Ce document | | [x] |
| M6 | Candidat déployé sur testnet et revérifié là-bas | Backend sur testnet au même arbre source que la production ; build testnet 149 de l'app testé par Florian Warther le 2026-11-28 (déclaration, `declarations-2026-11-28.md` ; paiements, échanges et Tap-to-Pay prouvés à part). Les changements postérieurs au build 149 ne sont pas compilés | T | [x] |
| M7 | Échange et rendement testés depuis l'app avec le wallet intégré sur testnet | Un dépôt et un retrait de rendement depuis l'app sur testnet, 2026-11-27 (build de développement) ; trois échanges depuis l'app sur testnet, USDC et XLM dans les deux sens, 2026-11-28 (`testnet-app-swaps-2026-11-28.md`). EURC non essayé | T | [x] |
| M8 | Modèle de menaces interne réaligné sur cette version dans le dépôt du code | Réaligné le 2026-11-28 dans le dépôt de code privé (commit `9d18540`, fusionné sur la branche principale). Les retouches de publication postérieures le même jour n'y sont pas recopiées |  | [x] |
| M9 | Publication de cette révision du modèle de menaces | Publié le 2026-11-28 ([commit `4ff123c`](https://github.com/e2liotp/tiltpayappstellar/commit/4ff123c)) | dépôt public | [x] |
| M10 | Audit externe du contrat Soroban | Non achevé. Prévu avec l'audit de la tranche 3 (architecture, processus de sécurité) ([périmètre](audit-scope-tap-to-pay.md)) | Contrat | [ ] |

## Exécutions à l'appui de cette révision

| Exécution | Date | Résultat |
| --- | --- | --- |
| Tests unitaires et d'intégration backend, source de production | 28/11 | 3161 unitaires réussis, 10 ignorés ; 999 d'intégration réussis, 3 ignorés |
| Tests de l'app, source du build 148 `5d39d27` | 28/11 | 3985 réussis |
| Tests de l'app, révision de release `0b4e487` (sans build, ne coche rien) | 28/11 | 4166 réussis |
| Jeton hostile sur le testnet | 28/11 | 53 sur 53 |
| Supervision sur le testnet déployé et une instance locale | 28/11 | Partielle sur le déploiement (M4) |
| Exercice de rotation et démonstration de panne, en local | 28/11 | 28 sur 28 ; 154 sur 154 |
| Exercices de panne, de rotation et de compromission sur le testnet déployé | 28 et 29/11 | Pannes (V5.6, V6.6) et rotation (V4.5) faites ; compromission partielle (V4.6) |
| Tests du contrat `7dfeef7`, reconstruction, 19 contrôles testnet en lecture seule | 26/11 | 33 réussis ; même bytecode ; 19 sur 19 |
| Tap-to-Pay entre deux téléphones, build 149 sur testnet | 28/11 | 3 paiements confirmés et rapprochés (V8.7) |
| Non exécutés | | Audit externe |

## Signature

Rempli par la personne qui a relu cette liste.

| Champ | Valeur |
| --- | --- |
| Nom | Florian Warther |
| Fonction | COO |
| Date | 2026-11-29 |
| États du code couverts (commits) | backend `909f684`, application `5d39d27` (V8.7 : build 149, `d33a535`), contrat `3b8057c` |
| Réserves | 10 lignes ouvertes, dont deux hors tranche 2 selon la lecture de l'équipe (X7, M10). Aucun audit externe. |
| Signature | Signature apposée sur la version PDF de cette liste (non publiée ici) |
