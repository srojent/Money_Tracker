# DhanSetu — Multi-Bank Statements, Salary & Company Reconciliation Ledger

![Version](https://img.shields.io/badge/version-v1.6.0-1B365D?style=flat-square)
![Architecture](https://img.shields.io/badge/architecture-Single--File_HTML-059669?style=flat-square)
![Currency](https://img.shields.io/badge/currency-All_World_Currencies_(ISO_4217)-D97706?style=flat-square)
![Cloud Sync](https://img.shields.io/badge/sync-GitHub_Secret_Gist-335C67?style=flat-square)
![Privacy](https://img.shields.io/badge/privacy-Local--First_%2B_SHA256_PIN-0F172A?style=flat-square)

**DhanSetu** (`v1.6.0`) is a zero-backend, local-first personal finance, multi-bank passbook, and **custodian salary/company reconciliation** web application packaged inside a single self-contained `index.html` file.

Built for professionals, remote consultants, and custodians who manage **personal expenses, backdated salaries, and company/office funds across multiple bank accounts**, DhanSetu keeps your real bank passbook balances 100% accurate while giving you a **zero double-counting reconciliation lens** to know exactly how much salary you earned, how much you used, and how much you owe the company.

---
## ✨ What's New in v1.6.0

### 1. Dedicated "Insights & Invest" Tab (`#tab-insights`)
* **Monthly Earning vs. Spending & Net Saved Chart:** Combo bar-and-line timeline tracking monthly inflows, monthly outflows, and net retained savings, complete with rolling monthly averages (`Avg Monthly In`, `Avg Monthly Spend`, `Avg Monthly Saved`) and an automatic **Peak Spend** month callout.
* **Personal Wealth vs. All Ledger Lens (`My Personal Wealth` ⇄ `All Ledger Flows`):** Filters out company pass-through deposits/expenses, loan principal movements, and internal 1-click salary bank transfers so personal lifestyle metrics are never distorted by custodian funds.
* **Interactive Category Doughnut Chart & Ranked Leaderboard:** Switchable between **Expenses** and **Income**, featuring a **Month Period selector** (`All Months Combined` or specific `YYYY-MM` months), top-category center callout, and ranked progress bars showing exact amounts and percentage shares.

### 2. 50 / 30 / 20 Savings Pattern & Safe Surplus Investment Planner
* **Earning vs. Spending Balance Meter:** Calculates your personal **Savings Rate (%)** and benchmarks personal inflows against illustrative **Core Essentials ($\le 50\%$)**, **Lifestyle & Flexible ($\le 30\%$)**, and **Net Retained Savings ($\ge 20\%$)** targets with dynamic status feedback.
* **Safe Investable Surplus Allocator:** Computes true free cash *after* reserving Company Payables, upcoming bills, and scheduled loan EMIs, tracks progress against an estimated **3-Month Emergency Cushion**, and provides adjustable `%` allocation sliders across four customizable buckets:
  1. *Emergency Liquid Cushion* (High-Interest Savings / Call Account — default $35\%$)
  2. *Steady Yield Fixed Deposit* (Nepal Bank FD / Digital FD — default $30\%$)
  3. *Systematic Long-Term Growth* (Open-Ended Mutual Fund SIP / Primary IPOs — default $25\%$)
  4. *Goal / Gold & Skill Reserve* (Dedicated Goal Sub-Account / Assets — default $10\%$)
* **Synced Preferences:** Custom slider weights save automatically under `appState.investmentMix` and sync across devices via JSON export/import and GitHub Secret Gist.

### 3. Fixed Full-Height Left Sidebar & Leaner Executive Overview
* **Locked Single-Row Top Header & Fixed Left Pill Sidebar:** Moved primary navigation on tablet and laptop ($\ge 768\text{px}$) to a stationary, full-height left vertical pill rail (`position: fixed` from below the header to `bottom: 0`), eliminating empty scroll gaps while keeping quick actions (`Sky Glass` / `Ocean Dusk` toggle, currency switcher, Cloud Sync, `+ In`, `- Out`, `⇄ Transfer`) in a slim $64\text{px}$ top bar.
* **Live Sidebar Wealth Pulse & Mobile Dock Update:** Added a compact **Savings Rate & Invest Pool** summary card anchored at the bottom of the left rail (with 1-click jump to *Insights & Invest*) and added **Insights** directly to the floating mobile bottom dock.
* **Decluttered Overview Dashboard:** Streamlined **Overview** to focus strictly on daily essentials—Total Bank & Cash Balance, Free Surplus, embedded Passbook Wallets, the 4 core KPI tiles, Custodian Limit + Passbook Liquidity + Tally Split charts, and the 5 most recent activities.

### 4. Dual Nature-Inspired 60 : 30 : 10 Theme Engine (`Sky Glass` ⇄ `Ocean Dusk`)
* **1-Click Sun / Moon Header Toggle:** Instant switching between **Sky Glass** (cool Himalayan rain-sky canvas `#ABC7D8` with frosted sea-glass cards `#D3E6F1` — zero harsh white glare) and **Ocean Dusk** (midnight lake canvas `#07131E` with elevated ocean-slate cards `#102437`), with automatic `localStorage` persistence and dynamic Chart.js re-theming.

---

## 🛡️ Core Features Preserved Unchanged
* **Passbooks & Zero-Floor (`0.00`) Protection:** `Muktinath Bank`, `Sunrise Bank`, and `NPR Cash` defaults, optional Nepal Bank quick-picker, inline cascade rename, tombstoned deletions, and strict `0.00` minimum balance checks across outflows, edits, bills, loans, and deletions.
* **Custodian & Salary Reconciliation:** Backdated/exact-date salary entitlement cycles, 4-box settlement scoreboard, 1-by-1 tagging, multi-part equal/uneven transaction splits (`reconSplits`), and 1-click salary withdrawals/bank transfers.
* **Loans, Security & Sync:** Same-bank auto-reconciled **Money Lent**, **Debts & EMI** tracking, 150+ ISO 4217 currencies, CSV/JSON exports, local SHA-256 4-digit startup PIN lock, and GitHub Secret Gist Smart-Merge sync.

---

## 🚀 Upgrade Notes
1. Replace your existing `index.html` with the `v1.6.0` build (and optionally update the `<title>` and header badge text from `v1.5.0` to `v1.6.0` if not yet bumped).
2. Hard-refresh your browser (`Ctrl + Shift + R` on Windows/Linux or `Cmd + Shift + R` on macOS).
3. Your existing `localStorage` ledger and GitHub Secret Gist sync will load automatically with default `35 / 30 / 25 / 10` investment allocation weights ready in **Insights & Invest**.
