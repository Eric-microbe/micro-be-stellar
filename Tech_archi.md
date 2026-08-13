# Micro BE × Stellar Architecture — v2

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
        USDC[USDC<br/>Bridge on/off-ramp]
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
    API --> USDC
    CM --> WATER & ELEC
    MW --> SERV
    MW --> CM
    SERV <-->|Zigbee| BORNES
```

---

## Layer 1 — Wallets & Authentication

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

| Component | For whom | Function |
|-----------|----------|----------|
| **Passkeys** (Protocol 23) | Boaters | Biometric auth (Face ID/fingerprint) → native Stellar wallet. No seed phrase, no app to install |
| **Privy** (Tier 2 Stellar) | Fallback boaters + harbor office | Embedded wallet via email/phone. Note: Privy Tier 2 = signing only, backend builds Soroban TX via Stellar SDK |
| **Stellar Wallets Kit** | Admin dashboard | Freighter/xBull connection for on-chain admin operations (tariff config, batch credits) |

---

## Layer 2 — Financial Flow

```mermaid
sequenceDiagram
    participant B as Boater
    participant PWA as PWA
    participant S as Stripe
    participant BR as Bridge
    participant CM as CreditManager
    participant ST as Stellar

    B->>PWA: Pays €50 via card
    PWA->>S: Card payment
    S->>BR: €50 EUR
    BR->>ST: 50 USDC on-chain
    ST->>CM: USDC received
    CM->>ST: Mint WATER + ELEC
    ST-->>PWA: Tokens in wallet

    Note over CM: USDC stays in contract<br/>treasury until marina cash out

    CM->>BR: Cash out (when marina wants)
    BR->>S: EUR to marina bank account
```

Future perspective: the architecture allows a licensed treasury manager to deploy USDC into yield protocols (Blend, etc.) while they sit in the contract. Not developed in the POC but the contract interface supports it.

---

## Layer 3 — Soroban Smart Contract (CreditManager)

### Assets

WATER and ELEC as Stellar Classic Assets (with SAC to manipulate them from Soroban).

Why Classic and not pure Soroban mapping: Classic Assets have no TTL — boater balances persist indefinitely, even if they don't return for 2 years. A Soroban `persistent` mapping has a max TTL of ~1 year and would be purged if not bumped.

Flags: AUTH_REQUIRED + AUTH_REVOCABLE + AUTH_CLAWBACK_ENABLED

### Core Functions

- `purchase_credits` — mint WATER/ELEC after USDC receipt
- `consume_credits` — burn when the bollard consumes (called by middleware)
- `refund_credits` — return unconsumed credits
- `batch_purchase` — credit N residents in one operation (for the harbor office)
- `set_tariff` — configure water/electricity tariffs per marina
- `register_port` / `register_borne` — register infrastructure

### Storage

- `instance`: admin, SAC addresses, marina registry, tariffs (TTL 7 days, auto bump on each call). Tariffs are in instance storage because they are accessed on every transaction and shared globally — no risk of TTL expiry loss.
- Boater balances: in Classic trustlines (no TTL)
- Events: indexed in PostgreSQL (persisted beyond RPC 7-day retention)

---

## Layer 4 — IoT Middleware ↔ Stellar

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

Role: bridge between the Micro BE local server and the blockchain.

Latency: 0 seconds for the boater (authorization from cache). Stellar confirmation (~5s) happens async.

Offline mode: option to use the boater's phone internet (via the PWA) if the local server has no connection. The QR code generated by the PWA contains a signed authorization that the bollard can verify locally.

---

## Layer 5 — Frontend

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
- Audit reports (from PostgreSQL indexer)
- Treasury cash out USDC → EUR via Bridge

---

## Stellar Integrations

| # | Integration | Role |
|---|-------------|------|
| 1 | Passkeys (Protocol 23) | Biometric boater onboarding |
| 2 | Privy | Embedded wallet fallback + admin |
| 3 | Bridge (by Stripe) | EUR ↔ USDC on/off-ramp |
| 4 | Stellar Wallets Kit | Admin dashboard |

---

## Threat Model (STRIDE)

| Threat | Scenario | Mitigation |
|--------|----------|------------|
| **S — Spoofing** | IoT middleware impersonates a bollard to call `consume_credits` | `require_auth()` on the contract: only the authorized middleware account can call. Each bollard registered via `register_borne` |
| **T — Tampering** | Modification of a boater's balance | Balances in Classic trustlines — immutable except via contract functions (mint/burn) |
| **R — Repudiation** | Bollard claims it did not consume credits | Each `consume_credits` emits a timestamped Soroban event, indexed in PostgreSQL |
| **I — Information Disclosure** | WATER/ELEC balances visible on-chain | By design. No PII (name, email, phone) is stored on-chain |
| **D — Denial of Service** | Spam `consume_credits` TX to drain a balance | Only the authorized middleware can call `consume_credits`. Rate limiting on backend |
| **E — Elevation of Privilege** | Boater modifies tariffs or mints credits | `set_tariff` and `purchase_credits` protected by `admin.require_auth()`. Role separation admin/user |

---

## What Doesn't Change on the Micro BE Side

Existing infrastructure is not modified:
- DE453 A8 bollards → unchanged
- Zigbee mesh network → unchanged
- Synport local server → unchanged, middleware connects to its API
- Notiflu dashboard → remains in parallel, new dashboard coexists

The middleware is an additional service that plugs into existing infrastructure.
