# DhanSetu — AUD ⇄ NPR Personal Finance & Loan Tracker

A lightweight, offline-capable web application for tracking cross-border **AUD to NPR** cash flows, exchange-rate variances against a customizable baseline floor, and two-way personal loans.

**Live App:** `https://<your-username>.github.io/<your-repo-name>/`

---

## Features

* **Executive Dashboard:** Real-time overview of total incoming AUD/NPR funds, net cash balance, weighted average FX rate, and category spending charts.
* **Side-by-Side AUD ⇄ NPR Ledger:** Record transactions in AUD, direct NPR, or both, locking the actual exchange rate and automatically calculating FX gain/loss against your baseline floor rate.
* **Two-Way Loan Tracker:**
  * **Debts I Owe:** Automatically deducts payments whenever an expense description matches a lender or loan name.
  * **Money Lent Out:** Tracks money lent and partial or full repayments per borrower.
* **100% Local & Offline-Ready (PWA):** All data is stored privately in your browser's `localStorage` with zero external database dependencies, plus full JSON backup/restore and CSV export.

---

## Usage & Data Privacy

* **Private Storage:** Your financial records never leave your browser—hosting this repository publicly on GitHub Pages only serves the static HTML/JS interface.
* **Backups:** Use **Settings → Export Full JSON** regularly to back up your data or transfer it between devices.
* **Install as an App:** Open the live GitHub Pages URL on mobile or desktop and select **Add to Home Screen** or **Install App** for offline access.
