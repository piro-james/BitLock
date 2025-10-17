# 🧱 BitLock Protocol

### Transform Idle Bitcoin into Productive Capital

---

## 🪙 Overview

**BitLock Protocol** enables **trustless Bitcoin-backed collateralization** on the **Stacks blockchain**, allowing users to **mint stablecoins** or access **on-chain liquidity** without selling their BTC.

By locking Bitcoin as collateral, users can safely borrow stable assets while retaining full ownership and price exposure to their BTC holdings. The system enforces overcollateralization through **algorithmic risk controls**, **on-chain oracles**, and **automated liquidation safeguards**.

---

## ⚙️ System Architecture

BitLock integrates three primary on-chain layers:

| Layer                | Description                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------ |
| **Collateral Layer** | Handles Bitcoin deposits and tracks locked collateral balances.                                  |
| **Loan Layer**       | Manages loan issuance, repayment, and liquidation logic.                                         |
| **Oracle Layer**     | Feeds verified BTC/STX price data to maintain accurate collateral valuation and risk monitoring. |

### Key Design Pillars

1. **Trustless Collateralization** — No custodians; collateral remains bound by Clarity logic.
2. **Transparent Liquidation Mechanism** — Automatic and deterministic liquidation when collateral ratio falls below protocol thresholds.
3. **Adaptive Risk Controls** — Protocol-level parameters configurable only by the contract owner or DAO governance.
4. **Composable Infrastructure** — Designed to integrate with future lending, stablecoin, or DeFi primitives on Stacks.

---

## 🧩 Contract Architecture

### Core Components

| Module                                           | Purpose                                                                                        |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| **Platform Config**                              | Stores initialization state, risk parameters, and global metrics.                              |
| **Loan Registry (`loans`)**                      | Tracks all loan positions with borrower metadata, loan amount, collateral, and interest rates. |
| **User Loan Index (`user-loans`)**               | Maintains a list of active loans for each borrower for quick retrieval and loan tracking.      |
| **Collateral Price Feeds (`collateral-prices`)** | Oracle-managed mapping that provides real-time BTC and STX price references.                   |

---

### Key Variables

| Variable                   | Description                                                       |
| -------------------------- | ----------------------------------------------------------------- |
| `platform-initialized`     | Tracks whether the protocol has been activated.                   |
| `minimum-collateral-ratio` | Minimum ratio required to maintain a healthy loan (default 150%). |
| `liquidation-threshold`    | Ratio below which liquidation is triggered (default 120%).        |
| `platform-fee-rate`        | Base platform fee percentage for protocol operations.             |
| `total-btc-locked`         | Aggregate amount of BTC locked across all positions.              |
| `total-loans-issued`       | Total number of loans issued since protocol inception.            |

---

## 🔁 Data Flow (Simplified)

```
   ┌──────────────────────┐
   │  User deposits BTC   │
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │  Loan Request        │
   │  - Collateral Check  │
   │  - Ratio Validation  │
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │  Loan Issuance       │
   │  - Record in Map     │
   │  - Add to User Index │
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │  Oracle Update       │
   │  - BTC/STX Price     │
   │  - Trigger Check     │
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │  Liquidation / Repay │
   │  - Status Update     │
   │  - Collateral Unlock │
   └──────────────────────┘
```

---

## 🔒 Key Functional Areas

### **1. Initialization**

```clarity
(initialize-platform)
```

Activates the protocol and sets default parameters. Only the contract owner can call this function.

---

### **2. Collateral Management**

```clarity
(deposit-collateral (amount uint))
```

Locks BTC as collateral within the protocol, contributing to `total-btc-locked`.

---

### **3. Loan Issuance**

```clarity
(request-loan (collateral uint) (loan-amount uint))
```

Creates a loan position if the deposited collateral meets the minimum ratio requirement.

---

### **4. Loan Repayment**

```clarity
(repay-loan (loan-id uint) (amount uint))
```

Repays the active loan, including accrued interest, and unlocks the associated collateral.

---

### **5. Oracle Update**

```clarity
(update-price-feed (asset (string-ascii 3)) (new-price uint))
```

Allows the contract owner or a verified oracle to update BTC/STX prices.
Triggers potential liquidation checks via internal mechanisms.

---

### **6. Risk & Liquidation**

Automated health checks continuously monitor the collateral ratio:

* If **collateral ratio ≤ liquidation threshold**, the position is **liquidated**.
* The borrower’s loan is closed and collateral seized by the protocol.

---

## 🧮 Mathematical Logic

| Function                 | Formula                                     | Description                                 |
| ------------------------ | ------------------------------------------- | ------------------------------------------- |
| **Collateral Ratio**     | `collateral_value / loan_value * 100`       | Determines loan health.                     |
| **Interest Calculation** | `(principal * rate * blocks) / (100 * 144)` | Simple block-based interest accrual.        |
| **Liquidation Trigger**  | `ratio ≤ liquidation-threshold`             | Automatically invokes `liquidate-position`. |

---

## 🧰 Administrative Controls

| Function                       | Purpose                                |
| ------------------------------ | -------------------------------------- |
| `update-collateral-ratio`      | Adjust minimum collateral ratio.       |
| `update-liquidation-threshold` | Adjust liquidation margin.             |
| `update-price-feed`            | Set or update collateral asset prices. |

All administrative functions are **owner-restricted** to prevent unauthorized governance changes.

---

## 🧠 Design Considerations

* **Clarity Determinism** ensures no hidden execution paths or unverified logic.
* **Protocol Safety** depends on accurate oracle pricing — ideally sourced from a decentralized oracle network.
* **Upgradability** can be achieved through modular contract architecture and proxy-based delegation patterns (future versions).
* **Composable Extension** — BitLock can integrate with DeFi protocols to enable synthetic asset minting, leveraged staking, or decentralized stablecoin issuance.

---

## 🧾 Example Usage

```clarity
;; User deposits BTC collateral
(contract-call? .bitlock deposit-collateral u100000)

;; Request a loan
(contract-call? .bitlock request-loan u100000 u50000)

;; Repay a loan
(contract-call? .bitlock repay-loan u1 u51000)

;; Admin updates BTC price
(contract-call? .bitlock update-price-feed "BTC" u65000000000)
```

---

## 📊 Protocol Metrics (Accessible via Read-Only Functions)

| Function             | Returns                                                       |
| -------------------- | ------------------------------------------------------------- |
| `get-platform-stats` | Global platform metrics including total loans and collateral. |
| `get-loan-details`   | Details of a specific loan ID.                                |
| `get-user-loans`     | All active loans associated with a user.                      |
| `get-valid-assets`   | List of supported collateral assets.                          |

---

## 📜 License

**MIT License** — Open-source, transparent, and free for protocol development and research.
