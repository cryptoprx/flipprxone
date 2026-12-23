# Changelog

All notable user-facing updates to **FLIPPRX ONE (fONE Wallet)** by **CROAKWORKS** are documented in this file.

> **Note:** This repository provides official consumer documentation and release notes for **[FLIPPRX ONE Wallet (fONE Wallet)](https://www.flipprx.one/)**. For published security verification reports, visit the **[CROAKWORKS Security & Audits Trust Center](https://www.flipprx.one/audits)**.

---

## [2.7.0] - 2026-12

### UX Simplification, Plain Language & Discovery
- **Beginner-Friendly Simple Mode Overhaul** — Simplified the default **Simple Mode** across the dashboard Hero Card, Assets toolbar, Swap engine, Cross-Chain Exchange, NFTs tab bar, Settings key disclosures, Onboarding, Marketplace browse cards, and Landing Page so everyday users see a calm, focused interface while power users keep every advanced tool 1 tap away in **Pro Mode**.
- **Plain-Language Copy Audit** — Replaced unnecessary jargon across 41 screens with clear, everyday language while preserving all underlying security guarantees.
- **Full SSR & Search Discovery Upgrade** — Enabled full server-side rendering for the homepage hero and ecosystem links at **[https://www.flipprx.one](https://www.flipprx.one/)**, aligned canonical URLs and IndexNow indexing, and expanded automated test coverage to **1,157+ passing tests**.
- **Proof of Flip v2 Timed Vaults (`/locks`) & XRPL NFT Launchpad (`/market/launchpad`)** — Added verifiable 2-of-2 Timed Vaults with public 1:1 FLIPPRX burn transparency and a full XRPL NFT Launchpad.

### Major Features & Multi-Chain Expansion
- **Native Multi-Chain Staking (`fApps → Native Staking`)** — Launched non-custodial native staking across three networks:
  - **Solana (SOL):** Validator delegation, stake-account deactivation, and verified activation-state cooldown withdrawals.
  - **Cardano (ADA):** Stake-key registration, stake-pool delegation, reward withdrawals, and deregistration backed by strict on-chain stake account validation.
  - **Ethereum (ETH):** Liquid staking via **Lido** (`stETH` / `wstETH`) with separate ERC-20 approval hash/status tracking and withdrawal queue claims.
- **Cardano CIP-25 & CIP-68 NFT Gallery** — Added full Cardano NFT discovery, nested & flat CIP-68 metadata/artwork unwrapping, traits display, strict NFT vs. fungible token classification, and lossless gallery sync.
- **Pro Wallet UX Overhaul** — Introduced multi-fiat currency display with live **24h Portfolio PnL**, **Quick Account Switcher**, **`⌘K` Command Palette**, **1-tap Quick Receive**, **Notification Inbox Drawer**, **Name Resolver** (`.flipprx`, ENS, SNS, Bithomp), **EVM Gas Priority Tiers**, **Unified Shareable Receipts**, **Pro History Decoding & Tax CSV Export**, bespoke light/dark fApp icons with glassy green controls, and a **compact mobile top nav bar** with viewport-safe network selector.
- **FLIPPRX ONE Lead Branding** — Standardized public branding and SEO metadata to lead with **FLIPPRX ONE** while preserving **fONE** as the monogram mark.

### Security & Reliability
- **Vault Backup & Key Portability Hardening** — `.fonevault` exports now clearly disclose any separately imported accounts they exclude and require acknowledgment; Full Migration Backups verify every imported key before reporting success.
- **Retired DApp Auto-Approval Grants** — Retired Gaming Mode auto-approval grants and cleared legacy saved grants on unlock so every transaction requires explicit manual approval.
- **XRPL Payout Finality Hardening** — Hardened Proof of Flip payout retries to require confirmed XRPL finality or full-ledger-window absence before replacing a timed-out transaction.
- **WalletGuard Notification Audit** — Fixed alert read-state persistence (including when locked or watch-only), prevented historical alerts from resurrecting as unread, restricted Solana unauthorized-tx alarms to outgoing transfers, decoded 40-char hex XRPL token symbols, and added one-click explorer links.

---

## [2.6.0] - 2026-12

### Major Features
- **Cardano Mainnet Support (8th Blockchain)** — Added full non-custodial Cardano Mainnet (`ADA` & native tokens) with multi-address **CIP-1852** derivation, optional recovery passphrase support, pre-sign BIP32-Ed25519 signable-UTXO verification, exact attached-ADA token-send confirmation previews, and incomplete-sync protection.
- **Tiered Multi-Chain XRP Referral Program (`/ref/[code]`)** — Earn **15%–30% fee share** paid strictly in native **XRP** across XRPL, Solana, Ethereum, and Base, complete with dedicated `/ref/[code]` invite pages, dynamic OG banners, and cryptographic wallet ownership verification on status and payout actions.
- **Biometric-Protected Individual Key Exports** — Added verified private-key export inside Settings for **EVM (`0x` for MetaMask & legacy wallets)**, **Solana**, **Bitcoin** (with accurate Taproot `bc1p` recovery instructions for UniSat, OKX Wallet, and Bitcoin Core `tr()`), and **Dogecoin**.
- **PermaTell POMP Issuer Claim Word + QR** — Issuers can now view the campaign claim word alongside its shareable QR code directly inside POMP.

### Security & Verification
- **CW-AUD-2026-16 Security Audit (0 Findings)** — Completed a full 3-wave security & correctness audit across all 8 chains, staking, referrals, recovery, and UI flows with **0 remaining findings** and **1,000+ automated tests**.

---

## [2.5.1] - 2026-12

### Major Features & UX Upgrades
- **0% Platform Fee on Standard Sends Across All Chains** — Plain sends and receives carry a 0% platform fee (blockchain network fee only).
- **Live Demo Mode & Unified Branding** — Explore the full wallet interface immediately with zero setup, backed by a 3-phase clarity overhaul, unified design system, and dedicated About page (`/about`).
- **Bitcoin & Dogecoin Protocol Overhaul** — Upgraded Bitcoin with dual-address Taproot (`bc1p`) + Native SegWit (`bc1q`) savings management, Replace-By-Fee (RBF), enhanced Ordinals & Runes transfers, and UTXO artifact shielding, alongside Dogecoin Core 1.14.x parity.
- **FLIPPRX Marketplace Pro UX** — Introduced a 5-phase marketplace upgrade featuring a Split-Screen Pro Terminal, Floating Floor Sweep Dock (batch-buy up to 8 listings), refined 3D FLIP Deck & Holo Showcase, and faster social share previews.
- **Quick Tips System Across All 42 Screens** — Added contextual HelpTip popovers, CoachTip guidance cards, and a Settings toggle so newcomers and power users can learn any screen inline.
- **fONE Notify & Minimal Loader** — Replaced third-party toasts with the native animated **fONE Notify** notification system and a sleek squared `BlockchainGridLoader`.
- **Pulse & NFT Pulse Intelligence** — Upgraded live token/NFT market feeds, issuer token inspector, and compact **Quick Receive** dropdown.
- **Live AMM Pool Analytics** — Improved 24h volume, APR, live supply, and multi-hop swap route metrics in Stats.

### Security & Verification
- **CW-AUD-2026-14 Security Audit (0 Findings)** — Published the 3-wave full-codebase v2.5.1 verification dossier to the Trust Center (`/audits`), covering swap quote integrity, Guardian multi-sig hardening, vault memory cleanup, and Bitcoin/Rune/Ordinal transaction safety.

---

## [2.5.0] - 2026-12

### Major Features
- **Full Ethereum Mainnet Parity** — Added native Ethereum Mainnet (`ETH`, ERC-20 tokens, ParaSwap DEX aggregation, EIP-681 QR/POS, 1-click SimpleSwap Auto-Pay, Cold Signer, and ERC-20 approval revoker) unified inside **Settings → Wallets & Networks** alongside Base and Robinhood Chain.
- **MIMO v4 Hybrid Post-Quantum Messaging** — Upgraded on-chain encrypted chat to **NIST ML-KEM-768 + ECDH** hybrid encryption with both free **Burner Testnet** and permanent **Mainnet** direct/group messaging.
- **Post-Quantum Readiness & Quantum Shield** — Added **Quantum Shield** inside Wallet Guard to audit cross-chain quantum exposure, provision **ML-DSA-65 / ML-KEM-768** post-quantum keys, default new wallets to **24-word BIP-39** recovery phrases, and enable **Bitcoin Native SegWit (`bc1q`)** quantum-shielded savings addresses.
- **fONE Browser Extension v2.2.0** — Published the post-quantum ready Manifest V3 Chromium browser extension (`/extension`) with SHA-256 verification.
- **Live On-Chain EVM NFT Reveal Refresh** — Automatic detection and 1-tap on-chain metadata refresh for newly revealed Ethereum, Base, and Robinhood NFTs.
- **PermaTell POMP Integration (`/pomp`)** — Create, discover, share, and claim permanent Arweave/AO collectible badges directly inside the wallet.
- **CW-AUD-2026-13 Security Audit (0 Findings)** — Completed and published the 5-wave post-quantum and multi-chain security verification dossier.

---

## [2.4.0] - 2026-11

### Major Features & Security
- **Offline Air-Gapped Cold Signer (`/cold-signer`)** — Sign XRPL, Solana, Ethereum, and Base transactions completely offline via QR codes on a dedicated air-gapped device.
- **MEV Shield (Anti-Sandwich Protection)** — Enabled by default on XRPL swaps with `0.05%` exact-spot slippage, all-or-nothing execution, priority queue routing, and 1-click split swaps for high-impact trades.
- **Permanent `XRP/FLIPPRX` LP Burn Vault** — Burn `FLIPPRX-LP` tokens permanently to the verifiable blackholed burn vault with live locked-liquidity percentage and explorer verification.
- **Account Lab (PRO)** — Unified advanced account controller for XRPL flags/issuer/RegularKey/Blackhole Wizard, Solana empty-account SOL rent reclaim & delegate revocation, and EVM ERC-20 approval revocation.
- **Inline NFT Negotiation & Marketplace Deal Cards** — Negotiate NFT offers directly inside Marketplace cards over MIMO E2EE with clickable "Go to NFT" deal cards.
- **Wallet Guard Security Alerts** — Redesigned dark-theme security notifications, anti-vanity address-poisoning detection, and pre-sign swap simulation shields.
- **CW-AUD-2026-12 Security Audit (0 Findings)** — Published the 6-wave full-codebase security verification dossier.

---

## [2.1.0 – 2.3.0] - 2026-06 to 2026-10

### Added & Improved
- **XRPL XLS-56 Atomic Batching** — Bundled multi-step operations (such as trustline creation + swap) into single-approval atomic execution.
- **Token Access & Trustline Doctor** — 0-platform-fee trustline manager to safely add tokens and reclaim `0.2 XRP` owner reserves.
- **4-Tier Dual-Asset Fee Discounts** — Expanded platform fee discounts to FLIPPRX token holders (`10M+` VIP Exempt, `5M+` Tier 2, `1M+` Tier 1) alongside NFT and Bond exemptions.
- **XLS-20 Offer Expirations** — Dedicated listing modal with `24h`, `3d`, `7d`, `30d`, custom, and open-ended expiration presets plus 1-tap expired-offer reserve reclaim.
- **Multi-Chain Block Explorer (`/explorer`) & Ecosystem Stats (`/stats`)** — Universal search across addresses, tx hashes, NFTokenIDs, tokens, and live AMM pool metrics.
- **Continuous Security Audits** — Published `CW-AUD-2026-10` and `CW-AUD-2026-11` zero-findings verification reports.

---

## [2.0.0] - 2026-04-20

### The Unified SPA & Ecosystem Overhaul
- **Unified Single Page Application** — Seamless navigation across dashboard, swaps, NFTs, MIMO, and fApps with zero hard page reloads.
- **The fApp Ecosystem** — Launched native in-wallet Mini-dApps including FLIPPRX Marketplace, Encrypted Notes, Payment Checks, Scheduled Send (Escrow), and Guardian Recovery.
- **Multi-Chain Expansion** — Streamlined multi-chain derivation covering XRPL, Solana, Bitcoin (Taproot), Dogecoin, Base, and Robinhood Chain with UTXO digital-artifact shielding.
- **Anti-Clipper Paste Protection** — Visual address verification on paste to guard against clipboard-hijacking malware.

---

## [1.4.0] - 2026-02-27

### Added & Enhanced
- **UX Polish** — Recent Recipients chips, one-tap QR Receive, MAX Send with automatic reserve protection, live USD equivalents, shareable Transaction Receipts, persistent Network Badge, and swipe tab navigation.
- **Visual Enhancements** — Balance shimmer placeholders, animated number transitions, glassmorphic dark mode, and non-intrusive update toasts.

---

## [1.3.0] - 2026-02-27

### Added
- **Security Hardening** — Explicit dApp transaction approval prompts, clipboard hijack warnings, automatic inactivity lock, and Address Book sanitization.
- **Multi-Chain Expansion** — Added Solana Mainnet (SOL + SPL) and Bitcoin preview alongside XRPL.

---

## [1.2.0] - 2024-12-31

### Added
- **Bilingual Support** — Full English and Spanish localization with real-time language switching across navigation, balances, swaps, NFTs, MIMO, and settings.
- **NFT & Validation Enhancements** — Incoming NFT transfer lookup and real-time multi-chain address format validation.

---

## [1.1.0] - 2024-12

### Added
- **Fiat & Cross-Chain Exchange** — Integrated fiat on/off ramp and cross-chain exchange status tracking.
- **Domains Manager** — Claim and manage `.flipprx` 2MCLUB on-chain domains.
- **LP Token Support** — Added ecosystem AMM liquidity pool token tracking (`ECP`, `JNT`, `MFLIP`).

---

## [1.0.0] - 2024-11

### Initial Release
- **SnapTap WebAuthn Security** — Biometric and NFC hardware-backed authentication.
- **Core XRPL Wallet** — Send/receive, tiered NFT holder fee discounts, LP trading, NFT gallery, MIMO encrypted on-chain messaging, transaction history, and trustline management.

---

**Launch FLIPPRX ONE Wallet:** [https://www.flipprx.one](https://www.flipprx.one/) • **Trust Center:** [https://www.flipprx.one/audits](https://www.flipprx.one/audits) • **Support:** `admin@croak.work`
