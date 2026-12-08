# Frequently Asked Questions (FAQ)

Common questions about **fONE Wallet (FLIPPRX ONE)** answered.

---

## General Questions

### What is fONE Wallet (FLIPPRX ONE)?
**fONE Wallet** is a non-custodial, post-quantum ready, **7-chain** Web3 wallet and DeFi hub built by **[CROAKWORKS](https://croak.work)**. It unifies asset management across XRPL, Ethereum, Solana, Base, Bitcoin, Dogecoin, and Robinhood Chain with native DEX/AMM swaps, an XLS-20 NFT Marketplace, MIMO v4 hybrid post-quantum messaging, an Offline Cold Signer, and 25+ native fApps.

### Can I try fONE Wallet before creating an account?
**Yes.** Visit **[flipprx.one](https://flipprx.one)** and launch **Live Demo Mode** to explore the dashboard, swap flows, marketplace, and fApps with zero signup or keys required.

### Is there a browser extension or mobile app?
**Yes:**
- **Web App (7 Chains):** **[flipprx.one](https://flipprx.one)** — runs directly in desktop and mobile browsers.
- **fONE Browser Extension (v2.2.0):** Available for **Chromium browsers only** (Chrome, Brave, Edge, Opera, Vivaldi, Arc — Firefox is not supported) at **[flipprx.one/extension](https://flipprx.one/extension)** with SHA-256 verification.
- **fONE Mobile (XRPL Super-App):** Android Beta APK live at **[flipprx.one/fone](https://flipprx.one/fone)** (Google Play and iOS App Store coming soon). See **[cryptoprx/fone-mobile](https://github.com/cryptoprx/fone-mobile)** for mobile docs.

### Can CROAKWORKS or FLIPPRX access or freeze my funds?
**No.** fONE Wallet is 100% self-custodial. Your raw seed phrase and private keys never leave your device, and we cannot access, move, or freeze your on-chain funds under any circumstances.

---

## Fees & Discounts

### What are the platform fees?
- **Standard sends and receives across all 7 blockchains:** **0% platform fee** (you pay only the underlying blockchain network/gas fee).
- **Wallet creation, XRPL Trustlines (`Token Access`), and `XRP/FLIPPRX` LP burns:** **0 platform fee**.
- **Optional swaps, XRPL NFT trades, escrows, and checks:** Transparent tiered fees automatically discounted by optional FLIPPRX holdings:
  - **VIP Exempt (0 XRP / 0%):** 10M+ FLIPPRX, a 1/1 FLIPPRX NFT, or a FLIPPRX Bond NFT (Taxon 3)
  - **Tier 2 (0.025 XRP / 0.10%):** 5M+ FLIPPRX
  - **Tier 1 (0.05 XRP / 0.20%):** 1M+ FLIPPRX or any standard FLIPPRX / verified community / Fork DAO NFT
  - **Standard (0.075 XRP / 0.35%):** Below 1M FLIPPRX and no qualifying NFT
- **MIMO Messaging:** `0.01 XRP` per Mainnet message; **Burner Testnet** is **Free (`0 XRP`)**.

---

## Multi-Chain Questions

### Which 7 blockchains are supported?
1. **XRP Ledger (XRPL):** Native XRP, issued tokens (`FLIPPRX`, `RLUSD`, LP tokens, etc.), DEX & AMM swaps with MEV Shield, XLS-20 NFTs, Escrows, Checks, MIMO v4, Domains, Account Lab.
2. **Ethereum (ETH):** Native ETH, ERC-20 tokens, ParaSwap DEX swaps, EIP-681 QR/POS, NFT gallery with live reveal refresh, Cold Signer, ERC-20 approval revoker.
3. **Solana (SOL):** Native SOL, SPL & Token-2022 tokens, Jupiter DEX aggregation, Solana NFTs, empty-account SOL rent reclaim & delegate revoker.
4. **Base:** Native ETH, ERC-20 tokens, ParaSwap DEX swaps, NFT gallery with live reveal refresh, Cold Signer, approval revoker.
5. **Bitcoin (BTC):** Dual-address Taproot (`bc1p`) + Native SegWit (`bc1q`) savings vault, RBF fee bumping, Ordinals & Runes support with UTXO shielding.
6. **Dogecoin (DOGE):** Native DOGE (Core 1.14.x compatible), DRC-20 tracking, Doginals gallery, UTXO shielding.
7. **Robinhood Chain:** Native & ERC-20 transfers, NFT gallery with live reveal refresh, POS, explorer tracking.

### Do I need separate seeds for each blockchain?
**No.** Your single **24-word BIP-39** master seed deterministically derives accounts for all 7 networks. Ethereum, Base, and Robinhood Chain share your unified `0x` EVM address, and you can toggle networks on or off anytime in **Settings → Wallets & Networks**.

### How do I use Bitcoin Taproot (`bc1p`) vs. Native SegWit (`bc1q`)?
Inside the **Receive** modal on Bitcoin, you can switch between your default **Taproot (`bc1p`)** address (for Ordinals, Runes, and everyday BTC) and your **Native SegWit (`bc1q`)** quantum-shielded savings vault address.

---

## Security & Post-Quantum Questions

### What is SnapTap, and do I still get a recovery phrase?
**SnapTap** binds your local encrypted vault to your device's FIDO2/WebAuthn hardware biometrics (Face ID, Touch ID, Windows Hello, or NFC card). Every new wallet also generates a **24-word BIP-39 recovery phrase** so you always retain an independent offline backup.

### What are Quantum Shield and MIMO v4?
- **Quantum Shield** (inside **Wallet Guard**) audits quantum exposure across all 7 networks, provisions **NIST ML-DSA-65 & ML-KEM-768** post-quantum keys (`PQ Keys Ready`), and guides Bitcoin `bc1q` savings vault usage.
- **MIMO v4** upgrades on-chain encrypted wallet-to-wallet messaging to **ML-KEM-768 + ECDH** hybrid post-quantum encryption.

### What is MEV Shield, and why did my XRPL swap cancel with `tecKILLED`?
**MEV Shield** is ON by default for XRPL swaps to defeat front-running sandwich bots. It uses `0.05%` exact-spot tolerance and all-or-nothing execution (`tfFillOrKill`). If a bot moves the pool price past your limit before execution, XRPL automatically cancels your swap (`tecKILLED`) with **0 funds spent**. Simply let the quote refresh and retry — or for large trades, tap **Split into 2×–4× Protected Swaps**.

### How does the Offline Cold Signer work?
Open **[flipprx.one/cold-signer](https://flipprx.one/cold-signer)** on a dedicated offline device to sign XRPL, Solana, Ethereum, and Base transactions via QR codes without exposing private keys to the internet.

---

## NFTs, Marketplace & fApps

### Why is my newly revealed Ethereum, Base, or Robinhood NFT still showing placeholder art?
Third-party indexers sometimes cache pre-reveal art after a collection reveals on-chain. fONE automatically detects likely-unrevealed EVM NFTs and fetches live on-chain metadata directly from the smart contract. You can also tap **Refresh Metadata** inside any EVM NFT card to force an immediate on-chain refresh.

### How do I negotiate an NFT price inside the Marketplace?
Open any NFT in **FLIPPRX Marketplace** and tap **Negotiate Inline via MIMO E2EE** to chat directly with the owner using Mainnet encrypted messaging. Negotiations sync with the **MIMO** tab as clickable **Marketplace Deal Cards** with a **Go to NFT** button.

### Why is RLUSD or FLIPPRX not listed in Cross-Chain Swap (SimpleSwap)?
RLUSD and FLIPPRX are native XRPL assets traded directly in **Swap → Instant** (native XRPL DEX & AMM with MEV Shield). Use **Swap → Cross-Chain** when bridging between different blockchains (such as XRP ⇄ BTC, ETH, SOL, or DOGE).

---

## Troubleshooting

### Why is some of my XRP locked as "Reserved"?
XRPL protocol rules require a **1.0 XRP Base Reserve** to activate an account, plus a **0.2 XRP Owner Reserve** per active trustline, open order, or escrow. Open **fApps → Token Access** (0 platform fee) to remove zero-balance trustlines and immediately unlock `0.2 XRP` per line.

### My transaction failed or balance hasn't updated
1. Verify you have selected the matching blockchain in the **Network Switcher** (especially for `0x` EVM chains: Ethereum vs. Base vs. Robinhood Chain).
2. On XRPL, confirm you have enough spendable XRP above the `1 XRP` base reserve + `0.2 XRP` owner reserves, and include a **Destination Tag** whenever sending to a centralized exchange.
3. Wait a few seconds for public RPC nodes to sync and tap **Refresh**.

---

## Support

- **Telegram Community:** [t.me/fonewallet](https://t.me/fonewallet)
- **X Updates:** [@_FLIPPRX_](https://x.com/_FLIPPRX_) · [@croakworks](https://x.com/croakworks)
- **Security Trust Center:** [flipprx.one/audits](https://flipprx.one/audits)
- **Direct Support Email:** `admin@croak.work`
