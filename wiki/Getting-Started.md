# Getting Started with FLIPPRX ONE (fONE Wallet)

Setting up your non-custodial, **8-chain** wallet takes less than 60 seconds — or you can explore immediately using **Live Demo Mode**.

---

## Step 1: Open FLIPPRX ONE

Visit **[https://www.flipprx.one](https://www.flipprx.one/)** on any modern desktop, tablet, or mobile browser — no account registration or email required.

You can also use FLIPPRX ONE Wallet (fONE Wallet) via:
- **fONE Browser Extension (v2.2.0):** Available for Chromium browsers (Chrome, Brave, Edge, Opera, Vivaldi, Arc) at **[www.flipprx.one/extension](https://www.flipprx.one/extension)**.
- **fONE Mobile (Android Beta):** Download the verified APK at **[www.flipprx.one/fone](https://www.flipprx.one/fone)** (Google Play & iOS App Store coming soon).
- **Live Demo Mode:** Click **Try Live Demo** on the welcome screen to inspect the full dashboard, swap flows, staking, and fApps safely before creating a wallet.

---

## Step 2: Create or Import Your Wallet

### Option A: Create a New Wallet (24-Word Default + SnapTap Passkey)

1. Tap **Create New Wallet**.
2. FLIPPRX ONE generates a **24-word BIP-39 recovery phrase** locally on your device (with optional 25th-word passphrase), deterministically deriving addresses for all **8 supported blockchains**.
3. **Write down your 24-word recovery phrase on paper** and store it offline. Never screenshot it or save it in cloud notes.
4. Choose your unlock protection:
   - **SnapTap Passkey (Recommended):** Bind your local vault to Face ID, Touch ID, Windows Hello, or a SnapTap NFC card.
   - **Classic Password Vault:** Protect your local vault with a strong passphrase.
5. Give your wallet a custom nickname right on the **Vault Created** screen (or rename it anytime later in Wallet Manager).

### Option B: Import an Existing Wallet

FLIPPRX ONE automatically detects five import formats:
- **BIP-39 Recovery Phrase:** 24-word or 12-word mnemonic (plus optional 25th-word passphrase).
- **XRPL Family Seed:** Standard XRPL secret starting with `s...`.
- **Cardano Recovery Phrase (CIP-1852):** Separate Cardano phrase import with optional passphrase and automatic stake-account address discovery.
- **Encrypted Backup File (`.fonevault` / `.json`):** Restore a password-protected portable vault or Full Migration Backup package. *(Note: `.fonevault` restores your root seed/passphrase; use Full Migration Backup or individual key exports if you have separately imported chain accounts.)*
- **Watch-Only Address:** Paste any public address (`r...`, `0x...`, Solana, `bc1...`, `addr1...`, `D...`) to monitor live balances without loading private keys.

*Tip: If your imported XRPL address has an on-chain Domain configured (such as a `.flipprx` name), FLIPPRX ONE automatically pre-fills it as your wallet label.*

---

## Step 3: Fund Your Wallet

Tap **Receive** (or **Quick Receive** in the header) to view QR codes and copyable addresses for all 8 networks:

- **XRPL:** Send at least **1 XRP** to activate a brand-new XRPL address (protocol Base Reserve). Each trustline, open order, or escrow reserves an additional **0.2 XRP** (reclaimable when closed).
- **Solana:** Copy your `SOL` address for SOL, SPL/Token-2022 tokens, NFTs, and native staking.
- **Ethereum / Base / Robinhood Chain:** All three EVM networks share your single derived `0x...` address — always double-check that the sender uses the matching network.
- **Bitcoin:** Receive to your default **Taproot (`bc1p`)** address (Ordinals & Runes) or switch to your **Native SegWit (`bc1q`)** quantum-shielded savings address inside the Receive modal.
- **Cardano:** Copy your Mainnet `addr1...` address to receive ADA, native Cardano tokens, and CIP-25/CIP-68 NFTs, or delegate to a stake pool.
- **Dogecoin:** Copy your `DOGE` address directly from the Quick Receive grid.

Manage which networks appear in your header switcher anytime under **Settings → Wallets & Networks**.

---

## Step 4: Explore Pro Tools, Staking, Referrals & Quick Tips

- **Simple / Pro Mode & `⌘K` Palette:** Start in **Simple Mode** for streamlined sending, receiving, and swaps, switch to **Pro Mode** for advanced DEX limit orders, AMM pools, and analytics, or press **`⌘K` / `Ctrl+K`** to jump to any asset, action, or fApp instantly.
- **Native Staking:** Open **fApps → Native Staking** to stake **SOL**, **ADA**, or **ETH (Lido)** directly from your self-custodial wallet.
- **Referrals:** Open **fApps → Referrals** to copy your `/ref/[code]` invite link and earn **15%–30% fee share** paid in XRP.
- **Quick Tips:** Tap any `?` **HelpTip** icon or **CoachTip** card across the app for plain-English explanations (toggleable in Settings).
- **Explore fApps:** Open the **Apps** tab to launch **FLIPPRX Marketplace**, **Native Staking**, **Referrals**, **Pulse & NFT Pulse**, **MIMO v4**, **Wallet Guard (Quantum Shield)**, **Account Lab**, **POMP**, **Point of Sale**, **Encrypted Notes**, and more.

---

## Need Help?

- Check the **[FAQ](FAQ)** or **[Security Guide](Security)**
- Join the community on Telegram: **[t.me/fonewallet](https://t.me/fonewallet)**
- Follow updates on X: **[@fONEwallet](https://x.com/fONEwallet)** · **[@_FLIPPRX_](https://x.com/_FLIPPRX_)**
- Contact support: `admin@croak.work`
