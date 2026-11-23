Version publique, sans paramètres d'exploitation. Ne remplace pas un audit externe.

# Périmètre d'audit : contrat Soroban Tap-to-Pay

Document préparé pour la tranche 3 de la subvention Stellar (audit de sécurité). Date de rédaction : 2026-11-15. Le code est destiné au réseau principal ; seul un déploiement de test existe aujourd'hui. Les adresses de déploiement, les comptes techniques et les empreintes de build sont communiqués aux auditeurs par un canal privé et ne figurent pas ici.

## 1. Objet

Le contrat règle un paiement Tap-to-Pay en USDC sur Stellar. Il ne fait que le règlement : à chaque paiement, il débite le payeur, crédite le destinataire du montant net et crédite un compte collecteur du frais de service. Il ne détient jamais de jeton : les transferts vont directement du payeur vers le destinataire et le collecteur, et aucune fonction ne permet de sortir des fonds du contrat.

Le contrat est écrit en Rust avec le SDK Soroban (version 28), sans autre dépendance de production. Le profil de release active les contrôles de débordement arithmétique et l'arrêt sur erreur fatale.

Hors périmètre : l'application mobile, le serveur, les échanges Bluetooth et NFC, la signature des portefeuilles, les intégrations de rendement et de conversion fiat. Le serveur n'est cité que pour les hypothèses d'intégration qui touchent le contrat.

## 2. Composants du contrat

Cinq fonctions publiques :

| Fonction | Rôle | Garantie attendue |
| --- | --- | --- |
| `initialize` | Fixe une seule fois l'administrateur, le jeton, le collecteur et le taux de frais | Ne peut s'exécuter qu'une fois ; exige la signature de l'adresse d'administration passée en argument ; taux de frais validé ; état d'initialisation écrit d'un bloc |
| `pay` | Règle un paiement du payeur vers le destinataire et le collecteur, et rend le frais | Exige la signature du payeur ; montant strictement positif ; payeur différent du destinataire ; contrat initialisé ; nonce strictement croissant par payeur ; frais calculé par division entière vers le bas, de sorte que net plus frais égale le montant brut ; un seul événement de paiement |
| `set_fee_bps` | Modifie le taux de frais | Réservée à l'administrateur ; taux toujours dans les bornes du contrat |
| `fee_bps` | Lit le taux de frais courant | Lecture seule |
| `last_nonce` | Lit le dernier nonce accepté pour un payeur | Lecture seule ; zéro si aucun |

Il n'existe pas de fonction de mise à jour du code, de changement d'administrateur, de changement de collecteur ou de jeton, ni de pause.

Stockage : la configuration (administrateur, jeton, collecteur, taux de frais) est dans le stockage d'instance ; le dernier nonce de chaque payeur est dans le stockage persistant, avec une durée de vie prolongée à chaque paiement. Aucun stockage temporaire.

Événement : un événement `payment` (payeur, destinataire, montant brut, frais, nonce) est publié à la fin de chaque paiement réussi. Les deux transferts du jeton produisent leurs propres événements.

Erreurs propres au contrat : déjà initialisé, non initialisé, montant invalide, paiement entre mêmes parties, nonce invalide, frais invalide. Les échecs du jeton (solde insuffisant, ligne de confiance absente, adresse gelée) sont des erreurs de l'hôte propagées depuis l'appel au jeton, pas des erreurs du contrat.

## 3. Hypothèses de menace et de confiance

| Rôle | Pouvoir réel | Hypothèse |
| --- | --- | --- |
| Administrateur | Seulement régler le taux de frais dans les bornes du contrat. Ne peut ni déplacer de fonds, ni changer collecteur, jeton ou administrateur, ni mettre à jour le code | Sa clé est protégée ; une gouvernance renforcée est à définir avant le réseau principal |
| Collecteur de frais | Reçoit le frais à chaque paiement où il est non nul | Son compte peut recevoir l'USDC |
| Payeur | Signe chaque paiement, choisit le destinataire, le montant et le nonce | Reste maître de ses fonds : aucune pré-approbation ni allocation |
| Destinataire | Aucun pouvoir ; n'authentifie rien | Toute adresse sauf le payeur |
| Émetteur de l'USDC | Hors contrat : peut geler ou récupérer des fonds selon les propriétés de l'actif | Le contrat s'en remet entièrement au jeton configuré |
| Soumetteur de transaction | Peut soumettre une transaction signée par le payeur, y compris par prise en charge des frais | Hors contrat |
| Serveur Tilt Pay | Prépare l'invocation du paiement que le payeur signe | De confiance pour ce que le payeur signe ; ce n'est pas une garantie du contrat |

Menaces considérées : rejeu ou réordonnancement de paiements, usurpation de signature, contournement du contrôle d'accès des fonctions d'administration, manipulation des frais entre signature et exécution, erreurs d'arithmétique, indisponibilité par archivage de l'état, comportement d'un jeton ou d'adresses de type contrat, perte de fonds envoyés au contrat lui-même.

## 4. Ce que l'audit doit couvrir

1. **Autorisations.** Que la signature du payeur porte bien sur l'invocation et sur les sous-appels de transfert ; qu'un changement de frais entre simulation et exécution fait échouer la transaction au lieu de modifier le débit ; que seul l'administrateur modifie les frais ; contrôle d'accès à l'initialisation.
2. **Appels externes et réentrance.** Ordre vérifications, effets, interactions ; comportement de l'hôte face à un payeur ou destinataire de type contrat de compte, et face à un jeton non standard.
3. **Arithmétique.** Calcul du frais, arrondis, valeurs extrêmes, montants infimes, bornes réelles des montants de l'USDC.
4. **Nonces.** Monotonie, indépendance entre payeurs, valeurs extrêmes, séparation entre contrats et réseaux, comportement face aux paiements en file ou hors ligne.
5. **Durée de vie et archivage.** Prolongation du stockage d'instance et des nonces, conséquences d'une entrée expirée, adéquation des durées au réseau principal.
6. **Frais et collecteur.** Bornes des frais, effets d'un collecteur qui ne peut plus recevoir, absence de journal des changements de frais.
7. **Jeton.** Validation de l'adresse du jeton, conformité à l'interface standard, effets d'un jeton à frais ou à solde variable, dépendance à l'émetteur.
8. **Événements.** Exactitude et complétude pour un indexeur.
9. **Gouvernance et évolution.** Pertinence d'une rotation d'administrateur ou de collecteur, d'une pause, d'un délai sur les changements de frais, d'un constructeur à initialisation atomique.
10. **Reproductibilité du build.** Épinglage de la chaîne d'outils, métadonnées de build recommandées pour le réseau principal.
11. **Tests.** Tests supplémentaires attendus (propriétés, avance de ledger, jeton hostile, collecteur en échec) et format de livraison des résultats.

Le serveur qui construit l'invocation du paiement n'est dans le périmètre que si les auditeurs le demandent.

## 5. État des tests

Sur le code soumis à l'audit : **12 tests de comportement, tous passés** (aucun échec, aucun ignoré). Couverture de lignes mesurée à environ 99 % ; la seule ligne non couverte est du code généré. La couverture de branches n'est pas instrumentée.

Les 12 tests : `pay_splits_net_and_one_percent_fee`, `fee_is_correct_for_every_bps_and_amount`, `zero_fee_makes_no_collector_transfer`, `replayed_or_stale_nonce_is_rejected`, `nonces_are_independent_per_payer`, `rejects_non_positive_amount_and_self_payment`, `failed_transfer_does_not_burn_the_nonce`, `payment_event_is_published`, `initialize_only_once_and_caps_fee`, `uninitialized_contract_refuses_everything`, `admin_updates_fee_within_cap`, `payer_must_authorize`.

Une version corrigée du contrat, non déployée, porte la suite à **19 tests, tous passés** : sept tests s'ajoutent, sur les autorisations sans simulation d'autorisation globale, l'ordre des contrôles à l'initialisation, les bornes de frais, la prolongation de durée de vie, la validation du destinataire et la borne des nonces. Le déploiement de cette version sur le réseau principal reste à décider.

Limites des tests actuels : les tests de succès simulent les autorisations globalement ; aucun test de fuzz ou de propriétés ; aucun jeton hostile ; les contrôles de style et d'analyse de dépendances n'ont pas été lancés. Un build complet à partir de zéro n'a pas été refait, et un build reproductible indépendant n'a pas été tenté.

## 6. Ce que ce document ne dit pas

Les points ouverts connus de l'équipe sont transmis aux auditeurs sous embargo, sans être publiés. Ce document ne remplace pas l'audit externe, qui n'est pas achevé.
