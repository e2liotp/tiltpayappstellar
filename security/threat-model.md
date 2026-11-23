# Modèle de menaces : rail Stellar de Tilt Pay

État au 2026-11-23. Version publique, rédigée à partir de l'analyse interne du code du rail Stellar. Elle décrit ce que le
système fait aujourd'hui, pas ce que nous voudrions qu'il fasse : chaque mesure citée existe dans le code, et chaque ligne
garde un risque résiduel quand il en reste un, formulé de façon générale.

Ce document n'est **pas** une attestation de sécurité. Il ne remplace ni un audit externe, ni la revue de sécurité qui
précède chaque mise en production. Les paramètres d'exploitation (seuils, limites, durées, hébergement) n'y figurent pas
volontairement : ils sont traités dans des documents internes.

## 1. Périmètre

Dans le périmètre :

- l'application mobile Tilt Pay sur le rail Stellar ;
- l'API Tilt Pay, pour les parties Stellar, Bridge et connexion Apple / Google ;
- les wallets Stellar intégrés fournis par **Privy** ;
- le compte **sponsor** (réserves et frais réseau payés pour l'utilisateur, enveloppes *fee bump*) ;
- le contrat Soroban **Tap-to-Pay** ;
- le rendement **Earn**, par des coffres **DeFindex** ;
- les échanges d'actifs : marché direct de Stellar (SDEX) et routeur tiers **Stellar Broker** ;
- les lignes de confiance sponsorisées ;
- les comptes virtuels et les retraits via **Bridge** ;
- la connexion **Apple / Google** avec défi PIN et connexion sans PIN.

Hors périmètre : le rail historique et sa migration vers Stellar, la plateforme B2B et le SDK, le détail de l'hébergement et
de l'exploitation, la sécurité propre de Privy, Bridge, DeFindex, Stellar Broker et du réseau Stellar.

## 2. Actifs

| Actif | Où il vit | Effet d'une compromission |
| --- | --- | --- |
| Fonds USDC des utilisateurs | Comptes Stellar des utilisateurs (wallets Privy, non-custodial) | Perte directe pour l'utilisateur |
| Parts Earn des utilisateurs | Coffre DeFindex, au nom du wallet de l'utilisateur | Perte si le coffre ou sa stratégie est touché |
| Clé qui atteste l'identité des utilisateurs auprès de Privy | Gestionnaire de secrets, mémoire de l'API | Ouverture d'une session de signature au nom d'un utilisateur (voir § 4.3) |
| Clé du compte sponsor | Gestionnaire de secrets, mémoire de l'API | Vol du XLM du sponsor ; signature d'enveloppes de frais ; aucun pouvoir sur l'USDC des utilisateurs |
| Clé administrateur du contrat Tap-to-Pay | Hors de l'API | Modification des frais du contrat, dans les bornes fixées par le contrat |
| Comptes collecteurs de frais | Seules leurs adresses sont connues de l'API | Les clés ne sont pas dans l'API : l'API ne peut pas dépenser ces frais |
| Clés d'API des fournisseurs | Gestionnaire de secrets | Appels en notre nom, quota épuisé, lecture de données clients (Bridge) |
| Clé publique de vérification des webhooks Bridge | Configuration de l'API | Intégrité des événements de dépôt et de retrait |
| Sessions, PIN, secrets d'appareil | Appareil de l'utilisateur, base de l'API (hachés) | Prise de contrôle du compte et, par ce biais, du wallet |
| Intentions de paiement et enveloppes signées | Base de données de l'API | Rejeu ou double envoi si l'idempotence casse |
| Données personnelles (téléphone, identité vérifiée chez Bridge, e-mail Apple / Google) | Base de l'API, Bridge | Fuite de données personnelles |
| Disponibilité des activations, paiements, échanges, Earn et Tap-to-Pay | API, sponsor, Horizon, Soroban RPC | Utilisateurs bloqués |

## 3. Frontières de confiance

```
                 (1) TLS + session Tilt Pay
  App mobile  ─────────────────────────────►  API Tilt Pay  ──(4)──►  Stellar (Horizon, Soroban RPC)
   │   │                                       │  │  │  │
   │   └─(3) SDK Privy : signature du hash     │  │  │  └──(5)──►  DeFindex (transaction préparée par un tiers)
   │                                           │  │  └─────(6)──►  routeur d'échange (devis et transaction tierce)
   └─(8) jeton d'identité Apple / Google ─────►│  └────────(2)──►  Privy (API serveur)
                                               └───────────(7)◄─►  Bridge (API + webhooks signés)
```

| # | Frontière | Ce qui n'est pas digne de confiance |
| --- | --- | --- |
| 1 | App ↔ API | Tout ce que l'app envoie : montants, adresses, signatures, en-têtes |
| 2 | API ↔ Privy | Les réponses de Privy sont crues pour l'identité du wallet, sous contrôle de l'API |
| 3 | App ↔ Privy | L'app ne fait signer que des hashes qu'elle a recalculés à partir de la transaction décodée |
| 4 | API ↔ Stellar | Les données du réseau sont publiques ; le réseau visé est revérifié |
| 5 | API ↔ DeFindex | **La transaction rendue par DeFindex est traitée comme hostile** jusqu'à relecture complète |
| 6 | API ↔ routeur d'échange | Le devis est informatif ; une transaction construite par le routeur est relue comme si elle était hostile |
| 7 | API ↔ Bridge | Les webhooks ne sont acceptés que signés ; les instructions de financement sont relues |
| 8 | App ↔ Apple / Google ↔ API | Le jeton d'identité est vérifié côté serveur (émetteur, audience, nonce, usage unique) |

Principe de base : l'app ne parle qu'à l'API, sauf pour deux choses qui ne peuvent pas passer par elle : la signature dans
le SDK Privy et la connexion Apple / Google. Seule l'API appelle Stellar, DeFindex, le routeur d'échange et Bridge. Tilt Pay
ne détient pas les clés des wallets des utilisateurs ; le § 4.3 précise la limite de cette affirmation.

## 4. Menaces par composant (STRIDE)

S = usurpation, T = altération, R = répudiation, I = divulgation, D = déni de service, E = élévation de privilège.

### 4.1 Application mobile

| | Menace | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| T | Un serveur compromis ou une attaque réseau fait signer à l'utilisateur une transaction autre que celle affichée | L'app décode la transaction avec le réseau **configuré dans l'app**, contrôle opérations, montants, destinataires, contrat et frais, puis recalcule le hash qu'elle fait signer. Une enveloppe *fee bump* présentée à la signature est refusée | La qualité du contrôle dépend des règles de l'inspecteur ; l'utilisateur ne voit pas la transaction brute |
| S | Vol de l'appareil déverrouillé | PIN demandé pour les actions qui déplacent de l'argent ; contrôle biométrique ou code du téléphone avant la connexion sans PIN | Un appareil déverrouillé avec une session ouverte reste puissant ; certaines preuves de présence ne sont vérifiables que côté app |
| I | Secrets d'appareil ou jetons lus sur un appareil compromis | Secret d'appareil rangé dans le trousseau système ; jetons de session à durée limitée | Un appareil modifié (root, jailbreak) n'est pas couvert |
| T | App modifiée ou pilotée par un script | Attestation d'appareil disponible ; toutes les règles métier sont refaites côté serveur | La sécurité repose d'abord sur les contrôles serveur |

### 4.2 API Tilt Pay (règles communes)

| | Menace | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| E | Un utilisateur agit sur l'intention, la demande de paiement ou le wallet d'un autre | Toutes les lectures et écritures sont filtrées par utilisateur et par réseau ; le statut d'une demande est réservé au marchand ; la lecture par référence courte ne rend ni marchand, ni adresse, ni intention | Une référence courte est devinable par essais lents : elle ne révèle que montant et état, et les routes sont limitées par utilisateur |
| E | Un compte d'un autre rail ou non vérifié appelle les routes Stellar | Les routes exigent un compte du rail Stellar, authentifié, derrière un drapeau d'ouverture | |
| T | Double paiement après une erreur réseau ou un double clic | Clé d'idempotence obligatoire avec empreinte de la demande (conflit si la même clé porte une autre demande) ; une seule intention active par compte source ; enveloppe signée et hashes enregistrés **avant** la diffusion ; reprise de la même enveloppe | |
| T | Le client remplace la transaction à soumettre | Le client n'envoie qu'une signature ; l'API vérifie qu'elle signe le hash de la transaction **stockée** pour ce signataire | |
| T | Montant mal arrondi ou dépassement de capacité | Montants en chaînes décimales, calculs en entiers (unité minimale du réseau), précision bornée ; plafond par paiement configurable ; une valeur de plafond illisible bloque tout (échec fermé) | Sans plafond configuré, il n'y a pas de limite par paiement : le plafond fait partie des contrôles à vérifier avant chaque ouverture |
| S | Paiement vers un compte technique (émetteur de l'actif, sponsor) ou vers soi-même | Refusé ; un compte technique ne peut pas être enregistré comme wallet | |
| T | Horizon pointé sur un autre réseau | Le réseau annoncé par Horizon est comparé à celui configuré avant préparation et soumission ; le pilote factice est refusé en production | |
| D | Abus d'appels coûteux | Limiteurs par utilisateur, plus stricts sur les routes qui préparent un montant, et par IP sur les routes publiques | Les limiteurs par IP supposent que l'IP du client est bien restituée derrière le proxy : contrôle d'exploitation |
| I | Fuite d'un détail interne ou d'un nom de fournisseur dans une erreur | Erreurs 5xx génériques côté client ; détail fournisseur seulement dans les journaux et le suivi d'erreurs ; configuration publique limitée à des valeurs publiques | |
| R | Contestation d'un paiement | Hash de la transaction intérieure et de l'enveloppe conservés ; historique tiré du ledger, dédupliqué par opération | Pas de journal d'audit signé côté serveur ; le ledger Stellar fait foi |

### 4.3 Privy (identité et wallets)

| | Menace | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| S | Un utilisateur enregistre le wallet de quelqu'un d'autre, ou un wallet que Tilt Pay ou un tiers peut signer | L'API retrouve l'utilisateur Privy par un identifiant propre à Tilt Pay et exige un wallet Stellar Privy lié à cet identifiant, **non délégué, non importé, signable par l'utilisateur, sans signataire additionnel, non archivé**, dont l'adresse correspond ; aucune adresse déclarée par l'app n'est crue | Dépend de l'exactitude des champs renvoyés par Privy |
| S / E | Compromission de la clé qui atteste l'identité des utilisateurs auprès de Privy | Clé hors du code, jeton d'attestation de courte durée, émetteur et audience fixés, rotation avec anciennes clés publiques seulement ; l'ensemble de clés publié ne contient jamais de matériel privé | **Risque structurel.** Avec l'authentification personnalisée de Privy, le détenteur de cette clé pourrait demander des signatures au nom d'un utilisateur. « Non-custodial » vaut tant que cette clé et l'API qui la détient ne sont pas compromises. Durcissement continu : protection renforcée de la clé, surveillance des émissions anormales |
| S | Session Tilt Pay volée utilisée pour obtenir une attestation de wallet | L'obtention exige une session valide ; réponse non mise en cache | La sécurité du wallet est celle de la session Tilt Pay ; couper la session n'invalide pas une session Privy déjà ouverte |
| T | Ensemble de clés publiques servi altéré | Public, en lecture seule, sous TLS, limité par IP | |
| D | Privy indisponible | Aucune signature possible pendant la panne | Pas de chemin de secours (attendu pour un wallet non-custodial) |

### 4.4 Sponsor et enveloppes *fee bump*

Le sponsor paie les réserves (création du compte, lignes de confiance) et les frais réseau. Il n'est jamais ajouté comme
signataire du compte de l'utilisateur.

| | Menace | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| E | Le sponsor obtient un pouvoir sur le compte de l'utilisateur | Création sponsorisée par le mécanisme natif de parrainage des réserves, sans ajout de signataire ; l'app vérifie les opérations avant de signer | |
| T | Une route d'envoi sert de relais gratuit pour n'importe quelle transaction payée par le sponsor | Avant l'enveloppe, la transaction est relue par une garde propre à chaque usage (Earn, échange, ligne de confiance) ; signature de la source vérifiée ; enveloppes déjà *fee bump* refusées ; frais plafonnés par transaction | Chaque envoi coûte des frais au sponsor, dans la limite du plafond ; les envois sont aussi limités par utilisateur |
| D | Épuisement du XLM du sponsor (inscriptions en masse, envois répétés, réserves bloquées) | Inscription derrière un code à usage unique et des garde-fous d'inscription ; liste d'autorisation possible ; plafonds de frais ; surveillance du solde, des échecs d'enveloppes et de la consommation de frais, avec alerte | Le sponsor reste une ressource limitée : un sponsor vide bloque activations, paiements, échanges et Earn. La surveillance se met en service progressivement |
| D | Une activation de wallet préparée puis abandonnée retarde les autres activations (le sponsor est compte source de toutes) | Durée de vie courte pour les activations non signées ; libération d'un créneau périmé ou de sa propre activation non signée ; nombre de tentatives par utilisateur borné ; une transaction déjà soumise n'est jamais libérée | Retard temporaire possible pour d'autres utilisateurs |
| D | Conflits de séquence entre les transactions que le sponsor signe comme source | Réservation de source pour les intentions | Échec transitoire possible sous charge, sans effet sur les fonds |
| I | Fuite de la clé du sponsor | Secret hors du code, jamais renvoyé | Le XLM du sponsor serait perdu ; pas d'impact sur l'USDC des utilisateurs |

### 4.5 Contrat Soroban Tap-to-Pay

Un Tap-to-Pay est un seul appel de contrat : le contrat prélève des frais plafonnés à 1 % et verse le reste au marchand dans
la même transaction. Le contrat ne détient jamais de fonds.

| | Menace | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| S | Débit d'un payeur sans son accord | Signature du payeur exigée par le contrat ; l'app vérifie contrat, fonction et arguments avant de signer ; un changement de frais entre simulation et exécution fait échouer la transaction plutôt que de débiter davantage (testé sans contournement d'autorisation) | |
| T | Rejeu d'un paiement | Nonce strictement croissant par payeur, borné dans le temps ; un transfert échoué ne consomme pas le nonce ; côté API, une seule intention active par payeur | Le nonce est dérivé de l'horloge : sûr tant qu'une seule intention est active par payeur |
| E | Frais excessifs | Bornes de frais vérifiées à l'initialisation et à chaque modification ; arrondi vers le bas | La clé administrateur peut modifier les frais dans les bornes, sans délai ni préavis |
| E | Prise de contrôle à l'initialisation | Initialisation unique, signée par l'administrateur déclaré | L'initialisation doit suivre le déploiement sans délai (idéalement dans la même transaction), avec vérification de l'état avant publication de l'adresse |
| T | Bogue du contrat | Tests de frais, de nonce, de montants invalides et d'autorisations ; dossier de périmètre préparé pour un audit externe | **Pas d'audit externe achevé à ce jour.** Pas de fonction de mise à jour : une correction impose un nouveau déploiement et une nouvelle adresse |
| D | Soroban RPC indisponible ou simulation refusée | Erreur claire côté API ; sans contrat configuré, repli sur deux paiements classiques dans une transaction atomique | |

### 4.6 Earn (coffres DeFindex)

Le coffre prépare la transaction de dépôt ou de retrait ; l'utilisateur la signe dans l'app ; l'API la soumet sous enveloppe
du sponsor. Tout est fermé par défaut.

| | Menace | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| T | Fournisseur compromis ou erroné : autre contrat, autre bénéficiaire, montant gonflé, opération en plus | Garde **avant** de rendre la transaction à l'app, et de nouveau à l'envoi : enveloppe classique uniquement, source = wallet, une seule opération d'appel de contrat, contrat = coffre configuré, fonction attendue, arguments attendus, montant ou parts égaux à la demande, bénéficiaire = wallet, minimums de protection de glissement strictement positifs et cohérents avec la tolérance ; tout écart est refusé ; rejouée sur de vraies transactions du fournisseur ; l'app refait le contrôle avant de signer | La garde ne couvre que ce qu'elle sait lire : un changement de format du fournisseur provoque un refus, pas une acceptation |
| E | Autorisations Soroban pour un autre compte ou un autre contrat | Chaque entrée d'autorisation est relue : identifiants = wallet, appel racine = coffre configuré, sous-appels limités à un transfert attendu ; toute variante inconnue est refusée | On fait confiance au code du coffre configuré et à ceux qui peuvent le mettre à jour |
| D / T | Dépôts répétés au-delà de l'exposition voulue au coffre | Plafonds sur fenêtre glissante, par utilisateur et globaux, obligatoires quand Earn est ouvert ; comptés sous verrou, **y compris** pour un dépôt envoyé directement à la route d'envoi | |
| T | Dépôt d'un montant différent de celui préparé | Le montant relu à l'envoi est borné par le plafond de paiement et les plafonds d'exposition | |
| I | Clé d'API du fournisseur divulguée | Gestionnaire de secrets ; jamais renvoyée ni journalisée (testé) ; lue seulement quand Earn est ouvert | |
| D | Fournisseur indisponible ou limitant le débit | Valeurs lues mises en cache brièvement ; erreurs génériques sans nom de fournisseur | Fonction dégradée pendant la panne |
| T | Risque du coffre lui-même (stratégie, oracle, contrat) | Plafonds d'exposition | Risque de marché et de contrat **porté par l'utilisateur** ; à expliquer dans l'app |

### 4.7 Échanges d'actifs (SDEX et routeur tiers)

L'échange passe par le marché direct de Stellar (la transaction est construite par Tilt Pay) ou par un routeur tiers (la
transaction est construite par le routeur). Le serveur choisit le moteur par demande ; en cas d'incertitude, il retient le
marché direct. Les frais de service sont perçus par une transaction vérifiée.

| | Menace | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| T | Routeur compromis ou erroné renvoie une transaction piégée (autre destinataire, autre actif, plusieurs opérations, appel de contrat) | Garde relue à la préparation **et** à l'envoi, puis par l'app avant de signer : une seule opération d'échange du wallet vers lui-même, actifs autorisés, minimum reçu strictement positif, durée de validité courte ; plusieurs transactions et routes passant par des contrats refusées ; le serveur ne signe jamais une transaction du routeur | La garde refuse ce qu'elle ne sait pas lire : une évolution du routeur peut dégrader la fonction, sans la rendre dangereuse |
| T | Devis trompeur | Le montant réellement échangé est celui de la transaction relue, pas du devis ; actifs en liste blanche, paire identique refusée, glissement borné | Le prix proposé par un marché peu liquide peut être mauvais : risque de marché porté par l'utilisateur |
| T | Contournement ou altération des frais de service | La garde exige la transaction de frais quand ils sont dus, refuse tout montant différent du calcul attendu et toute seconde transaction non due | La perception de frais en deux transactions peut échouer partiellement : risque de perte de revenu, surveillé, sans effet sur les fonds de l'utilisateur |
| S / E | Co-signature du sponsor détournée (ligne de confiance sponsorisée) | La transaction est relue avant la co-signature : exactement trois opérations (ouverture et fermeture du parrainage, création de la ligne de confiance), actif autorisé seulement | |
| I | Clé d'accès au routeur divulguée | Lue côté serveur seulement, jamais envoyée à l'app, jamais journalisée ni renvoyée dans une erreur (testé) ; rotation prévue | La clé transite dans une connexion sortante vers le routeur : elle est traitée comme exposée à ce fournisseur |
| T | Dépendance logicielle tierce | Le client logiciel du routeur n'est pas utilisé pour signer ni exécuter ; relecture statique préalable de tout paquet tiers avant adoption ; versions épinglées | |
| D | Abus d'échanges pour consommer le XLM du sponsor | Limiteurs par utilisateur ; plafonds de frais par transaction | Risque géré par la surveillance du sponsor (voir § 5) |
| D | Routeur indisponible ou refus avant signature | Repli automatique sur le marché direct avant toute signature ; erreurs génériques | |

### 4.8 Bridge (comptes virtuels et retraits)

| | Menace | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| S | Webhook forgé (faux dépôt, faux statut de retrait) | Signature asymétrique sur horodatage et corps brut, clé publique propre au point de réception, tolérance de dérive d'horloge bornée ; événements enregistrés durablement par identifiant puis appliqués par un worker | |
| T | Instructions de financement d'un retrait détournées (autre réseau, autre devise, mémo, autre montant) | Refus si le rail n'est pas Stellar, si la devise diffère, si un mémo est exigé, si le montant diffère de la demande ; minimum de retrait | L'adresse de financement vient de Bridge : on lui fait confiance |
| E | Retrait vers le compte bancaire d'un autre | Compte bancaire et retrait filtrés par propriétaire ; clé d'idempotence obligatoire | |
| I | Données d'identité et bancaires | Stockées chez Bridge ; l'API ne garde que des références | Les réponses de Bridge transitent par l'API |
| D | Bridge indisponible | Webhooks rejoués par Bridge ; rejeu manuel d'un événement bloqué par le personnel habilité | |

### 4.9 Connexion Apple / Google par défi

| | Menace | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| S | Jeton d'identité volé ou rejoué | Signature, émetteur, audience vérifiés ; nonce obligatoire ; **chaque jeton accepté une seule fois** | |
| S | Accès à un compte par un e-mail recyclé ou relais | Identité = (fournisseur, identifiant stable du fournisseur), jamais l'e-mail ; pas de fusion de comptes | |
| E | Compte social sans téléphone vérifié qui reçoit un wallet | Téléphone vérifié et PIN obligatoires avant tout wallet ; contrainte appliquée aussi par la base | |
| S | Deviner le PIN derrière un défi | Jeton de défi de courte durée, **à usage unique, consommé même si le PIN est faux**, lié à l'appareil ; plafonds de tentatives | |
| S | Connexion sans PIN depuis un appareil non autorisé | Fonction fermée par défaut ; exige un appareil déjà de confiance, non révoqué, et son secret d'appareil ; nouvel appareil signalé au compte | La preuve de présence (biométrie, code) n'est vérifiable que dans l'app pour l'un des deux fournisseurs ; le secret d'appareil devient alors un facteur unique |
| R / D | Abus du point d'entrée | Événements de sécurité sur jeton rejoué ou invalide (agrégés), verrou d'entrée activable, drapeau d'arrêt vérifié avant limiteurs et validation | |
| I | Énumération des comptes | Réponses génériques, sans distinction « identité inconnue » / « jeton invalide » | |

## 5. Risques résiduels prioritaires (formulation générale)

1. **Confiance dans la clé d'attestation d'identité auprès du fournisseur de wallets** (§ 4.3) : c'est la limite réelle du
   caractère non-custodial. Sa protection et la surveillance de son usage sont un chantier continu.
2. **Le sponsor est une ressource limitée** (§ 4.4, 4.7) : épuisement du XLM, retards d'activation, conflits de séquence. La
   surveillance existe et se met en service.
3. **Contrat Tap-to-Pay sans audit externe achevé** (§ 4.5) : l'audit est préparé ; la gouvernance de la clé administrateur et
   l'initialisation atomique sont des points d'exploitation à tenir.
4. **Confiance dans les tiers qui préparent des transactions** (§ 4.6, 4.7) : les gardes refusent plutôt qu'elles n'acceptent,
   mais le comportement du code des coffres et des routeurs n'est pas sous notre contrôle.
5. **Contrôles de présence côté appareil** (§ 4.1, 4.9) : une partie de la sécurité de la connexion sans PIN repose sur
   l'appareil de l'utilisateur.
6. **Observabilité** : pas de journal d'audit signé ni de collecte centrale complète des journaux ; les alertes sur les chemins
   critiques sont en cours de mise en service.

## 6. Hypothèses

- Privy applique bien les politiques de wallet qu'il annonce (wallet non délégué, pas de signataire additionnel).
- Les coffres configurés pour Earn, et la façon dont ils peuvent être mis à jour, ont été revus avant l'ouverture de la fonction.
- L'app mobile livrée contient l'inspecteur de transactions et refuse ce qu'il ne reconnaît pas.
- Les secrets ne sont lisibles que par l'API en exécution et par les personnes chargées de l'exploitation.
- La clé administrateur du contrat Tap-to-Pay est conservée hors de l'API.
- Chaque fonction sensible reste fermée par défaut tant qu'elle n'a pas été relue et ouverte explicitement.

## 7. Tenue du document

Ce modèle est mis à jour à chaque nouveau fournisseur, nouvelle route qui prépare ou soumet une transaction, nouveau secret, ou
changement de valeur par défaut d'une fonction sensible. Un défaut de sécurité découvert est corrigé avant d'être décrit ici.
