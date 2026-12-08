# DhanSetu — Multi-Bank Statements, Salary & Company Reconciliation Ledger

![Version](https://img.shields.io/badge/version-v1.4.0-1B365D?style=flat-square)
![Architecture](https://img.shields.io/badge/architecture-Single--File_HTML-059669?style=flat-square)
![Currency](https://img.shields.io/badge/currency-All_World_Currencies_(ISO_4217)-D97706?style=flat-square)
![Cloud Sync](https://img.shields.io/badge/sync-GitHub_Secret_Gist-335C67?style=flat-square)
![Privacy](https://img.shields.io/badge/privacy-Local--First_%2B_SHA256_PIN-0F172A?style=flat-square)

**DhanSetu** (`v1.4.0`) is a zero-backend, local-first personal finance, multi-bank passbook, and **custodian salary/company reconciliation** web application packaged inside a single self-contained `index.html` file.

Built for professionals, remote consultants, and custodians who manage **personal expenses, backdated salaries, and company/office funds across multiple bank accounts**, DhanSetu keeps your real bank passbook balances 100% accurate while giving you a **zero double-counting reconciliation lens** to know exactly how much salary you earned, how much you used, and how much you owe the company.

---

## What's New in v1.4.0

This release upgrades DhanSetu into a unified **multi-bank passbook ledger**, **global single-currency tracker**, and **non-destructive Salary & Company Reconciliation Engine** on top of **100% free GitHub Secret Gist Cloud Sync**.

### 🧮 Zero Double-Counting Salary & Company Reconciliation
- **One-by-One Transaction Sorting:** Classify every ledger entry in one tap—tag incoming deposits as **Company Money** or **My Own Money**, and tag outgoing expenses as **Money I Used** (deducts from earned salary), **Paid for Company**, or **From My Own Money**—while keeping your raw **Transactions** and **Bank Statements** 100% untouched.
- **Unreviewed Queue & Live Progress Tracker:** Filter by **Unreviewed Only (Sort Next)** and track your sorting progress (`Reviewed / Total`) to clean up months of past statement entries without losing your place.
- **Exact-Date & Backdated Salary Cycles:** Add backdated or overlapping salary entitlement periods using exact **From Date**, **To Date**, and **Settled / Entry Date** fields. Cycles tally against the money you used without creating duplicate bank deductions.
- **Live 4-Box Settlement Scoreboard:**
  1. **My Salary Balance:** `Earned Salary − Money I Used` (`Can Still Take` vs. `Overused Beyond Salary`)
  2. **Need to Pay Company:** `Company Money In − Earned Salary − Paid for Company` (+ optional manual office dues)
  3. **My Own Separate Money:** `My Own Money In − From My Own Money Out`
  4. **Bank Cash Reality Check:** `Actual Bank Cash Left − Need to Pay Company`

### 🏦 Multi-Bank Passbooks & Global Single-Currency Engine
- **All World Currencies (ISO 4217):** Live **Active Ledger Currency** switcher in the Top Header and Settings (`NPR`, `AUD`, `USD`, `EUR`, `GBP`, `INR`, `AED`, `JPY`, and 150+ world currencies), updating every card, passbook statement, modal, chart, and CSV export immediately.
- **Individual Bank Passbook Statements:** Streamlined starter setup featuring **Muktinath Bank** and **Sunrise Bank** as primary statements alongside **Esewa/Khalti/ConnectIPS**, **Remittance**, and **NPR Cash** (100% customizable per user), complete with inline **Opening Balance** editing, **Bank-to-Bank Transfers (`⇄`)**, and **"How Much I Need to Pay"** balance coverage checks.
- **Filterable Incoming / Expense Ledger & Mobile UI:** One-click sub-tabs (`Incoming Money (+)`, `Expenses Out (-)`, `Money I Used / Salary`, `Company In & Paid`, `Bank Transfers (⇄)`), exact `From Date → To Date` filters, and an upgraded mobile bottom navigation bar with `viewport-fit=cover` safe-area gesture padding.

### ☁️ Cloud Sync, Auto-Migration & Privacy
- **GitHub Secret Gist Auto-Sync:** Sync transactions, 1-by-1 reconciliation tags (`reconScope`), exact-date salary cycles (`salaryPeriods`), and active currency across phone, laptop, and PC using a GitHub Personal Access Token (`gist` scope only) with duplicate-safe Smart-Merge.
- **Legacy JSON Auto-Mapper & Permanent Deletions:** Automatically maps legacy JSON account names (`NPR Bank Account (Nabil/NIC)` → `Muktinath Bank`, `Sunrise Bank (NPR)` → `Sunrise Bank`) on import and keeps deleted categories or accounts permanently removed via `deletedLists`.
- **Two-Way Loan Tracking & PIN Security:** Dedicated **Debts I Owe** (borrowings & EMIs) and **Money Lent** (borrower receivables) tabs, protected locally by an optional **4-digit SHA-256 startup PIN lock**.

---

## 🚀 Quick Start & Deployment

### Run Locally
1. Download or clone this repository.
2. Open `index.html` directly in any modern desktop or mobile browser—no build step, server, or `npm install` required.

### Host Free on GitHub Pages
1. Push `index.html` and `README.md` to your GitHub repository's `main` branch.
2. Go to **Repository Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** → choose `main` / `/ (root)` → click **Save**.
4. Open your live URL on mobile and tap **Add to Home Screen** for a full-screen app experience.

---

## 🔄 Setting Up Cross-Device Cloud Sync (Optional)

1. On GitHub, go to **Settings → Developer settings → Personal access tokens → Tokens (classic)**.
2. Generate a new token with **only** the **`gist`** scope checked.
3. In DhanSetu, open **Settings & Sync → GitHub Secret Gist Cloud Sync**, paste your `ghp_...` token, leave Gist ID blank, and click **Save Sync Credentials**.
4. Click **↑ Push to Cloud** on your first device, then paste the same token on your phone or secondary laptop and click **Cloud Sync** in the header—DhanSetu auto-discovers your `dhansetu_cloud_backup.json` Secret Gist and merges your ledger, salary cycles, and 1-by-1 tags automatically.

---

## 📁 Data Portability & Exports

- **Full JSON Backup / Restore:** Export complete state snapshots (`Export Full JSON`), merge external statement backups without duplicates (`Smart-Merge Import JSON`), or clean-restore (`Overwrite Restore JSON`).
- **CSV Spreadsheet Exports:** One-click CSV exports for **Filtered Transactions**, **Individual Bank Passbook Statements**, and the **Salary & Company Reconciliation Tally**.

---

## 🔒 Privacy Architecture

DhanSetu has **zero analytics, zero tracking servers, and zero third-party databases**. All financial data lives strictly in your browser's `localStorage` and, if configured, inside an unlisted **Secret Gist** owned by your personal GitHub account.
