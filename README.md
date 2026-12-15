# Rafsan Pay. (TapPay BD) — Phone-to-Phone NFC P2P & B2B Payment System

Zero-hardware **Phone-to-Phone NFC (ISO 7816-4 HCE + IsoDep)** payment, SoftPOS, Wholesale PO, and offline share prototype built for Bangladesh MFS & Telco ecosystems (bKash, Nagad, Rocket, Upay, MyGP, MyBL).

## All 4 Phases Complete
- **Phase 1 — Backend & Demo Wallet (`web-backend/`)**:
  - Demo Personal, Agent SoftPOS, Merchant, and B2B Distributor wallets.
  - HMAC-SHA256 signing & timing-safe verification (`src/lib/nfcCrypto.ts`), 45s TTL, single-use nonce anti-replay (`409`), tamper rejection (`403`), PIN/Biometric & B2B Dual Approval (`src/lib/ledgerStore.ts`).
  - API routes: `/api/nfc/sign`, `/api/nfc/settle`, `/api/upload`, `/api/wallet` + 7/7 passing security unit tests.
- **Phase 2 — Mobile-First Rafsan Pay. Purple UI**:
  - Royal-purple **Rafsan Pay.** UI (`DM Sans` font, custom purple R logo, clean vertical NFC Services list, smooth vertical scroll, floating pill nav).
  - Desktop **Dual-Phone 3D NFC Simulator**, live ISO 7816-4 APDU hex inspector (`F0544150504159`), and one-click Tamper (`403`) & Replay (`409`) pitch demo buttons.
- **Phase 3 — Native Android APK (`android-app/` & `rafsanpay.apk`)**:
  - `TapPayHceService.java` (ISO 7816-4 HCE Sender + `COMMIT_ACK` RAM wipe & haptic), `TapPayNfcReader.java` (`IsoDep` 240B chunked reader), and `MainActivity.java` (`WebView` + `AndroidBridge` + `BiometricPrompt` + zero background battery drain).
  - Compiled release APK: `rafsanpay.apk`.
- **Phase 4 — Executive Corporate Pitch Decks (`docs/`)**:
  - **MFS (bKash / Nagad / Rocket / Upay)**: `docs/bkash-nagad-pitch-deck.md` & `docs/RafsanPay_MFS_bKash_Nagad_Pitch.pdf`
  - **Telco (Grameenphone MyGP / Banglalink MyBL)**: `docs/telco-mygp-mybl-pitch.md` & `docs/RafsanPay_Telco_MyGP_MyBL_Pitch.pdf`

## Quick Start

```bash
cd web-backend
npm install
npm test
npm run dev
```

Open `http://localhost:3000` (and `/wallet` for the live ledger).
