Version publique, sans paramètres d'exploitation. Ne remplace pas un audit externe.

# Checklist de sécurité, tranche 2 (rendement, échanges)

Date de vérification et de signature : 2026-11-23.

Cette checklist porte sur les deux fonctions ajoutées par la tranche 2 : le rendement (dépôt et retrait dans un coffre) et l'échange d'actifs sur Stellar. Une case cochée signifie que la ligne a été vérifiée dans le code et dans l'environnement réel le jour indiqué, avec une preuve conservée dans le suivi interne du projet. Une case vide signifie que le point reste à faire ou à décider.

Les fonctions décrites sont fermées par défaut dans le code. L'état d'ouverture de chaque fonction en production relève de l'exploitation et n'est pas détaillé ici.

## Lignes vérifiées

- [x] **Fermeture par défaut.** Les deux fonctions sont désactivées tant qu'un réglage explicite ne les ouvre pas. Fermées, leurs routes répondent comme si elles n'existaient pas, et aucun secret de fournisseur n'est lu.
- [x] **Secrets jamais exposés.** Aucune clé de fournisseur n'est renvoyée au client ni écrite dans un message d'erreur. Un test vérifie que la clé n'apparaît ni dans le message ni dans le détail d'une erreur.
- [x] **Aucun détail de fournisseur dans les réponses publiques.** Les erreurs renvoyées au client sont génériques (le service est temporairement indisponible) ; le détail reste dans le journal du serveur. Les réponses indiquent seulement le moteur d'exécution réellement utilisé pour un échange (marché direct de Stellar ou routeur tiers). Ce choix est public et assumé.
- [x] **Aucun nombre à virgule flottante sur les montants.** Les montants sont convertis en unités entières minimales et bornés à la plus grande valeur entière sûre.
- [x] **Glissement borné, actifs en liste blanche.** La tolérance de glissement d'un échange est encadrée par le serveur, et seuls les actifs d'une liste blanche sont acceptés.
- [x] **Plafond de paiement appliqué aux dépôts.** Le plafond défini par la politique de paiement s'applique aux dépôts dans le coffre.
- [x] **Authentification et réseau exigés.** Chaque route exige un utilisateur authentifié disposant d'un portefeuille Stellar, et les routes qui préparent un montant sont protégées par un limiteur de débit.
- [x] **Détail des erreurs journalisé côté serveur.** Le code et le détail d'une erreur de fournisseur vont dans le journal du serveur et dans l'outil de suivi d'erreurs, jamais dans la réponse au client.
- [x] **Relecture de la transaction avant signature.** La transaction rendue par le fournisseur de rendement est relue avant d'être signée : source égale au portefeuille de l'utilisateur, une seule opération d'appel de contrat, contrat égal au coffre configuré, fonction limitée au dépôt ou au retrait, montant ou parts égaux à la demande, autorisations limitées au portefeuille et au coffre. Tout ce qui n'est pas reconnu est refusé. La relecture est appliquée à la préparation et à l'envoi, et elle a été confirmée sur de vraies transactions du fournisseur.
- [x] **Limite d'exposition par utilisateur et globale, sur fenêtre glissante.** Ces limites sont obligatoires quand le rendement est ouvert : sans elles, la première requête de rendement est refusée. Le dépôt est compté à l'envoi, y compris pour un dépôt envoyé directement. Le mécanisme est testé en unitaire et en intégration (verrouillage de concurrence, fenêtre glissante, séparation des réseaux).
- [x] **Modèle de menaces de la tranche 2 publié.** Une version sans paramètres d'exploitation a été reportée dans le dépôt public. La relecture humaine est couverte par la signature ci-dessous.

## Ligne non cochée

- [ ] **Rotation et stockage des clés.** La rotation des clés et leur stockage ne sont pas encore prouvés par une vérification. Voir les réserves ci-dessous.

## Signature de la checklist de sécurité

Checklist relue et signée par Florian WARTHER (Tilt Pay) le 2026-11-23, sur la base de la vérification du même jour (état réel de la production et du code, preuves dans le suivi du projet).

Réserves connues à la signature, non couvertes :

- la rotation des clés (secrets du service et clé d'un fournisseur d'échange) n'est pas prouvée ;
- le test sur téléphone avec le fournisseur de signature des portefeuilles (échange, rendement) n'est pas fait : les cycles de test ont utilisé une clé locale ;
- le modèle de menaces interne est à réaligner avec la version publique ;
- le contrat Tap-to-Pay n'a pas d'audit externe achevé.

Signature : Florian WARTHER, 2026-11-23
