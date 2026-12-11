# DhanSetu — Multi-Bank Statements, Salary & Company Reconciliation Ledger

![Version](https://img.shields.io/badge/version-v1.4.0-1B365D?style=flat-square)
![Architecture](https://img.shields.io/badge/architecture-Single--File_HTML-059669?style=flat-square)
![Currency](https://img.shields.io/badge/currency-All_World_Currencies_(ISO_4217)-D97706?style=flat-square)
![Cloud Sync](https://img.shields.io/badge/sync-GitHub_Secret_Gist-335C67?style=flat-square)
![Privacy](https://img.shields.io/badge/privacy-Local--First_%2B_SHA256_PIN-0F172A?style=flat-square)

**DhanSetu** (`v1.5.0`) is a zero-backend, local-first personal finance, multi-bank passbook, and **custodian salary/company reconciliation** web application packaged inside a single self-contained `index.html` file.

Built for professionals, remote consultants, and custodians who manage **personal expenses, backdated salaries, and company/office funds across multiple bank accounts**, DhanSetu keeps your real bank passbook balances 100% accurate while giving you a **zero double-counting reconciliation lens** to know exactly how much salary you earned, how much you used, and how much you owe the company.

---

## What's New in v1.5.0

- **Flexible Multi-Part Transaction Splits (`tx.reconSplits`):** Break down past, settled, or new entries into 1, 2, 3, or more equal or uneven shares across **Money I Used (-)**, **Paid for Company (-)**, **From My Own Money (-)**, **Company Money (+)**, **My Own Money (+)**, or **Unreviewed Portion** with live exact-sum validation while keeping raw bank passbooks untouched.
- **1-Click Take / Transfer My Earned Salary:** Auto-fills your remaining earned salary (`Can Still Take`) and supports one-click **Withdraw / Payout From Bank** or **Transfer to My Other Bank** (crediting your personal bank/cash account as `My Own Money (+)`).
- **Strict Zero-Floor (`0.00` Minimum) Balance Protection:** Prevents outgoing expenses, transfers, bill/EMI payments, salary payouts, or bank-deducted loans from pushing any bank or cash account below `0.00`, with live available balance hints.
- **Bank-Linked Money Lent & Same-Bank Return Reconciliation:** Lend directly from any bank or cash wallet and route repayments back to the same bank with automatic tally bucket reconciliation.
- **Streamlined Nepal Bank Setup & Cascade Edit/Rename:** Defaults to `Muktinath Bank`, `Sunrise Bank`, and `NPR Cash` (auto-cleaning legacy/unused clutter), includes an optional on-demand Nepal bank quick-picker, scales grids dynamically across 2, 3, 4+ separate accounts, and adds inline `Edit` / cascade rename across Settings and tabs.
- **Unified Fintech UI Across All Tabs & Modals:** Matches the new Dashboard command banner, elevated KPI cards, digital passbook cards, repayment progress bars, and responsive mobile navigation while preserving `localStorage`, JSON Smart-Merge, SHA-256 PIN lock, and GitHub Secret Gist (`dhansetu_cloud_backup.json`) sync.
