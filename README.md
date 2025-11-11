# 🟧 **OrangeVault Protocol**

**Next-Generation Bitcoin-Native Lending Infrastructure Built on Stacks Layer 2**

---

## 📘 Overview

**OrangeVault** is a Bitcoin-native decentralized lending protocol built on the **Stacks Layer 2** blockchain. It introduces a fully permissionless and over-collateralized borrowing system where users can deposit **STX** as collateral to borrow against their positions.

Designed for **institutional-grade reliability**, OrangeVault leverages **autonomous liquidation**, **dynamic risk parameters**, and **non-custodial smart contracts** to deliver secure, transparent, and efficient capital allocation within the Bitcoin economy.

---

## 🏗️ System Overview

OrangeVault functions as a **decentralized lending marketplace** operating directly atop the Bitcoin network through Stacks smart contracts. Users interact with the protocol by:

1. **Depositing STX** as collateral.
2. **Borrowing STX** against their deposited assets (over-collateralized).
3. **Repaying loans** or **withdrawing collateral** while maintaining a healthy collateral ratio.
4. **Liquidating** undercollateralized positions to maintain systemic solvency.

The protocol enforces safety and efficiency via **on-chain risk parameters** and **automated state management**.

---

## 🧩 Contract Architecture

The OrangeVault smart contract is implemented in **Clarity**, Stacks’ predictable and non-Turing-complete language, ensuring full transparency and verifiability of protocol behavior.

### **Core Components**

| Component                    | Type               | Description                                                                             |
| ---------------------------- | ------------------ | --------------------------------------------------------------------------------------- |
| **Protocol Constants**       | Configuration      | Defines system limits, ratios, and error codes.                                         |
| **Data Variables**           | Global State       | Tracks deposits, borrows, fees, and collateral ratios.                                  |
| **Mappings**                 | Persistent Storage | Maintains loan records and user portfolio data.                                         |
| **Utility Functions**        | Internal Logic     | Handles collateral ratio computation, interest accrual, and position updates.           |
| **Public Functions**         | User Actions       | Deposit, borrow, repay, withdraw, and liquidate.                                        |
| **Administrative Functions** | Governance         | Adjusts key parameters like collateral ratio, liquidation threshold, and protocol fees. |

---

## ⚙️ Key Functional Modules

### **1. Collateral Management**

* Users deposit STX tokens as collateral.
* Deposits are recorded in the `user-positions` mapping.
* Total system deposits tracked via `total-deposits`.

### **2. Borrowing Mechanism**

* Loans are over-collateralized based on `minimum-collateral-ratio`.
* Users can borrow STX up to a safe threshold determined by collateral value.
* Protocol enforces maximum safety margins to prevent systemic risk.

### **3. Repayment & Withdrawals**

* Borrowers can repay debt partially or fully.
* Withdrawals are only allowed if the user maintains a safe post-withdrawal ratio.

### **4. Liquidation Engine**

* Monitors user positions and identifies undercollateralized loans.
* When collateral ratio falls below `liquidation-threshold`, third parties can trigger liquidation.
* Collateral is seized and loan positions cleared atomically.

### **5. Governance & Risk Controls**

* Only the **Contract Owner** (set at deployment) can modify protocol-level parameters.
* Adjustable parameters include:

  * **`minimum-collateral-ratio`**: Lending safety threshold.
  * **`liquidation-threshold`**: Ratio below which liquidation is permitted.
  * **`protocol-fee`**: Fee applied to borrowing or liquidation events.

---

## 🧠 Data Flow (Simplified)

```
+-------------------+
|     User Wallet   |
+-------------------+
         |
         | (1) Deposit STX
         v
+-------------------+
| OrangeVault       |
|  Smart Contract   |
+-------------------+
 |       |        |
 | (2) Borrow STX  |
 | (3) Repay Loan  |
 | (4) Withdraw    |
 | (5) Liquidate   |
 v                 v
+-----------------------+
|  On-chain State       |
|  - total-deposits     |
|  - total-borrows      |
|  - user-positions     |
|  - loans (per-user)   |
+-----------------------+
```

All transactions and state updates are **atomic and immutable**, ensuring that collateral and borrow balances remain synchronized at all times.

---

## 🔐 Security & Risk Management

* **Over-Collateralization:** Guarantees system solvency under adverse market conditions.
* **Dynamic Ratios:** Parameters can be tuned by governance to adapt to volatility.
* **Autonomous Liquidation:** Maintains capital efficiency and minimizes bad debt.
* **No Custodial Risk:** All assets are managed directly on-chain, governed by immutable smart contracts.
* **Transparent Accounting:** Every collateral and borrow action is traceable via public contract state.

---

## 📊 Protocol Parameters (Defaults)

| Parameter                    | Default | Description                                     |
| ---------------------------- | ------- | ----------------------------------------------- |
| **Minimum Collateral Ratio** | `150%`  | Minimum ratio required to open/maintain a loan. |
| **Liquidation Threshold**    | `130%`  | Trigger ratio for liquidation events.           |
| **Protocol Fee**             | `1%`    | Fee applied on interest or liquidation revenue. |
| **Max Collateral Ratio**     | `500%`  | System upper bound to prevent unsafe borrowing. |

---

## 🧾 Public Entry Points

| Function                   | Description                                            |
| -------------------------- | ------------------------------------------------------ |
| `(deposit)`                | Deposit STX as collateral.                             |
| `(borrow amount)`          | Borrow STX against deposited collateral.               |
| `(repay amount)`           | Repay borrowed STX.                                    |
| `(withdraw amount)`        | Withdraw collateral if ratio remains healthy.          |
| `(liquidate user)`         | Trigger liquidation for undercollateralized positions. |
| `(get-user-position user)` | Read-only: view a user’s portfolio.                    |
| `(get-protocol-stats)`     | Read-only: retrieve system metrics.                    |

---

## ⚙️ Administrative Functions

| Function                                    | Description                       |
| ------------------------------------------- | --------------------------------- |
| `(set-minimum-collateral-ratio new-ratio)`  | Adjust lending safety ratio.      |
| `(set-liquidation-threshold new-threshold)` | Update liquidation trigger ratio. |
| `(set-protocol-fee new-fee)`                | Modify protocol revenue fee.      |

All administrative actions are **restricted to the contract owner**, ensuring controlled governance.

---

## 🧩 Technical Highlights

* Built entirely in **Clarity**, ensuring transparent, verifiable logic.
* **Non-upgradable contract** architecture for maximum trustlessness.
* **Atomic state management**: prevents partial updates or inconsistent balances.
* **Error-handling** with descriptive codes for predictable transaction flow.

---

## 🪙 Future Integrations

OrangeVault is designed for extensibility with:

* **Bitcoin-native wrapped assets** via Stacks’ Bitcoin interoperability.
* **Flash liquidation bots** for high-speed risk management.
* **Institutional integrations** through on-chain risk APIs.

---

## 📜 License

This project is licensed under the **MIT License**.
© 2025 OrangeVault Protocol. All rights reserved.

---

## 🧑‍💻 Contributors

* **Lead Clarity Engineer:** [Your Name]
* **Protocol Architect:** [Your Name or Team]
* **Auditors:** Independent security partners (TBA)
