<p align="center">
  <img src="https://img.shields.io/badge/Algorand-TestNet-00D4FF?style=for-the-badge&logo=algorand&logoColor=white" />
  <img src="https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Deployed-Vercel-000?style=for-the-badge&logo=vercel&logoColor=white" />
</p>

# ⬡ AlgoPay Campus

**UPI for your campus. But on-chain.**

Blockchain-powered campus payments built on [Algorand](https://algorand.co). Near-zero fees (~₹0.08/tx), 3.3-second finality, fully non-custodial. No bank. No middleman.

> 🏆 **CryptoForge Hackathon · Problem Statement #1**

🔗 **[Live Site](https://algopay-campus.vercel.app)** · **[GitHub Repo](https://github.com/manyaaaa28/CryptoForge)**

---

## The Problem

Students transact every day — splitting bills, paying society fees, buying second-hand books. Cash and UPI work, but there's **zero transparency, zero proof, zero programmability**.

| Pain Point | What Happens |
|---|---|
| 💸 Bill Splitting Hell | No receipts, no accountability — just screenshots and arguments |
| 🎭 Opaque Society Fees | Members pay blind. Treasurers juggle spreadsheets. Zero auditability |
| 📚 Second-Hand Risk | No escrow, no receipt. Buying a textbook means trusting a stranger |
| 🔓 Privacy Exposure | UPI reveals your real name and bank details |

## The Solution

AlgoPay Campus brings **on-chain payments** to campus life — simple as UPI, powered by Algorand.

### How It Works

1. **Create Wallet** — One-tap Pera Wallet connection via WalletConnect v2. Non-custodial.
2. **Scan & Pay** — Generate or scan a QR code. Zero friction, zero typos.
3. **Confirmed in 3.3s** — Transaction finalized on Algorand. Permanent, auditable receipt.

---

## Features

| Module | Description | Tech |
|---|---|---|
| 🔗 Wallet Connect | One-tap Pera Wallet via WalletConnect v2 | `@perawallet/connect` |
| ↗️ Send ALGO | Instant P2P transfers, ~0.001 ALGO fee | `algosdk` payment txn |
| 📊 Balance Dashboard | Live ALGO balance, refreshes every block | `algonode.io` API |
| 📱 QR Payments | Generate QR to receive, scan to pay | `react-qr-code` |
| 📜 Transaction History | Full on-chain history, every payment permanent | Algorand Indexer API |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + Vite |
| Blockchain SDK | `algosdk` (JavaScript) |
| Wallet Auth | Pera Wallet (`@perawallet/connect`) |
| Network | Algorand TestNet |
| Node Provider | Algonode |
| Landing Page | Vanilla HTML/CSS/JS (this repo) |
| Styling | Tailwind CSS |
| Deployment | Vercel |

---

## Why Algorand?

| Metric | Value |
|---|---|
| **Transaction Fee** | ~₹0.08 (≈ 0.001 ALGO) |
| **Throughput** | 6,000 TPS |
| **Block Finality** | 3.3 seconds |
| **Consensus** | Pure Proof-of-Stake (PPoS) — no forks, ever |

---

## Getting Started

### Landing Page (this repo)

This is a single-file static landing page. Just open `index.html` in a browser or deploy:

```bash
# Deploy to Vercel
npm i -g vercel
vercel --prod
```

### Full App

The full AlgoPay Campus app lives in the [CryptoForge repo](https://github.com/manyaaaa28/CryptoForge).

```bash
git clone https://github.com/manyaaaa28/CryptoForge.git
cd CryptoForge
npm install
npm run dev
```

---

## Deployment

The landing page is deployed on **Vercel**:

🔗 **https://algopay-campus.vercel.app**

---

## Project Structure

```
algopay-campus/
├── index.html          # Full landing page (HTML + CSS + JS)
├── README.md           # This file
└── .vercel/            # Vercel deployment config
```

---

## License

Built for the **CryptoForge Hackathon** · Problem Statement #1 · Powered by **Algorand**.

---

<p align="center">
  <sub>Built with ☕ and on-chain conviction</sub>
</p>
