# DhanSetu — AUD ⇄ NPR Personal Finance & Two-Way Loan Tracker

![Version](https://img.shields.io/badge/version-v1.2.0-1B365D?style=flat-square)
![Architecture](https://img.shields.io/badge/architecture-single--file_HTML-335C67?style=flat-square)
![Storage](https://img.shields.io/badge/sync-localStorage_%2B_GitHub_Gist-059669?style=flat-square)
![Cost](https://img.shields.io/badge/cost-100%25_Free-D97706?style=flat-square)
[![License: MIT](https://img.shields.io/badge/license-MIT-2563EB?style=flat-square)](https://opensource.org/licenses/MIT)
[![GitHub Pages](https://img.shields.io/badge/demo-GitHub_Pages-0F766E?style=flat-square)](https://`<your-github-username>`.github.io/`<your-repo-name>`/)

**DhanSetu** is a fast, privacy-first, single-file Progressive Web App (PWA) designed for cross-border personal finance between **Australian Dollars (AUD)** and **Nepalese Rupees (NPR)**. Track remittances, lock historical exchange rates, calculate FX gains/losses against your target floor rate, manage two-way loans, and sync automatically across PC, laptop, and mobile using a private GitHub Secret Gist.

---

## ✨ Key Features

### 1. Side-by-Side AUD ⇄ NPR Ledger & FX Rate Lock
* **Dual-Currency Entry:** Log pure AUD remittances, pure local NPR transactions, or combined card + cash entries in one unified form.
* **Historical Rate Lock:** Every AUD transaction locks its exact **Actual Rate** (`1 AUD → NPR`), ensuring future changes to your baseline floor rate never distort past records.
* **Automatic FX Gain / Loss:** Benchmarks every AUD conversion against your configurable **Baseline Floor Rate** (e.g., `1 AUD = 95.00 NPR`):
  * `Actual NPR Value = (AUD Amount × Actual Rate) + Direct NPR Amount`
  * `FX Gain / Loss = AUD Amount × (Actual Rate − Baseline Floor Rate) × (+1 for Income / −1 for Expense)`

### 2. Auto-Synced Two-Way Loan Tracker
* **Debts I Owe (Loans Payable):** Track home loans, EMIs, and personal credit. Any **Expense** transaction whose *Description* matches the *Loan / Lender Name* automatically deducts from your remaining balance.
* **Money Lent to Others (Loans Receivable):** Track money lent to friends or family with due-date status badges (*Pending*, *Partially Paid*, *Overdue*, *Fully Repaid*). Automatically syncs ledger entries categorized under **Loan Given (Money Lent Out)** and **Loan Repayment Received (From Borrower)**.

### 3. Executive Dashboard & Visual Analytics
* Real-time KPI cards for **Total Incoming (NPR & AUD)**, **Net FX Gain/Loss + Weighted Average Rate**, **Net Cash Balance**, and **Net Two-Way Loan Position**.
* Interactive **Chart.js** bar and doughnut charts comparing inflows, outflows, debts, receivables, and category spending shares.
* Instant period filtering by month (`YYYY-MM`) or **All Time**.

### 4. Serverless Cloud Sync & Smart-Merge Backups (`v1.2.0`)
* **Automatic GitHub Gist Cloud Sync:** Syncs across desktop, laptop, and mobile using an unlisted **Secret GitHub Gist** in your own GitHub account—zero external servers, subscriptions, or databases required.
* **Zero-Config Gist Auto-Discovery:** Enter only your GitHub Personal Access Token on secondary devices; DhanSetu automatically locates `dhansetu_cloud_backup.json` and merges your ledger.
* **Composite Deduplication (`buildTxFingerprint`):** Smart-merges JSON backups and cloud pulls without duplicating transactions, custom categories, accounts, debts, or borrowers, while honoring cross-device deletion tombstones.
* **Full Export Suite:** One-click **Full JSON Backup**, **CSV Ledger Export** (for Excel/Google Sheets), **Smart-Merge Import**, and **Overwrite Restore**.

### 5. Offline PWA & Local PIN Security
* **4-Digit Startup PIN Lock:** Optional SHA-256 hashed passcode screen protects your ledger whenever the app opens or refreshes.
* **Installable Offline PWA:** Dynamic Web App Manifest and Service Worker allow home-screen installation on iOS, Android, Windows, and macOS with full `localStorage` offline support.

---

## 🚀 Hosting Live for Free on GitHub Pages

Host DhanSetu once on GitHub Pages to get a permanent link you can open and install on every device:

1. Ensure the main application file in the root of your repository is named **`index.html`**.
2. Keep the repository visibility **Public** *(required for free GitHub Pages hosting—only the blank app code is public; your financial entries never touch this repository)*.
3. In your GitHub repository, go to **Settings** → **Pages** (in the left sidebar).
4. Under **Build and deployment → Source**, select **Deploy from a branch**.
5. Select **`main`** as the branch and **`/ (root)`** as the folder, then click **Save**.
6. Wait 1–2 minutes and refresh the page to get your live URL:
   `https://<your-github-username>.github.io/<your-repo-name>/`
7. **Install on Mobile:** Open your live URL in Safari (iOS) or Chrome (Android) and tap **Share / Menu → Add to Home Screen**.

---

## ☁️ Setting Up Automatic Cross-Device Cloud Sync

Connect your PC, laptop, and phone in under two minutes using a free GitHub Personal Access Token:

### Step 1: Generate a Gist-Only Token on GitHub
1. Click your GitHub profile picture (top-right) → **Settings**.
2. Scroll down to the bottom of the left sidebar and click **Developer settings**.
3. Click **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.
4. Set **Note** to `DhanSetu Cloud Sync` and choose your preferred **Expiration** (e.g., *No expiration* or *1 year*).
5. Under **Select scopes**, check **ONLY `gist`** (*Create gists*). Leave `repo` and all other permissions unchecked.
6. Click **Generate token** and copy your `ghp_...` token immediately.

### Step 2: Connect Your First Device
1. Open DhanSetu and go to **Settings → GitHub Gist Cloud Sync**.
2. Paste your `ghp_...` token into **GitHub Personal Access Token**.
3. Leave **Secret Gist ID** blank and click **Connect & Sync Now**.
4. DhanSetu will create a private `dhansetu_cloud_backup.json` Secret Gist, fill in the Gist ID automatically, and switch the top header indicator to **Synced**.

### Step 3: Connect Additional Devices (Phone / Laptop)
1. Open your live DhanSetu URL on your second device and go to **Settings → GitHub Gist Cloud Sync**.
2. Paste the **same `ghp_...` token** (leave **Secret Gist ID** blank) and tap **Connect & Sync Now**.
3. DhanSetu will auto-discover your existing Secret Gist, smart-merge any local entries, and automatically push/pull changes in the background going forward.

> **Security Warning:** Never hardcode or commit your `ghp_...` token inside `index.html`. Always paste it inside the **Settings** tab in your browser so it remains stored strictly in each device's private `localStorage`.

---

## 🛠️ Tech Stack

* **Markup & Styling:** HTML5, Tailwind CSS (CDN), Inter Typography (`tabular-nums` alignment)
* **Visualizations:** Chart.js `v4.4.3`
* **Storage & Sync:** Browser `localStorage` + GitHub REST API (`/gists`)
* **Security:** Web Crypto API (`SHA-256` PIN hashing)

---

## 📋 Release History

* **`v1.2.0`** — Added serverless GitHub Secret Gist Auto-Sync, Gist auto-discovery, live header sync status button, and cross-device deletion tombstones.
* **`v1.1.0`** — Added Smart-Merge JSON backup import, `buildTxFingerprint` composite duplicate detection, and optional Overwrite Restore.
* **`v1.0.0`** — Initial release with AUD ⇄ NPR ledger, FX floor rate benchmarking, auto-synced two-way loan trackers, Chart.js dashboard, 4-digit PIN lock, and PWA offline support.

---

## 📄 License

Personal & open-source use under the [MIT License](https://opensource.org/licenses/MIT).
