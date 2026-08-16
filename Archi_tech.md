# Micro BE x Stellar - Technical Architecture

## Context

Micro BE operates a network of connected water and electricity bollards across French marinas: **11 marinas deployed, 925 bollards in production** (including Ajaccio 250, Sainte-Maxime 200, Solenzara 110), with 4 more marinas (~510 bollards) in the signed pipeline. The current credit system relies on Mifare RFID cards.

Problems the Stellar integration solves:

| Problem | Impact today | On-chain answer |
|---------|-------------|-----------------|
| **Card cloning fraud** | Mifare 13.56 MHz cards are clonable with cheap readers; fraud estimated at ~8% of volume (~€385K/year across the network) | Balances live on-chain, minted and burned only by the CreditManager contract. Nothing to clone |
| **Harbor office dependency** | Topping up credits requires going through the harbor office | Boaters buy credits 24/7 from the PWA, card payment, credits land in their wallet in seconds |
| **No tamper-proof record** | Consumption records live in mutable server logs | Every purchase, consumption and refund emits a timestamped on-chain event |

The existing infrastructure (bollards, Zigbee mesh, Synport local server) is not modified: the solution built on Stellar plugs into the existing Micro BE API.

---

## Overview

```mermaid
graph TB
    subgraph Boater
        PHONE[Smartphone]
    end

    subgraph Auth["Authentication"]
        PK[Passkeys<br/>Face ID / fingerprint]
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
        WATER[WATER per marina<br/>Classic Asset + SAC]
        ELEC[ELEC per marina<br/>Classic Asset + SAC]
        EURC[EURC / USDC<br/>on/off-ramp]
    end

    subgraph OnRamp["On/Off-Ramp (redundant)"]
        BR[Bridge by Stripe<br/>SEPA primary - EURC]
        MR[Mercuryo<br/>Card fallback - USDC]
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
    BR --> EURC
    MR --> EURC
    CM --> WATER & ELEC
    MW --> SERV
    MW --> CM
    SERV <-->|Zigbee| BORNES
```

---

## Multi-marina asset model

Each marina is a distinct legal and tariff environment: water/electricity prices are set by municipal decree (public service delegation or municipal authority), and the harbor office is the entity that sells and honors the credits.

The asset model reflects this reality:

- **One issuer account per marina** — the issuer of WATER and ELEC is the marina's harbor office account. Assets keep the same codes (`WATER`, `ELEC`) but are distinct assets per marina because the issuer differs (`WATER:G_AJACCIO` ≠ `WATER:G_MARSEILLE`).
- **Credits are not transferable between marinas** — a WATER token issued in Ajaccio is only redeemable at Ajaccio bollards, at Ajaccio tariffs. This matches how the credits work legally today.
- **The account is interoperable, not the credits** — a boater keeps a **single Stellar wallet for the whole network**. Sailing from Marseille to Ajaccio, the same wallet simply holds an additional trustline pair. One app, one identity, per-marina balances — versus one physical card per marina today.
- **Consolidated treasury per marina** — each marina has its own EURC treasury position inside the CreditManager and cashes out independently.

---

## Layer 1 - Wallets & Authentication

```mermaid
graph LR
    subgraph Primary
        PK[Passkeys<br/>Face ID / fingerprint<br/>Native Stellar smart account]
    end

    subgraph Alternative
        PR[Privy Tier 2<br/>Email / phone<br/>Embedded wallet]
    end

    subgraph Admin
        SWK[Stellar Wallets Kit<br/>Freighter / xBull<br/>Harbor dashboard]
    end

    PK -->|Boaters| WALLET[Stellar Wallet]
    PR -->|Boaters + harbor staff| WALLET
    SWK -->|Admin operations| WALLET
```

### Passkeys (Protocol 21, secp256r1) - Primary onboarding

Boaters authenticate using Face ID or fingerprint via the WebAuthn standard. A Stellar smart account is created using a custom account contract with `__check_auth` that validates the passkey signature (secp256r1, enabled by Protocol 21 / CAP-0051). No seed phrase, no wallet app to install. The wallet is recoverable via the boater's Apple/Google account.

### Privy - Alternative onboarding + harbor admin

For boaters without compatible biometrics (older devices), Privy provides an embedded wallet via email or phone number. Privy on Stellar operates at Tier 2: wallet creation and raw transaction signing only. The backend builds all Soroban transactions using `@stellar/stellar-sdk` and submits them to Privy for signature via the server wallet API (`signTransaction`).

Harbor office staff also use Privy for day-to-day admin operations (crediting residents, monitoring).

### Stellar Wallets Kit - Admin dashboard

The harbor dashboard connects to Freighter or xBull via SWK for on-chain admin operations requiring higher trust: tariff configuration (`set_tariff`), batch credit distribution (`batch_purchase`), and infrastructure registration (`register_port`, `register_borne`). SWK provides a unified wallet selector modal via `StellarWalletsKit.openModal()` and transaction signing via `kit.signTransaction(xdr)`.

### Account Sponsoring

The backend sponsors all boater wallet reserves using `BEGIN_SPONSORING_FUTURE_RESERVES` / `END_SPONSORING_FUTURE_RESERVES` operations. When a boater creates an account, the backend funds:

- Account minimum balance: 1 XLM (2 x 0.5 XLM base reserve)
- Trustlines EURC + WATER + ELEC of the home marina: 3 x 0.5 XLM
- **Total: ~2.5 XLM per boater** at onboarding, recoverable via `AccountMerge` if the boater leaves the system
- Each additional marina visited: +1 XLM (WATER + ELEC trustline pair, added on first visit, also sponsored and recoverable)

All transaction fees are also covered by the backend's signing account. The boater never holds, acquires, or sees XLM.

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
    BR->>ST: 50 EURC on-chain
    ST->>CM: EURC received
    CM->>ST: Mint WATER + ELEC (marina's assets)
    ST-->>PWA: Tokens in wallet

    Note over CM: EURC stays in the marina's<br/>treasury position until cash out

    CM->>BR: Cash out (when marina wants)
    BR->>S: EUR to marina bank account
```

### Why stablecoins instead of direct Stripe payments

A simpler architecture would skip stablecoins entirely: Stripe collects EUR, the backend mints WATER/ELEC tokens, done. The reason for routing through EURC on Stellar is the marina treasury.

When boaters purchase credits, the corresponding EURC accumulates in the CreditManager contract. This creates a pool of dormant stablecoin capital, particularly from annual residents who prepay large credit packages at the beginning of the season. By holding this treasury on-chain as EURC rather than off-chain as EUR in a bank account, the architecture enables future integration with Stellar DeFi yield protocols, allowing marinas to earn yield on idle funds through a licensed treasury manager. This is not part of the current scope but the on-chain treasury model makes it possible without architectural changes.

Additionally, on-chain stablecoin settlement provides a transparent, verifiable payment trail between boaters, the CreditManager contract, and marina cash-outs, which is valuable for public concession operators (municipalities, DSPs) that require full financial traceability.

### KYC model

Each boater completes a one-time KYC through Bridge (or Mercuryo as fallback) during their first credit purchase. Bridge and Mercuryo handle the identity verification process directly. For small amounts in the EEA, this is a lightweight process (name, email, date of birth) that takes under a minute. The KYC is completed once and remains valid for all subsequent purchases.

### On/Off-Ramp redundancy

**Bridge (by Stripe) - Primary**: B2B API, SEPA Instant settlement, ~0.10% fees. Micro BE creates a Bridge customer account for each marina. When a boater purchases credits, the backend calls `POST /v0/transfers` to convert EUR to EURC on Stellar. EURC is a EUR-pegged stablecoin (Circle) natively issued on Stellar, eliminating any currency exchange risk. For marina cash-outs, a liquidation address converts EURC back to EUR via SEPA at 1:1.

**Mercuryo - Fallback**: If Bridge experiences downtime, the system routes through Mercuryo's embeddable widget (`<iframe>` integration). The boater pays via card (Visa/MC). Mercuryo settles in USDC on Stellar (EURC not supported by Mercuryo). The CreditManager contract accepts both EURC and USDC; the USDC trustline (0.5 XLM, sponsored) is provisioned only when the fallback path is used. Minor currency exposure (EUR/USD) applies only during Bridge downtime, which is expected to be rare.

---

## Layer 3 - Soroban Smart Contract (CreditManager)

### Assets

WATER and ELEC as Stellar Classic Assets — one issuer per marina (see multi-marina model) — manipulated from Soroban via their Stellar Asset Contract (SAC).

Why Classic Assets: Classic Asset trustlines have no TTL and require no maintenance. A pure Soroban storage mapping requires periodic TTL bumping to remain live, adding operational complexity for dormant accounts (seasonal boaters who may not return for 2+ years).

Flags: AUTH_REQUIRED + AUTH_REVOCABLE + AUTH_CLAWBACK_ENABLED

- AUTH_REQUIRED: only wallets onboarded through the platform can hold credits
- AUTH_REVOCABLE + CLAWBACK: operational error handling (wrong boater credited, stolen account reported) — not double-spend protection, which the ledger already guarantees by design

### Core Functions

- `purchase_credits` : mint WATER/ELEC of the marina after EURC or USDC receipt
- `consume_credits` : burn when the bollard consumes (called by middleware)
- `refund_credits` : return unconsumed credits
- `batch_purchase` : credit N residents in one operation (for the harbor office)
- `set_tariff` : configure water/electricity tariffs per marina
- `register_port` / `register_borne` : register a marina (issuer + SAC addresses + treasury + tariffs) / a bollard

### Storage

- `instance`: admin, marina registry (per marina: WATER/ELEC SAC addresses, treasury, tariffs). TTL 7 days, auto bump on each call. Tariffs are in instance storage because they are accessed on every transaction — no risk of TTL expiry loss.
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

Degraded connectivity mode: if the local server loses internet, the middleware still authorizes from its local balance cache. Blockchain settlement is queued and reconciled when connectivity returns. The boater's experience is unaffected.

---

## Layer 5 - Frontend

### Boater PWA (Next.js + React)

- Account creation (passkeys or Privy)
- Credit purchase via card, 24/7 — no harbor office visit needed
- QR code for bollard identification
- Real-time WATER + ELEC balance, per marina
- Transaction history
- Refund requests

### Harbor Office Dashboard (Next.js + shadcn/ui)

- Real-time bollard and consumption view
- Batch credit distribution for residents (CSV upload)
- Per-marina tariff configuration
- Consumption reports (from PostgreSQL indexer)
- Treasury cash out EURC to EUR via Bridge

---

## Stellar Integrations (Integration Track)

| # | Integration | SCF List Category | Role |
|---|-------------|-------------------|------|
| 1 | **Privy** | Wallet Connection | Embedded wallet onboarding (email/phone) |
| 2 | **Bridge (by Stripe)** | On/Off-Ramp | Primary EUR-EURC on/off-ramp via SEPA |
| 3 | **Mercuryo** | On/Off-Ramp | Fallback on-ramp via card payment (USDC) |
| 4 | **Stellar Wallets Kit** | Wallet Connection | Admin dashboard wallet connection |

### Stellar primitives inventory

| Primitive | Where it is used |
|-----------|------------------|
| Classic Assets (credit_alphanum4) | WATER / ELEC, one issuer per marina |
| Stellar Asset Contract (SAC, SEP-41 interface) | Mint/burn/clawback of WATER/ELEC from the CreditManager |
| Issuer flags AUTH_REQUIRED / AUTH_REVOCABLE / AUTH_CLAWBACK_ENABLED | Closed-loop utility credits, operational error recovery |
| Trustlines | Boater balances (no TTL, no maintenance) |
| Sponsored reserves (BeginSponsoringFutureReserves) | Boater accounts + trustlines, ~2.5 XLM, recoverable |
| AccountMerge | Reserve recovery when a boater leaves the system |
| Soroban smart contract | CreditManager (business logic, tariffs, marina registry) |
| Soroban events | Tamper-proof purchase/consumption/refund trail, indexed off-chain |
| Storage TTL strategy (instance bump) | Marina registry + tariffs |
| Passkeys / secp256r1 (Protocol 21, CAP-0051) | Biometric smart-account onboarding |
| EURC (Circle) on Stellar | EUR-denominated treasury, no FX risk |

### Stellar Ecosystem Impact

Each marina generates continuous on-chain activity:

| Action | Stellar Operation | Frequency |
|--------|------------------|-----------|
| Boater onboarding | Account creation + trustlines (EURC, WATER, ELEC) + sponsoring | Once per boater |
| Credit purchase | EURC transfer + Soroban `purchase_credits` (WATER/ELEC mint) | Each top-up |
| Bollard consumption | Soroban `consume_credits` (WATER/ELEC burn) | Each usage session |
| Credit refund | Soroban `refund_credits` | On departure |
| Batch distribution | Soroban `batch_purchase` (N mints) | Monthly (residents) |
| Tariff update | Soroban `set_tariff` | Seasonal |
| Marina cash out | EURC off-ramp via Bridge | Weekly/monthly |

With 11 marinas and 925 bollards deployed, the existing network already represents **~8,000 boater accounts, ~1.1M transactions per year and ~€4.8M/year of payment flow** that this architecture moves on-chain (EURC on/off-ramp volume + Soroban invocations). The signed pipeline (4 marinas, ~510 bollards) brings this to ~12,000 wallets, ~1.6M transactions and ~€7.5M/year. Each new marina added to the network increases wallets and transaction volume proportionally. The non-crypto UX (passkeys, invisible wallet, card payment) makes Stellar accessible to a demographic (leisure boaters, average age 50-70) with zero blockchain literacy.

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
