# Security & Post-Quantum Architecture

**FLIPPRX ONE (fONE Wallet)** is engineered by **CROAKWORKS** with a self-custodial, defense-in-depth architecture designed to protect your assets across **8 blockchains** against phishing, malware, front-running, device theft, and future quantum threats.

---

## 1. 100% Non-Custodial Local Custody

- **Your Keys Stay on Your Device:** Recovery phrases, passwords, and private signing keys are generated, encrypted, and used strictly on your local device. No server ever receives or stores your raw seed phrase or private keys.
- **Authenticated Local Encryption:** Local vaults are encrypted using **AES-256-GCM** with strong key derivation and random IVs.
- **Transient Memory & Auto-Lock:** Decrypted signing material exists only in transient client memory while unlocked and is immediately cleared when you lock the wallet, switch tabs/inactivity timeout triggers, or activate Emergency Freeze.
- **Explicit Manual Signing:** Every transaction requires explicit manual confirmation — legacy auto-approval grants are retired and cleared on unlock.

---

## 2. SnapTap Passkeys, 24-Word BIP-39 & Key Portability

- **Biometric & NFC Passkeys:** SnapTap uses the FIDO2/WebAuthn standard so your device's hardware authenticator (Face ID, Touch ID, Windows Hello, or SnapTap NFC card) authorizes unlocks and transactions with domain-bound phishing resistance.
- **Independent Offline Recovery:** Every new wallet defaults to a **24-word BIP-39 recovery phrase** (256-bit entropy, with optional 25th-word passphrase), ensuring you can always recover your assets independently offline even if your device is lost or replaced.
- **Biometric Private-Key Export:** Under **Settings → Wallets & Networks**, you can verify your passkey/password to export individual private keys for **EVM (`0x` for MetaMask)**, **Solana**, **Bitcoin** (for Taproot `bc1p` recovery in UniSat, OKX Wallet, or Bitcoin Core `tr()`), and **Dogecoin**.
- **Safe Backup Packages:** `.fonevault` exports clearly warn if you have separately imported chain accounts not derived from the root seed; **Full Migration Backup** verifies every imported key before export.

---

## 3. Post-Quantum Readiness (Quantum Shield & MIMO v4)

FLIPPRX ONE actively prepares your portfolio and communications for the post-quantum era using NIST-standardized cryptography:

- **Quantum Shield (`fApps → Wallet Guard → Quantum Shield`):**
  - Audits public-key exposure posture across all **8 supported blockchains** (XRPL, Solana, Ethereum, Bitcoin, Cardano, Dogecoin, Base, Robinhood Chain).
  - Provisions deterministic **NIST ML-DSA-65 (FIPS 204)** and **ML-KEM-768 (FIPS 203)** post-quantum keys (`PQ Keys Ready`).
  - Guides **Bitcoin Native SegWit (`bc1q`)** quantum-shielded savings vault usage alongside Taproot (`bc1p`).
- **MIMO v4 Hybrid Post-Quantum Messaging:**
  - Upgrades on-chain encrypted messaging over XRPL memos to **ML-KEM-768 + ECDH** hybrid key exchange, protecting conversations against "harvest now, decrypt later" quantum attacks.

---

## 4. Offline Air-Gapped Cold Signer

For high-value holdings and cold storage, FLIPPRX ONE Wallet includes a built-in **Offline Air-Gapped Cold Signer** at **[www.flipprx.one/cold-signer](https://www.flipprx.one/cold-signer)**:

- Keep your keys on a dedicated offline device that never connects to the internet.
- Prepare transactions on your everyday device, scan QR codes to sign offline on your air-gapped device, and broadcast the signed transaction back via QR.
- Supports **XRPL, Solana, Ethereum, and Base**.

---

## 5. Transaction, Staking & Swap Safety Shields

- **MEV Shield (XRPL Anti-Sandwich — ON by default):** Uses `0.05%` exact-spot tolerance, live pre-sign AMM reserve checks, all-or-nothing execution (`tfFillOrKill`), priority queue routing, and 1-click split swaps on high-impact trades so sandwich bots cannot extract value from your swaps.
- **Exact Pre-Sign Reviews:** Cardano token sends show exact attached-ADA debits and pre-verify signable UTXOs before approval; Ethereum Lido staking surfaces ERC-20 approval hashes and statuses separately before stake/withdrawal actions; Solana staking verifies live activation state before enabling withdrawals.
- **UTXO Digital Artifact Shielding:** Protects **Bitcoin Ordinals, Runes, Doginals, and DRC-20** inscriptions from accidentally being spent as transaction fees.
- **Anti-Clipper & Anti-Poisoning Guards:** Highlights start and end characters when pasting addresses, blocks cross-chain address mismatches, and warns against vanity lookalike address poisoning before signing.
- **Account Lab Permission Hygiene:** Inspect and revoke EVM ERC-20 token spending approvals, close empty Solana accounts & revoke SPL delegates, and configure XRPL inbound spam filters (`DisallowIncomingTrustline`, `DisallowIncomingCheck`, `DisallowIncomingNFTokenOffer`, `DepositAuth`, `RequireDest`).

---

## 6. Guardian Multi-Sig Recovery & Wallet Guard

- **Guardian Recovery (`fApps → Account Recovery`):** Assign trusted XRPL addresses (such as a secondary hardware wallet, family member, or trusted co-signer) to form an on-chain multi-signature recovery threshold.
- **Wallet Guard (`fApps → Wallet Guard`) & Notification Inbox:** Provides real-time XRPL & Solana outgoing-transaction monitoring with clickable explorer links, unrecognized device alerts & remote device revocation, opt-in email notifications, persistent read/acknowledged alert tracking, **Quantum Shield**, and 1-tap **Emergency Freeze**.

---

## 7. Security Audits Trust Center

CROAKWORKS conducts continuous multi-wave internal security engineering audits and publishes verification dossiers openly in the **[Trust Center](https://www.flipprx.one/audits)**:

- **CW-AUD-2026-16 (v2.6.0 / v2.7.0):** 3-wave full-codebase audit across all 8 chains, staking, referrals & backups — **0 remaining findings**
- **CW-AUD-2026-14 (v2.5.1):** 3-wave full-codebase audit — **0 remaining findings**
- **CW-AUD-2026-13 (v2.5.0):** 5-wave post-quantum & multi-chain audit — **0 remaining findings**
- **CW-AUD-2026-12 (v2.4.0):** 6-wave full-codebase modern security audit — **0 remaining findings**

*(All 16 published reports at `/audits` are internal CROAKWORKS engineering audits backed by 1,000+ automated regression tests; an independent third-party security firm audit is planned.)*

---

## Security Summary

| Threat Vector | Traditional Wallet | FLIPPRX ONE |
| :--- | :---: | :---: |
| Clipboard Hijacking Malware | Manual verification only | Visual start/end paste confirmation & mismatch guard |
| Vanity Address Poisoning | Easy to miss | Automated lookalike & dust detection alerts |
| Phishing Websites | Vulnerable to seed entry | Domain-bound WebAuthn Passkeys + Offline Cold Signer |
| Silent Auto-Approvals | Risk of stale grants | Explicit manual approval on every signature |
| XRPL Sandwich / MEV Bots | Vulnerable to loose slippage | MEV Shield (`0.05%` exact-spot + Fill-or-Kill) ON by default |
| Ordinal / Rune Accidental Burn | Risk of fee spend | Automatic UTXO artifact shielding |
| Future Quantum Decryption | Classical crypto only | Quantum Shield (ML-DSA-65 / ML-KEM-768) + MIMO v4 Hybrid PQ |
