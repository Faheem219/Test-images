# BFHL HDFC Customer Rewards Journey

> **Partner:** HDFC Life
> **Partner Identifier:** `partnerId = hdfc_life` (resolved from auth token)
> **Outcome:** Customer earns health coins → redeems coins for vouchers → applies vouchers as discount on bookings (lab, doctor, pharmacy, OPD).

This document is structured as an entity-relationship model first, with the end-to-end journey decomposed into smaller, reusable sub-journeys. Each sub-journey is independently invocable and composes into one or more higher-level flows.

---

## 1. Entity-Relationship Model

### 1.1 Entities

| Entity | Owning Service | Description |
|---|---|---|
| `Customer` | (Identity / token) | Identified by `partnerId = hdfc_life` claim in token. |
| `HealthCoinWallet` | Salesforce | Per-customer wallet. Salesforce is the system of record. |
| `CoinLedgerEntry` | Salesforce | Append-only record of credit/debit events. |
| `RewardCatalogItem` | Salesforce + Strapi | Voucher template. Eligibility & business data in Salesforce; static UX data (image, T&C, copy) in Strapi. |
| `Voucher` | VoucherRX | An *instance* of a reward purchased by a customer. Single-use. Has lifecycle states. |
| `Order` | PayRx | A booking-level transaction (lab / doctor / pharmacy / OPD). |
| `VoucherApplication` | PayRx ↔ VoucherRX | Link between an `Order` and a `Voucher` representing an applied discount. |

### 1.2 Relationships

```mermaid
erDiagram
    Customer ||--|| HealthCoinWallet : "owns (in Salesforce)"
    HealthCoinWallet ||--o{ CoinLedgerEntry : "has many"
    Customer }o--o{ RewardCatalogItem : "is eligible for"
    RewardCatalogItem ||--o{ Voucher : "instantiated as"
    Customer ||--o{ Voucher : "purchases / owns"
    Voucher }o--|| CoinLedgerEntry : "purchase debits"
    Order ||--o| VoucherApplication : "may apply"
    VoucherApplication }o--|| Voucher : "uses (single-use)"
```

### 1.3 Voucher Lifecycle (State Machine)

The `Voucher` entity is the central artifact stitching coin-economy and order-economy.

```mermaid
stateDiagram-v2
    [*] --> Active : created on successful purchase (J-04)
    Active --> Redeemed : redemption confirmed (J-08)
    Active --> Expired : TTL elapsed
    Redeemed --> [*]
    Expired --> [*]
```

**Invariants**
- A voucher is single-use → `Active → Redeemed` is terminal.
- Redemption requires the voucher to be in `Active` state at the moment of redemption call.
- Expiry is computed against voucher metadata (TTL from `RewardCatalogItem` / Salesforce config).

### 1.4 Service Topology

```mermaid
flowchart LR
    WYH[WYH<br/>3rd party]
    FE[Frontend]
    IL[IntegrationLayer]
    VRX[VoucherRX]
    SF[Salesforce]
    STR[Strapi CMS]
    PRX[PayRx<br/>Orders + Payments]

    WYH --> IL --> SF
    FE --> VRX
    VRX --> SF
    VRX --> STR
    FE --> PRX
    PRX --> VRX
```

**Service responsibilities**

- **Frontend** — UX surface; rewards page, checkout.
- **IntegrationLayer** — boundary for inbound 3rd-party traffic (WYH).
- **VoucherRX** — orchestrator for the entire voucher lifecycle; system of record for `Voucher` instances; aggregates Salesforce (business) + Strapi (content).
- **Salesforce** — system of record for `HealthCoinWallet`, `CoinLedgerEntry`, and reward eligibility rules.
- **Strapi** — CMS for static reward content (image, copy, T&C).
- **PayRx** — order management + payment; consumer of voucher discounts during checkout.
- **WYH** — third-party trigger for coin credits.

---

## 2. Sub-Journey Catalog (Reusable Building Blocks)

Each sub-journey below is independently meaningful and is reused by one or more composite journeys (Section 3).

| ID | Sub-Journey | Trigger | Primary Entity Touched |
|---|---|---|---|
| J-01 | Coin Crediting | WYH event | `CoinLedgerEntry (Credit)` |
| J-02 | Transaction History Retrieval | Customer opens rewards page | `CoinLedgerEntry (read)` |
| J-03 | Eligible Rewards Listing | Customer opens rewards catalog | `RewardCatalogItem` |
| J-04 | Voucher Purchase | Customer clicks "Buy Voucher" | `Voucher (create)` + `CoinLedgerEntry (Debit)` |
| J-05 | Purchased Vouchers Listing | Customer views "My Vouchers" | `Voucher (read)` |
| J-06 | Voucher Qualification at Checkout | Customer reaches checkout | `Voucher (filter)` |
| J-07 | Voucher Presentation / Validation | Customer applies a voucher | `Voucher (validate)` |
| J-08 | Voucher Redemption | Customer clicks "Pay Now" | `Voucher (Active → Redeemed)` |

---

### J-01 — Coin Crediting

**Purpose:** WYH grants health coins to an HDFC customer; Salesforce ledger updated.

**Participants:** WYH → IntegrationLayer → Salesforce

```mermaid
sequenceDiagram
    participant WYH
    participant IL as IntegrationLayer
    participant SF as Salesforce

    WYH->>IL: POST /credit-coins {customer, amount}
    IL->>SF: Coin Credit API (type: Credit)
    SF-->>SF: Append CoinLedgerEntry (Credit)
    SF-->>IL: 200 OK
    IL-->>WYH: 200 OK
```

**Entities affected:** `CoinLedgerEntry` (new, type=Credit), wallet balance derived.
**Reused by:** Composite "End-to-end HDFC Rewards" (one-time pre-condition). Also reusable for any other partner-driven coin grant flow.

---

### J-02 — Transaction History Retrieval

**Purpose:** Show coin earning + burning history on the rewards page.

**Participants:** Frontend → VoucherRX → Salesforce

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant VRX as VoucherRX
    participant SF as Salesforce

    FE->>VRX: GET /api/customer/history
    VRX->>SF: BH_GetTransactionHistory(customer)
    SF-->>VRX: Ledger entries (credits + debits)
    VRX-->>FE: Normalized history payload
```

**Entities affected:** `CoinLedgerEntry` (read).
**Notes:** VoucherRX is a thin pass-through here; Salesforce is source of truth.
**Reused by:** Rewards page render, "view voucher purchase activity" view.

---

### J-03 — Eligible Rewards Listing

**Purpose:** Show the catalog of rewards the customer is eligible for, hydrated with content.

**Participants:** Frontend → VoucherRX → (Salesforce + Strapi)

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant VRX as VoucherRX
    participant SF as Salesforce
    participant STR as Strapi

    FE->>VRX: GET /voucher/list
    par
        VRX->>SF: BH_GetRewards(customer)
        SF-->>VRX: Eligible reward IDs + business data
    and
        VRX->>STR: Fetch static content for reward IDs
        STR-->>VRX: Images / T&C / copy
    end
    VRX-->>VRX: Merge business + content by reward ID
    VRX-->>FE: Combined reward catalog
```

**Entities affected:** `RewardCatalogItem` (read, hydrated).
**Composition pattern:** *Aggregator* — VoucherRX merges two sources keyed on reward ID. This pattern recurs anywhere catalog data needs hydration.

---

### J-04 — Voucher Purchase

**Purpose:** Spend coins to mint a `Voucher` instance.

**Participants:** Frontend → VoucherRX → Salesforce

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant VRX as VoucherRX
    participant SF as Salesforce

    FE->>VRX: POST /api/voucher/buy {rewardId, voucherCode, ...}
    VRX->>SF: POST BH_RewardsEligibility
    SF-->>VRX: eligible: true
    VRX->>SF: POST BH_CoinTransaction {type: Debit, amount: 400}
    SF-->>SF: Append CoinLedgerEntry (Debit)
    SF-->>VRX: Debit confirmed
    VRX-->>VRX: Create Voucher (status=Active, single-use)
    VRX-->>FE: Voucher created
```

**Entities affected:**
- `CoinLedgerEntry` — new (Debit).
- `Voucher` — new (status=`Active`).

**Critical concerns / open questions**
- **Atomicity:** debit + voucher creation are not in a single transaction. If voucher creation fails after Salesforce debit, a compensating credit must be issued. *Worth flagging for an explicit reconciliation path.*
- **Idempotency:** `POST /api/voucher/buy` should be idempotent on a client-supplied key to prevent double-debit on retries.

---

### J-05 — Purchased Vouchers Listing

**Purpose:** List a customer's vouchers with their current status.

**Participants:** Frontend → VoucherRX

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant VRX as VoucherRX

    FE->>VRX: GET /api/voucher/list/purchased
    VRX-->>VRX: Read Voucher store; compute live status
    VRX-->>FE: [{voucherCode, discountPct, status: Active|Expired|Redeemed}]
```

**Entities affected:** `Voucher` (read).
**Notes:** `status` is derived: stored state + TTL check at read time (so an `Active`-but-expired voucher surfaces correctly without a background sweeper, *provided VoucherRX computes expiry on read*).
**Reused by:** Rewards page "My Vouchers" tile, post-redemption refresh, customer support views.

---

### J-06 — Voucher Qualification at Checkout

**Purpose:** Given an order context, surface vouchers the customer can use *here*.

**Participants:** Frontend → VoucherRX

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant VRX as VoucherRX

    FE->>VRX: POST /api/health-pay/qualification/voucher {orderContext}
    VRX-->>VRX: Filter purchased vouchers by<br/>(status=Active) ∧ (applies to this order type)
    VRX-->>FE: Eligible vouchers for this checkout
```

**Entities affected:** `Voucher` (filter).
**Composition note:** internally reuses J-05's read path, then layers order-context filtering. A clean place to expose voucher–order applicability rules.

---

### J-07 — Voucher Presentation / Validation

**Purpose:** When a customer selects a voucher, validate and compute the discount amount before payment.

**Participants:** Frontend → PayRx → VoucherRX

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant PRX as PayRx
    participant VRX as VoucherRX

    FE->>PRX: Apply voucher to cart
    PRX->>VRX: POST /api/health-pay/presentation {voucherCode, order}
    VRX-->>VRX: Validate (exists, Active, applicable, single-use unredeemed)
    VRX-->>PRX: {valid: true, discountAmount}
    PRX-->>FE: Updated cart with discount
```

**Entities affected:** `Voucher` (validate, no state change).
**Notes:** Validation here is **read-only** — it only previews. State change happens only on redemption (J-08).

---

### J-08 — Voucher Redemption

**Purpose:** On "Pay Now", finalize the voucher use; transition `Active → Redeemed`.

**Participants:** Frontend → PayRx → VoucherRX

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant PRX as PayRx
    participant VRX as VoucherRX

    FE->>PRX: Pay Now
    PRX->>VRX: POST /api/health-pay/redemption {voucherCode, orderId}
    VRX-->>VRX: Re-validate (Active, applicable)
    VRX-->>VRX: Atomically mark Voucher = Redeemed (link orderId)
    VRX-->>PRX: Redemption confirmed
    PRX-->>PRX: Proceed with payment
    PRX-->>FE: Order placed
```

**Entities affected:**
- `Voucher` — `Active → Redeemed`, linked to `orderId`.
- `VoucherApplication` — created (Order ↔ Voucher link).

**Critical concerns / open questions**
- **Re-validation:** redemption must re-check (not trust J-07's earlier validation) because the voucher could have been redeemed elsewhere in between.
- **Concurrency:** redemption must be atomic / locked on `voucherCode` to prevent double-redemption from concurrent requests.
- **Failure mode:** if PayRx payment fails after redemption, who reverts the voucher? Is `Redeemed → Active` allowed (compensation), or is redemption tied to PayRx commit (two-phase)?

---

## 3. Composite Journey — End-to-End HDFC Rewards

### 3.1 Sub-journey composition

```mermaid
flowchart TD
    J01[J-01<br/>Coin Crediting]
    J02[J-02<br/>Transaction History]
    J03[J-03<br/>Eligible Rewards List]
    J04[J-04<br/>Voucher Purchase]
    J05[J-05<br/>Purchased Vouchers List]
    J06[J-06<br/>Qualification at Checkout]
    J07[J-07<br/>Presentation / Validation]
    J08[J-08<br/>Redemption]

    J01 --> J02
    J01 --> J03
    J03 --> J04
    J04 --> J02
    J04 --> J05
    J05 --> J06
    J06 --> J07
    J07 --> J08
    J08 --> J05
```

### 3.2 Narrative timeline

1. **Earn coins** — WYH credits coins via **J-01**. Wallet balance = 1000.
2. **View balance & history** — Customer opens rewards page → **J-02**.
3. **Browse rewards** — Customer views eligible rewards → **J-03**.
4. **Buy voucher** — Customer purchases an 80% discount voucher for 400 coins → **J-04**. Wallet = 600. New `Voucher` (`Active`).
5. **Verify** — Customer re-opens rewards page → **J-02** shows the debit; **J-05** shows the new `Active` voucher.
6. **Apply at checkout** — Customer starts a lab/doctor/pharmacy/OPD booking →
   - **J-06** lists eligible vouchers for the order.
   - **J-07** validates and previews discount.
7. **Pay** — Customer clicks Pay Now → **J-08** redeems voucher; PayRx completes payment.
8. **Post-purchase** — Customer revisits rewards page → **J-05** now shows the voucher as `Redeemed`.

---

## 4. Reusability Map

| Sub-Journey | Other contexts where it's reusable |
|---|---|
| J-01 | Any partner-driven coin grant (other than HDFC), promo coin grants, refund-as-coins. |
| J-02 | Customer support tooling, statement generation, audit views. |
| J-03 | Any partner's rewards catalog (parameterize on `partnerId`); also generic catalog hydration pattern. |
| J-04 | Same shape works for any future partner with a Salesforce-backed wallet. |
| J-05 | Used by rewards page, by checkout (J-06 builds on it), and by customer support. |
| J-06 | Reused for *any* PayRx checkout surface (lab, doctor, pharmacy, OPD). |
| J-07 | Same — channel-agnostic validation. |
| J-08 | Same — channel-agnostic redemption. |

The rule of thumb: **anything that touches `Voucher` lifecycle or `CoinLedgerEntry` is owned by VoucherRX/Salesforce respectively, and can be reused as a standalone sub-journey across partners and order channels.**

---

## 5. Cross-Cutting Concerns / Open Questions

These are areas where the current journey description is under-specified and likely worth pinning down before implementation hardens.

1. **Atomicity of J-04 (Debit + Voucher create).**
   Salesforce debit succeeds, VoucherRX voucher creation fails. Compensating credit? Outbox pattern in VoucherRX with reconciliation against Salesforce ledger?

2. **Idempotency keys.**
   `POST /api/voucher/buy` and `POST /api/health-pay/redemption` are both money-affecting. Both should accept and enforce idempotency keys.

3. **Voucher expiry semantics.**
   Is `Expired` computed on read (lazy) or stored via a sweeper (eager)? Lazy is simpler and matches J-05's behavior, but auditors may prefer an explicit state transition event in the ledger.

4. **Redemption ↔ payment coupling (J-08).**
   What happens if PayRx payment fails *after* VoucherRX has marked the voucher `Redeemed`? Options: two-phase (reserve → commit), compensation event, or order-payment must succeed before redemption call.

5. **Concurrency on redemption.**
   Single-use vouchers need a serialization guarantee (DB unique constraint on `(voucherCode, status=Redeemed)` or equivalent locking) to prevent double-spend.

6. **Source of truth for wallet balance.**
   Frontend should never compute balance — always read derived value from Salesforce via VoucherRX. Confirm no caching layer drifts.

7. **Strapi ↔ Salesforce content key alignment.**
   Reward IDs must be the join key between Salesforce business records and Strapi content entries. Ownership of this mapping (and how missing Strapi entries are handled in J-03) should be explicit.

---

## 6. Glossary

- **Health Coin** — virtual currency credited to a customer's HDFC wallet by partners (e.g., WYH). Convertible to vouchers at fixed rates defined per `RewardCatalogItem`.
- **Voucher** — single-use, customer-owned discount artifact minted by VoucherRX after a successful coin debit.
- **Single-use** — voucher transitions `Active → Redeemed` exactly once and cannot be re-applied.
- **Ledger** — append-only sequence of `CoinLedgerEntry` records in Salesforce; the wallet balance is derived from the ledger.
