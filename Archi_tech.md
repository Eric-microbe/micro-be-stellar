# Architecture Micro BE × Stellar

## Contexte

Micro BE opère un réseau de bornes connectées de distribution d'eau et d'électricité dans les ports de plaisance français : **11 ports déployés, 925 bornes en production** (dont Ajaccio 250, Sainte-Maxime 200, Solenzara 110), plus 4 ports (~510 bornes) en pipeline signé. Le système de crédits actuel repose sur des cartes RFID Mifare.

Problèmes que l'intégration Stellar résout :

| Problème | Impact aujourd'hui | Réponse on-chain |
|----------|--------------------|------------------|
| **Fraude par clonage de cartes** | Les cartes Mifare 13.56 MHz sont clonables avec des lecteurs bon marché ; fraude estimée à ~8% du volume (~385 K€/an sur le réseau) | Les soldes vivent on-chain, mintés et brûlés uniquement par le contrat CreditManager. Rien à cloner |
| **Dépendance à la capitainerie** | Recharger ses crédits impose de passer par la capitainerie | Le plaisancier achète ses crédits 24/7 depuis la PWA, paiement CB, crédits dans son wallet en quelques secondes |
| **Pas de trace infalsifiable** | Les relevés de consommation vivent dans des logs serveur modifiables | Chaque achat, consommation et remboursement émet un event on-chain horodaté |

L'infrastructure existante (bornes, réseau Zigbee, serveur local Synport) n'est pas modifiée : la solution développée sur Stellar se branche sur l'API Micro BE existante.

---

## Vue d'ensemble

```mermaid
graph TB
    subgraph Plaisancier
        PHONE[Smartphone]
    end

    subgraph Auth["Authentification"]
        PK[Passkeys<br/>Face ID / empreinte]
        PR[Privy<br/>email / téléphone]
    end

    subgraph Frontend
        PWA[PWA Plaisancier<br/>Next.js + React]
        DASH[Dashboard Capitainerie<br/>Next.js + shadcn/ui]
    end

    subgraph Backend["Backend API (Node.js)"]
        API[API Gateway]
        MW[Middleware IoT]
    end

    subgraph Stellar["Réseau Stellar"]
        CM[CreditManager<br/>Smart Contract Soroban]
        WATER[WATER par port<br/>Classic Asset + SAC]
        ELEC[ELEC par port<br/>Classic Asset + SAC]
        EURC[EURC / USDC<br/>on/off-ramp]
    end

    subgraph OnRamp["On/Off-Ramp (redondant)"]
        BR[Bridge by Stripe<br/>SEPA principal - EURC]
        MR[Mercuryo<br/>Fallback CB - USDC]
    end

    subgraph MicroBE["Infra Micro BE (inchangée)"]
        SERV[Serveur local Synport]
        BORNES[Bornes DE453 A8]
    end

    PHONE --> PK & PR
    PK & PR --> PWA
    PWA --> API
    DASH --> API
    API --> CM
    API --> BR & MR
    BR --> EURC
    MR --> EURC
    CM --> WATER & ELEC
    MW --> SERV
    MW --> CM
    SERV <-->|Zigbee| BORNES
```

---

## Modèle multi-ports des assets

Chaque port est un environnement juridique et tarifaire distinct : les prix de l'eau et de l'électricité sont fixés par arrêté municipal (DSP ou régie), et la capitainerie est l'entité qui vend et honore les crédits.

Le modèle d'assets reflète cette réalité :

- **Un compte issuer par port** — l'émetteur des tokens WATER et ELEC est le compte de la capitainerie du port. Les assets gardent les mêmes codes (`WATER`, `ELEC`) mais sont des assets distincts par port car l'issuer diffère (`WATER:G_AJACCIO` ≠ `WATER:G_MARSEILLE`).
- **Les crédits ne sont pas transférables entre ports** — un token WATER émis à Ajaccio n'est consommable que sur les bornes d'Ajaccio, aux tarifs d'Ajaccio. C'est exactement le fonctionnement juridique actuel des crédits.
- **C'est le compte qui est interopérable, pas les crédits** — le plaisancier garde un **wallet Stellar unique pour tout le réseau**. En naviguant de Marseille à Ajaccio, le même wallet reçoit simplement une paire de trustlines supplémentaire. Une seule app, une seule identité, des soldes par port — contre une carte physique par port aujourd'hui.
- **Trésorerie consolidée par port** — chaque port a sa propre position de trésorerie EURC dans le CreditManager et fait son cash out indépendamment.

---

## Couche 1 — Wallets & authentification

```mermaid
graph LR
    subgraph Principal
        PK[Passkeys<br/>Face ID / empreinte<br/>Smart account Stellar natif]
    end

    subgraph Alternatif
        PR[Privy Tier 2<br/>Email / téléphone<br/>Wallet embedded]
    end

    subgraph Admin
        SWK[Stellar Wallets Kit<br/>Freighter / xBull<br/>Dashboard capitainerie]
    end

    PK -->|Plaisanciers| WALLET[Wallet Stellar]
    PR -->|Plaisanciers + staff capitainerie| WALLET
    SWK -->|Opérations admin| WALLET
```

### Passkeys (Protocol 21, secp256r1) — Onboarding principal

Le plaisancier s'authentifie par Face ID ou empreinte via le standard WebAuthn. Un smart account Stellar est créé via un custom account contract dont le `__check_auth` valide la signature passkey (secp256r1, activé par Protocol 21 / CAP-0051). Pas de seed phrase, pas d'app wallet à installer. Le wallet est récupérable via le compte Apple/Google du plaisancier.

### Privy — Onboarding alternatif + admin capitainerie

Pour les plaisanciers sans biométrie compatible (appareils anciens), Privy fournit un wallet embedded via email ou numéro de téléphone. Privy sur Stellar opère en Tier 2 : création de wallet et signature de transaction brute uniquement. Le backend construit toutes les transactions Soroban via `@stellar/stellar-sdk` et les soumet à Privy pour signature via la server wallet API (`signTransaction`).

Le staff des capitaineries utilise aussi Privy pour les opérations admin du quotidien (crédit des résidents, supervision).

### Stellar Wallets Kit — Dashboard admin

Le dashboard capitainerie se connecte à Freighter ou xBull via SWK pour les opérations admin on-chain à plus haut niveau de confiance : configuration des tarifs (`set_tariff`), distribution batch (`batch_purchase`), enregistrement d'infrastructure (`register_port`, `register_borne`). SWK fournit un sélecteur de wallet unifié via `StellarWalletsKit.openModal()` et la signature via `kit.signTransaction(xdr)`.

### Account Sponsoring

Le backend sponsorise toutes les réserves des wallets plaisanciers via les opérations `BEGIN_SPONSORING_FUTURE_RESERVES` / `END_SPONSORING_FUTURE_RESERVES`. À la création d'un compte, le backend finance :

- Solde minimum du compte : 1 XLM (2 × 0.5 XLM de base reserve)
- Trustlines EURC + WATER + ELEC du port d'attache : 3 × 0.5 XLM
- **Total : ~2.5 XLM par plaisancier** à l'onboarding, récupérable via `AccountMerge` si le plaisancier quitte le système
- Chaque port supplémentaire visité : +1 XLM (paire de trustlines WATER + ELEC, ajoutée à la première visite, sponsorisée et récupérable elle aussi)

Tous les frais de transaction sont également couverts par le compte signataire du backend. Le plaisancier ne détient, n'achète et ne voit jamais de XLM.

---

## Couche 2 — Flux financier

```mermaid
sequenceDiagram
    participant P as Plaisancier
    participant PWA as PWA
    participant S as Stripe
    participant BR as Bridge
    participant CM as CreditManager
    participant ST as Stellar

    P->>PWA: Paie 50€ par CB
    PWA->>S: Paiement carte
    S->>BR: 50€ EUR
    BR->>ST: 50 EURC on-chain
    ST->>CM: EURC reçus
    CM->>ST: Mint WATER + ELEC (assets du port)
    ST-->>PWA: Tokens dans le wallet

    Note over CM: Les EURC restent dans la position<br/>de trésorerie du port jusqu'au cash out

    CM->>BR: Cash out (quand le port veut)
    BR->>S: EUR sur compte bancaire du port
```

### Modèle KYC

Chaque plaisancier passe un KYC unique lors de son premier achat de crédits, via Bridge (ou Mercuryo en fallback). Bridge et Mercuryo gèrent le processus de vérification d'identité directement. Pour les petits montants dans l'EEE, c'est un processus léger (nom, email, date de naissance) qui prend moins d'une minute. Le KYC est effectué une seule fois et reste valide pour tous les achats suivants.

### Redondance On/Off-Ramp

**Bridge (by Stripe) — Principal** : API B2B, règlement SEPA Instant, frais ~0.10%. Micro BE crée un compte client Bridge par port. À chaque achat de crédits, le backend appelle `POST /v0/transfers` pour convertir les EUR en EURC sur Stellar. EURC est un stablecoin adossé à l'euro (Circle) émis nativement sur Stellar — aucun risque de change. Pour le cash out des ports, une liquidation address reconvertit les EURC en EUR via SEPA à 1:1.

**Mercuryo — Fallback** : si Bridge est indisponible, le système bascule sur le widget embarquable Mercuryo (intégration `<iframe>`). Le plaisancier paie par carte (Visa/MC). Mercuryo règle en USDC sur Stellar (EURC non supporté par Mercuryo). Le contrat CreditManager accepte EURC et USDC ; la trustline USDC (0.5 XLM, sponsorisée) n'est provisionnée que si le chemin fallback est utilisé. L'exposition de change (EUR/USD) ne s'applique que pendant une indisponibilité de Bridge, attendue comme rare.

---

## Couche 3 — Smart contract Soroban (CreditManager)

### Assets

WATER et ELEC en Stellar Classic Assets — un issuer par port (voir modèle multi-ports) — manipulés depuis Soroban via leur Stellar Asset Contract (SAC).

Pourquoi des Classic Assets : les trustlines n'ont pas de TTL et ne demandent aucune maintenance. Un mapping de storage Soroban pur exigerait des bumps de TTL périodiques pour rester vivant — complexité opérationnelle inutile pour des comptes dormants (plaisanciers saisonniers qui peuvent ne pas revenir pendant 2 ans et plus).

Flags : AUTH_REQUIRED + AUTH_REVOCABLE + AUTH_CLAWBACK_ENABLED

- AUTH_REQUIRED : seuls les wallets onboardés via la plateforme peuvent détenir des crédits
- AUTH_REVOCABLE + CLAWBACK : gestion des erreurs opérationnelles (mauvais plaisancier crédité, compte signalé volé) — pas une protection anti-double-dépense, que le ledger garantit déjà par design

### Fonctions principales

- `purchase_credits` — mint des WATER/ELEC du port après réception EURC ou USDC
- `consume_credits` — burn quand la borne consomme (appelé par le middleware)
- `refund_credits` — restitution des crédits non consommés
- `batch_purchase` — crédite N résidents en une opération (pour la capitainerie)
- `set_tariff` — configuration des tarifs eau/élec par port
- `register_port` / `register_borne` — enregistrement d'un port (issuer + adresses SAC + treasury + tarifs) / d'une borne

### Storage

- `instance` : admin, registre des ports (par port : adresses SAC WATER/ELEC, treasury, tarifs). TTL 7 jours, bump auto à chaque appel. Les tarifs sont en instance car accédés à chaque transaction — pas de risque de perte par TTL expiré.
- Soldes plaisanciers : dans les trustlines Classic (pas de TTL)
- Events : indexés dans PostgreSQL (persistants au-delà de la rétention RPC 7 jours)

---

## Couche 4 — Middleware IoT ↔ Stellar

```mermaid
sequenceDiagram
    participant P as Plaisancier
    participant BO as Borne
    participant SL as Serveur local
    participant MW as Middleware
    participant CM as CreditManager

    P->>BO: Badge QR code
    BO->>SL: Événement (Zigbee)
    SL->>MW: API event
    MW->>MW: Vérifie solde (cache local)
    MW->>BO: Autorise immédiatement
    BO->>P: Eau + électricité disponibles

    Note over MW,CM: En arrière-plan (async)
    MW->>CM: consume_credits()
    CM-->>MW: TX confirmée (~5s)
    MW->>MW: Met à jour le cache
```

Pont entre le serveur local Micro BE et la blockchain.

Latence : 0 seconde pour le plaisancier (autorisation depuis le cache). La confirmation Stellar (~5s) se fait en async.

Mode connectivité dégradée : si le serveur local perd internet, le middleware continue d'autoriser depuis son cache de soldes local. Le règlement blockchain est mis en file et réconcilié au retour de la connectivité. L'expérience du plaisancier n'est pas affectée.

---

## Couche 5 — Frontend

### PWA plaisancier (Next.js + React)

- Création de compte (passkeys ou Privy)
- Achat de crédits par CB, 24/7 — sans passage par la capitainerie
- QR code d'identification pour la borne
- Solde temps réel WATER + ELEC, par port
- Historique des transactions
- Demande de remboursement

### Dashboard capitainerie (Next.js + shadcn/ui)

- Vue temps réel des bornes et consommations
- Distribution batch de crédits résidents (upload CSV)
- Configuration des tarifs par port
- Rapports de consommation (depuis l'indexer PostgreSQL)
- Cash out trésorerie EURC → EUR via Bridge

---

## Intégrations Stellar (Integration Track)

| # | Intégration | Catégorie liste SCF | Rôle |
|---|-------------|---------------------|------|
| 1 | **Privy** | Wallet Connection | Wallet embedded onboarding (email/tel) |
| 2 | **Bridge (by Stripe)** | On/Off-Ramp | On/off-ramp principal EUR-EURC via SEPA |
| 3 | **Mercuryo** | On/Off-Ramp | On-ramp fallback par carte bancaire (USDC) |
| 4 | **Stellar Wallets Kit** | Wallet Connection | Connexion wallet du dashboard admin |

### Inventaire des primitives Stellar

| Primitive | Où elle est utilisée |
|-----------|----------------------|
| Classic Assets (credit_alphanum4) | WATER / ELEC, un issuer par port |
| Stellar Asset Contract (SAC, interface SEP-41) | Mint/burn/clawback des WATER/ELEC depuis le CreditManager |
| Flags issuer AUTH_REQUIRED / AUTH_REVOCABLE / AUTH_CLAWBACK_ENABLED | Crédits utilitaires en circuit fermé, correction d'erreurs opérationnelles |
| Trustlines | Soldes plaisanciers (pas de TTL, zéro maintenance) |
| Sponsored reserves (BeginSponsoringFutureReserves) | Comptes + trustlines plaisanciers, ~2.5 XLM, récupérables |
| AccountMerge | Récupération des réserves quand un plaisancier quitte le système |
| Smart contract Soroban | CreditManager (logique métier, tarifs, registre des ports) |
| Events Soroban | Trace infalsifiable achats/consommations/remboursements, indexée off-chain |
| Stratégie TTL storage (bump instance) | Registre des ports + tarifs |
| Passkeys / secp256r1 (Protocol 21, CAP-0051) | Onboarding biométrique en smart account |
| EURC (Circle) sur Stellar | Trésorerie libellée en euros, zéro risque de change |

### Impact écosystème Stellar

Chaque port génère une activité on-chain continue :

| Action | Opération Stellar | Fréquence |
|--------|-------------------|-----------|
| Onboarding plaisancier | Création de compte + trustlines (EURC, WATER, ELEC) + sponsoring | Une fois par plaisancier |
| Achat de crédits | Transfert EURC + `purchase_credits` Soroban (mint WATER/ELEC) | Chaque recharge |
| Consommation borne | `consume_credits` Soroban (burn WATER/ELEC) | Chaque session d'usage |
| Remboursement | `refund_credits` Soroban | Au départ |
| Distribution batch | `batch_purchase` Soroban (N mints) | Mensuel (résidents) |
| Mise à jour tarif | `set_tariff` Soroban | Saisonnier |
| Cash out du port | Off-ramp EURC via Bridge | Hebdomadaire/mensuel |

Avec 11 ports et 925 bornes déployés, le réseau existant représente déjà **~8 000 comptes plaisanciers, ~1,1M de transactions par an et ~4,8 M€/an de flux de paiement** que cette architecture bascule on-chain (volume on/off-ramp EURC + invocations Soroban). Le pipeline signé (4 ports, ~510 bornes) porte cela à ~12 000 wallets, ~1,6M de transactions et ~7,5 M€/an. Chaque nouveau port ajouté au réseau augmente proportionnellement les wallets et le volume de transactions. L'UX non-crypto (passkeys, wallet invisible, paiement CB) rend Stellar accessible à une population (plaisanciers, 50-70 ans en moyenne) sans aucune littératie blockchain.

---

## Threat Model (STRIDE)

| Menace | Scénario | Mitigation |
|--------|----------|------------|
| **S — Spoofing** | Le middleware IoT usurpe l'identité d'une borne pour appeler `consume_credits` | `require_auth()` sur le contrat : seul le compte middleware autorisé peut appeler. Chaque borne est enregistrée via `register_borne` |
| **T — Tampering** | Modification du solde d'un plaisancier | Soldes dans les trustlines Classic — immuables sauf via les fonctions du contrat (mint/burn) |
| **R — Repudiation** | Une borne prétend ne pas avoir consommé les crédits | Chaque `consume_credits` émet un event Soroban horodaté, indexé dans PostgreSQL |
| **I — Information Disclosure** | Soldes WATER/ELEC visibles on-chain | Par conception. Aucune donnée PII (nom, email, téléphone) n'est stockée on-chain |
| **D — Denial of Service** | Spam de TX `consume_credits` pour vider un solde | Seul le middleware autorisé peut appeler `consume_credits`. Rate limiting côté backend |
| **E — Elevation of Privilege** | Un plaisancier modifie les tarifs ou mint des crédits | `set_tariff` et `purchase_credits` protégés par `admin.require_auth()`. Séparation des rôles admin/user |

---

## Infrastructure existante (inchangée)

- Bornes DE453 A8 : inchangées
- Réseau maillé Zigbee : inchangé
- Serveur local Synport : inchangé, le middleware se branche sur son API
- Dashboard Notiflu : reste en parallèle, le nouveau dashboard cohabite

Le middleware est un service additionnel qui se branche sur l'existant.

---

## Open Source

| Composant | Licence |
|-----------|---------|
| CreditManager (smart contract Soroban) | MIT |
| Middleware IoT | MIT |
| PWA plaisancier | MIT |
| Dashboard capitainerie | MIT |
| Logiciel de supervision Micro BE (Synport/Notiflu) | Propriétaire (hors scope) |
