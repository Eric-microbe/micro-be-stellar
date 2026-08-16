# Micro BE x Stellar - Technical Architecture

## Overview

```mermaid
graph TB
    subgraph Boater
        PHONE[Smartphone]
    end

    subgraph Auth["Authentication"]
        PK[Passkeys Protocol 23<br/>Face ID / fingerprint]
        PR[Privy<br/>email / phone]
    end

    subgraph Frontend
        PWA[Boater PWA<br/>Next.js + React]
        DASH[Harbor Dashboard<br/>Next.js + shadcn/ui]
    end

    subgraph Backend["Backend API (Node.js)"]
        API[API Gateway]
        MW[IoT Middleware]
    end

    subgraph Stellar["Stellar Network"]
        CM[CreditManager<br/>Soroban Smart Contract]
        WATER[WATER<br/>Classic Asset + SAC]
        ELEC[ELEC<br/>Classic Asset + SAC]
        USDC[USDC<br/>on/off-ramp]
    end

    subgraph OnRamp["On/Off-Ramp (redundant)"]
        BR[Bridge by Stripe<br/>SEPA primary]
        MR[Mercuryo<br/>Card fallback]
    end

    subgraph MicroBE["Micro BE Infra (unchanged)"]
        SERV[Synport Local Server]
        BORNES[DE453 A8 Bollards]
    end

    PHONE --> PK & PR
    PK & PR --> PWA
    PWA --> API
    DASH --> API
    API --> CM
    API --> BR & MR
    BR & MR --> USDC
    CM --> WATER & ELEC
    MW --> SERV
    MW --> CM
    SERV <-->|Zigbee| BORNES
```

---

## Layer 1 - Wallets & Authentication

```mermaid
graph LR
    subgraph Primary
        PK[Passkeys Protocol 23<br/>Face ID / fingerprint<br/>Native Stellar wallet]
    end

    subgraph Fallback
        PR[Privy Tier 2<br/>Email / phone<br/>Embedded wallet]
    end

    subgraph Admin
        SWK[Stellar Wallets Kit<br/>Freighter / xBull<br/>Harbor dashboard]
    end

    PK -->|Boaters| WALLET[Stellar Wallet]
    PR -->|Fallback + admin| WALLET
    SWK -->|Admin operations| WALLET
```

### Passkeys (Protocol 23) - Primary onboarding

Boaters authenticate using Face ID or fingerprint via the WebAuthn standard. A Stellar smart account is created using a custom account contract with `__check_auth` that validates the passkey signature (secp256r1). No seed phrase, no wallet app to install. The wallet is recoverable via the boater's Apple/Google account.

### Privy - Fallback + harbor admin

For boaters without compatible biometrics (older devices), Privy provides an embedded wallet via email or phone number. Privy on Stellar operates at Tier 2: wallet creation and raw transaction signing only. The backend builds all Soroban transactions using `@stellar/stellar-sdk` and submits them to Privy for signature via `privy.walletApi.stellar.signTransaction(xdr)`.

Harbor office staff also use Privy for day-to-day admin operations (crediting residents, monitoring).

### Stellar Wallets Kit - Admin dashboard

The harbor dashboard connects to Freighter or xBull via SWK for on-chain admin operations requiring higher trust: tariff configuration (`set_tariff`), batch credit distribution (`batch_purchase`), and infrastructure registration (`register_port`, `register_borne`). SWK provides a unified wallet selector modal via `StellarWalletsKit.openModal()` and transaction signing via `kit.signTransaction(xdr)`.

---

## Layer 2 - Financial Flow

```mermaid
sequenceDiagram
    participant B as Boater
    participant PWA as PWA
    participant S as Stripe
    participant BR as Bridge
    participant CM as CreditManager
    participant ST as Stellar

    B->>PWA: Pays 50 EUR via card
    PWA->>S: Card payment
    S->>BR: 50 EUR
    BR->>ST: 50 USDC on-chain
    ST->>CM: USDC received
    CM->>ST: Mint WATER + ELEC
    ST-->>PWA: Tokens in wallet

    Note over CM: USDC stays in contract<br/>treasury until marina cash out

    CM->>BR: Cash out (when marina wants)
    BR->>S: EUR to marina bank account
```

### KYC model

Micro BE holds a single B2B account with Bridge (and Mercuryo as fallback). The marina completes KYC once as a business entity. Individual boaters do not go through any crypto KYC. They pay by card via Stripe, which handles standard card payment compliance. The EUR-to-USDC conversion happens on the backend, invisible to the boater.

### On/Off-Ramp redundancy

**Bridge (by Stripe) - Primary**: B2B API, SEPA Instant settlement, ~0.10% fees. Micro BE creates a Bridge customer account for each marina. When a boater purchases credits, the backend calls `POST /v0/transfers` to convert EUR to USDC on Stellar. For marina cash-outs, a liquidation address converts USDC back to EUR via SEPA.

**Mercuryo - Fallback**: If Bridge experiences downtime, the system routes through Mercuryo's embeddable widget (`<iframe>` integration). The boater pays via card (Visa/MC) instead of SEPA. Higher fees (3-5%) but zero service interruption. USDC on Stellar confirmed (LOBSTR partnership).

---

## Layer 3 - Soroban Smart Contract (CreditManager)

### Assets

WATER and ELEC as Stellar Classic Assets, manipulated from Soroban via their Stellar Asset Contract (SAC).

Why Classic Assets: Classic Asset trustlines have no TTL and require no maintenance. A pure Soroban storage mapping requires periodic TTL bumping to remain live, adding operational complexity for dormant accounts (seasonal boaters who may not return for 2+ years).

Flags: AUTH_REQUIRED + AUTH_REVOCABLE + AUTH_CLAWBACK_ENABLED

### Core Functions

- `purchase_credits` : mint WATER/ELEC after USDC receipt
- `consume_credits` : burn when the bollard consumes (called by middleware)
- `refund_credits` : return unconsumed credits
- `batch_purchase` : credit N residents in one operation (for the harbor office)
- `set_tariff` : configure water/electricity tariffs per marina
- `register_port` / `register_borne` : register infrastructure

### Storage

- `instance`: admin, SAC addresses, marina registry, tariffs (TTL 7 days, auto bump on each call). Tariffs are in instance storage because they are accessed on every transaction and shared globally, no risk of TTL expiry loss.
- Boater balances: in Classic trustlines (no TTL)
- Events: indexed in PostgreSQL (persisted beyond RPC 7-day retention)

---

## Layer 4 - IoT Middleware

```mermaid
sequenceDiagram
    participant B as Boater
    participant BO as Bollard
    participant SL as Local Server
    participant MW as Middleware
    participant CM as CreditManager

    B->>BO: Scan QR code
    BO->>SL: Event (Zigbee)
    SL->>MW: API event
    MW->>MW: Check balance (local cache)
    MW->>BO: Authorize immediately
    BO->>B: Water + electricity available

    Note over MW,CM: Background (async)
    MW->>CM: consume_credits()
    CM-->>MW: TX confirmed (~5s)
    MW->>MW: Update cache
```

Bridge between the Micro BE local server and the blockchain.

Latency: 0 seconds for the boater (authorization from cache). Stellar confirmation (~5s) happens async.

Offline mode: option to use the boater's phone internet (via the PWA) if the local server has no connection. The QR code generated by the PWA contains a signed authorization that the bollard can verify locally.

---

## Layer 5 - Frontend

### Boater PWA (Next.js + React)

- Account creation (passkeys or Privy)
- Credit purchase via card
- QR code for bollard identification
- Real-time WATER + ELEC balance
- Transaction history
- Refund requests

### Harbor Office Dashboard (Next.js + shadcn/ui)

- Real-time bollard and consumption view
- Batch credit distribution for residents (CSV upload)
- Per-marina tariff configuration
- Consumption reports (from PostgreSQL indexer)
- Treasury cash out USDC to EUR via Bridge or Mercuryo

---

## Stellar Integrations (Integration Track)

| # | Integration | SCF List Category | Role |
|---|-------------|-------------------|------|
| 1 | **Privy** | Wallet Connection | Embedded wallet onboarding (email/phone) |
| 2 | **Bridge (by Stripe)** | On/Off-Ramp | Primary EUR-USDC on/off-ramp via SEPA |
| 3 | **Mercuryo** | On/Off-Ramp | Fallback on-ramp via card payment |
| 4 | **Stellar Wallets Kit** | Wallet Connection | Admin dashboard wallet connection |

Additional Stellar-native technologies used (not from integration list):
- Passkeys (Protocol 23) for biometric onboarding
- Soroban smart contract (CreditManager)
- Classic Assets + SAC (WATER/ELEC tokens)
- Account Sponsoring (boater wallet reserves)

---

## Threat Model (STRIDE)

| Threat | Scenario | Mitigation |
|--------|----------|------------|
| **S - Spoofing** | IoT middleware impersonates a bollard to call `consume_credits` | `require_auth()` on the contract: only the authorized middleware account can call. Each bollard registered via `register_borne` |
| **T - Tampering** | Modification of a boater's balance | Balances in Classic trustlines, immutable except via contract functions (mint/burn) |
| **R - Repudiation** | Bollard claims it did not consume credits | Each `consume_credits` emits a timestamped Soroban event, indexed in PostgreSQL |
| **I - Info Disclosure** | WATER/ELEC balances visible on-chain | By design. No PII (name, email, phone) is stored on-chain |
| **D - Denial of Service** | Spam `consume_credits` TX to drain a balance | Only the authorized middleware can call `consume_credits`. Rate limiting on backend |
| **E - Elevation of Privilege** | Boater modifies tariffs or mints credits | `set_tariff` and `purchase_credits` protected by `admin.require_auth()`. Role separation admin/user |

---

## Existing Infrastructure (unchanged)

- DE453 A8 bollards: unchanged
- Zigbee mesh network: unchanged
- Synport local server: unchanged, middleware connects to its API
- Notiflu dashboard: remains in parallel, new dashboard coexists

The middleware is an additional service that plugs into existing infrastructure.

---

## Open Source

| Component | License |
|-----------|---------|
| CreditManager (Soroban smart contract) | MIT |
| IoT Middleware | MIT |
| Boater PWA | MIT |
| Harbor Dashboard | MIT |
| Micro BE supervision software (Synport/Notiflu) | Proprietary (out of scope) |
