# Security & Post-Quantum Architecture

**fONE Wallet (FLIPPRX ONE)** is engineered by **CROAKWORKS** with a self-custodial, defense-in-depth architecture designed to protect your assets against phishing, malware, front-running, device theft, and future quantum threats.

---

## 1. 100% Non-Custodial Local Custody

- **Your Keys Stay on Your Device:** Recovery phrases, passwords, and private signing keys are generated, encrypted, and used strictly on your local device. No server ever receives or stores your raw seed phrase or private keys.
- **Authenticated Local Encryption:** Local vaults are encrypted using **AES-256-GCM** with strong key derivation and random IVs.
- **Transient Memory & Auto-Lock:** Decrypted signing material exists only in transient client memory while unlocked and is immediately cleared when you lock the wallet, switch tabs/inactivity timeout triggers, or activate Emergency Freeze.

---

## 2. SnapTap Passkeys & 24-Word BIP-39 Recovery

- **Biometric & NFC Passkeys:** SnapTap uses the FIDO2/WebAuthn standard so your device's hardware authenticator (Face ID, Touch ID, Windows Hello, or SnapTap NFC card) authorizes unlocks and transactions with domain-bound phishing resistance.
- **Independent Offline Recovery:** Every new wallet defaults to a **24-word BIP-39 recovery phrase** (256-bit entropy, with optional 25th-word passphrase), ensuring you can always recover your assets independently offline even if your device is lost or replaced.

---

## 3. Post-Quantum Readiness (Quantum Shield & MIMO v4)

fONE Wallet actively prepares your portfolio and communications for the post-quantum era using NIST-standardized cryptography:

- **Quantum Shield (`fApps → Wallet Guard → Quantum Shield`):**
  - Audits public-key exposure posture across all **7 supported blockchains** (XRPL, Ethereum, Solana, Base, Bitcoin, Dogecoin, Robinhood Chain).
  - Provisions deterministic **NIST ML-DSA-65 (FIPS 204)** and **ML-KEM-768 (FIPS 203)** post-quantum keys (`PQ Keys Ready`).
  - Guides **Bitcoin Native SegWit (`bc1q`)** quantum-shielded savings vault usage alongside Taproot (`bc1p`).
- **MIMO v4 Hybrid Post-Quantum Messaging:**
  - Upgrades on-chain encrypted messaging over XRPL memos to **ML-KEM-768 + ECDH** hybrid key exchange, protecting conversations against "harvest now, decrypt later" quantum attacks.

---

## 4. Offline Air-Gapped Cold Signer

For high-value holdings and cold storage, fONE includes a built-in **Offline Air-Gapped Cold Signer** at **[flipprx.one/cold-signer](https://flipprx.one/cold-signer)**:

- Keep your keys on a dedicated offline device that never connects to the internet.
- Prepare transactions on your everyday device, scan QR codes to sign offline on your air-gapped device, and broadcast the signed transaction back via QR.
- Supports **XRPL, Solana, Ethereum, and Base**.

---

## 5. Transaction & Swap Safety Shields

- **MEV Shield (XRPL Anti-Sandwich — ON by default):** Uses `0.05%` exact-spot tolerance, live pre-sign AMM reserve checks, all-or-nothing execution (`tfFillOrKill`), priority queue routing, and 1-click split swaps on high-impact trades so sandwich bots cannot extract value from your swaps.
- **UTXO Digital Artifact Shielding:** Protects **Bitcoin Ordinals, Runes, Doginals, and DRC-20** inscriptions from accidentally being spent as transaction fees.
- **Anti-Clipper & Anti-Poisoning Guards:** Highlights start and end characters when pasting addresses, blocks cross-chain address mismatches, and warns against vanity lookalike address poisoning before signing.
- **Account Lab Permission Hygiene:** Inspect and revoke EVM ERC-20 token spending approvals, close empty Solana accounts & revoke SPL delegates, and configure XRPL inbound spam filters (`DisallowIncomingTrustline`, `DisallowIncomingCheck`, `DisallowIncomingNFTokenOffer`, `DepositAuth`, `RequireDest`).

---

## 6. Guardian Multi-Sig Recovery & Wallet Guard

- **Guardian Recovery (`fApps → Account Recovery`):** Assign trusted XRPL addresses (such as a secondary hardware wallet, family member, or trusted co-signer) to form an on-chain multi-signature recovery threshold.
- **Wallet Guard (`fApps → Wallet Guard`):** Provides real-time XRPL & Solana activity monitoring, unrecognized device alerts, opt-in email notifications, **Quantum Shield**, and 1-tap **Emergency Freeze**.

---

## 7. Security Audits Trust Center

CROAKWORKS conducts continuous multi-wave internal security engineering audits and publishes verification dossiers openly in the **[Trust Center](https://flipprx.one/audits)**:

- **CW-AUD-2026-14 (v2.5.1):** 3-wave full-codebase audit — **0 remaining findings**
- **CW-AUD-2026-13 (v2.5.0):** 5-wave post-quantum & multi-chain audit — **0 remaining findings**
- **CW-AUD-2026-12 (v2.4.0):** 6-wave full-codebase modern security audit — **0 remaining findings**

*(All published reports at `/audits` are internal CROAKWORKS engineering audits; an independent third-party security firm audit is planned.)*

---

## Security Summary

| Threat Vector | Traditional Wallet | fONE Wallet |
| :--- | :---: | :---: |
| Clipboard Hijacking Malware | Manual verification only | Visual start/end paste confirmation & mismatch guard |
| Vanity Address Poisoning | Easy to miss | Automated lookalike detection alerts |
| Phishing Websites | Vulnerable to seed entry | Domain-bound WebAuthn Passkeys + Offline Cold Signer |
| XRPL Sandwich / MEV Bots | Vulnerable to loose slippage | MEV Shield (`0.05%` exact-spot + Fill-or-Kill) ON by default |
| Ordinal / Rune Accidental Burn | Risk of fee spend | Automatic UTXO artifact shielding |
| Future Quantum Decryption | Classical crypto only | Quantum Shield (ML-DSA-65 / ML-KEM-768) + MIMO v4 Hybrid PQ |
