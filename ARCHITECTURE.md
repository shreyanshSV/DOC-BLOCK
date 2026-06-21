# DocVerify — Complete System Architecture

**Blockchain Document Verification & Publishing Platform**
with a **5-Layer Anti-Copy Security System** and a **Site-Gated Encryption Vault**.

- **Version:** 3.0 (current shipped build)
- **Last updated:** 2026-06-21
- **Stack:** Node.js + Express (monolith) · Vanilla JS + Tailwind (served SPA) · MongoDB Atlas · Ethereum Sepolia
- **Deployed contract:** `DocVerifyRegistry.sol` @ `0xf0Ad70110e8016c2777E09465b40CA43f72a45c5` (Sepolia)

> This document describes the **actual running build**. Section 1 is a
> diagram specification you can paste into an image-generation AI to produce a
> 4-column architecture diagram.

---

## 1. Diagram Specification (for image-generation AI)

> **Prompt:** "Create a clean, professional software architecture diagram, 4
> vertical columns left-to-right, rounded rectangle boxes grouped in labeled
> containers, labeled arrows showing data flow, soft pastel colors, legend box
> at bottom. Title: *DocVerify — 5-Layer Secure Document Platform*."

### Column 1 — Client (Browser)  [light blue]
A browser window containing:
- **Vanilla JS SPA** (no build step) — *User Portal* + *Issuer Portal*
- **Dashboard, Document Inventory, Analytics (Chart.js)**
- **Authenticity Check** (5-layer verify upload form)
- **Received Documents** (view / download issued docs)
- **Issuer Publishing Interface** (publish + encrypt)
- **TailwindCSS (CDN)** styling · **html5-qrcode** (QR scan)
- **ethers.js v5** + **MetaMask** — *Wallet connection & on-chain tx*
- **Web Crypto API** — client-side SHA-256 fingerprint

### Column 2 — Application Server  [orange/yellow]  `Node.js + Express · port 5000`
- **Security Middleware** — Helmet (headers) · express-rate-limit · express-mongo-sanitize · Multer (upload limits)
- **Auth** — User Portal: express-session + bcrypt + Email OTP · Issuer Portal: MetaMask signature verification (SIWE-style)
- **5-Layer Security Orchestrator** (`services/securityService.js`):
  - L1 SHA-256 hashing (Node crypto)
  - L3 Perceptual Hash (jimp, in-process)
  - L4 AI Forensics client (Gemini)
  - L2 Watermark client (calls Python service)
  - Verdict + score engine
- **Encryption Vault** (`services/vaultService.js`) — AES-256-GCM + scrypt(passphrase + server master key)
- **Blockchain Client** (web3.js) · **IPFS Client** (Pinata SDK) · **QR Generator** (qrcode) · **Email** (Nodemailer)
- **REST/JSON API** — `/api/auth/*`, `/api/verify`, `/api/issuer/*`, `/api/security/check`, `/api/received-documents/*`

### Column 3 — Local / Optional Services  [light green]  `(optional, RTX 4060)`
- **PaddleOCR FastAPI Service** (`ocr-service/main.py`, **port 8100**):
  - `/watermark/embed` · `/watermark/verify`  (Layer 2 — invisible DWT-DCT watermark)
  - `/phash/compute` · `/phash/compare`
  - `/ocr` (optional PaddleOCR)
- *(App runs fully without this; Layer 2 degrades to "off")*

### Column 4 — External & Blockchain Services  [teal / purple / grey]
- **MongoDB Atlas** (Mongoose) — users, documents, issued docs, sessions, OTPs
- **IPFS / Pinata** — decentralized storage (stores **encrypted** vault blobs)
- **Google Gemini 1.5 Flash** — AI document analysis + L4 forensics
- **Gmail SMTP** — OTP + recipient notifications
- **Ethereum Sepolia Testnet** — `DocVerifyRegistry.sol` (`0xf0Ad…45c5`) via **Infura RPC**

### Arrows / data flows to draw
1. Browser **↔** Express — `REST + session cookie` / `wallet-signature payloads`
2. Browser **↔** Express — `user uploads document`
3. Express **→** Gemini — `image analysis (L4)`
4. Express **→** Pinata IPFS — `pin encrypted blob` / `fetch ciphertext`
5. Express **→** MongoDB — `read/write records`
6. Express **→** Gmail — `OTP / notifications`
7. Express **→** Sepolia (Infura) — `read getDocument / verifyHash (L5)`  +  `server-signed hash tx (User Portal)`
8. Express **↔** Python OCR (8100) — `watermark embed/verify, pHash (L2/L3)`
9. Browser **⇢ (dashed)** MetaMask **→** Sepolia — `Direct wallet tx: issueDocument()` (Issuer pays gas)
10. Browser **→** Express **→** Vault — `passphrase (site-gated decrypt)`

### Legend box — 5-Layer Anti-Copy Model
- **L1** SHA-256 — Node crypto (exact file hash)
- **L2** Invisible Watermark — Python FastAPI (DWT-DCT)
- **L3** Perceptual Hash — jimp (visual fingerprint)
- **L4** AI Forensics — Gemini Vision (screenshot/photocopy detection)
- **L5** Blockchain Record — DocVerifyRegistry.sol on Sepolia

### Highlight box — Site-Gated Encryption Vault
AES-256-GCM · key = scrypt(passphrase ⊕ server master key) · file on IPFS is
unreadable ciphertext (`DVSITE01…`) · decrypt **only** on our server after
login + wallet signature + passphrase.

---

## 2. Overview

DocVerify lets organisations **publish** original documents and lets users
**verify** documents are authentic, unaltered, and not copies — while keeping
the document private. It combines:

| Pillar | Role |
|--------|------|
| **Blockchain (Sepolia)** | Immutable fingerprint + issuer/receiver record |
| **IPFS (Pinata)** | Decentralized file storage (encrypted) |
| **5-Layer Anti-Copy** | Rejects screenshots, photocopies, phone photos, edits |
| **Site-Gated Vault** | File only decrypts on our server with the passphrase |
| **MetaMask signatures** | Wallet = identity + access control |

Two portals, one server:
- **User Portal** — email/password + OTP login. Verify documents (5-layer), see **Received Documents**, link a MetaMask wallet.
- **Issuer Portal** — pure MetaMask login. Publish originals to a receiver (wallet + email), encrypt them, manage issued/received docs.

---

## 3. Technology Stack

### Frontend (served from `docV/frontend/`)
| Tech | Use |
|------|-----|
| HTML + Vanilla JS (ES, no build) | Single-page app: both portals |
| Tailwind CSS (CDN) + custom `style.css` | Styling; emerald/gold "luxe" Issuer theme |
| ethers.js v5.7.2 (CDN) | Contract calls + on-chain reads via MetaMask |
| Web Crypto API | Client SHA-256 fingerprint |
| html5-qrcode | QR scanning |
| Chart.js | Analytics dashboard |
| MetaMask (window.ethereum) | Wallet auth + `issueDocument` tx |

### Backend (`docV/server.js` + `docV/services/`)
| Tech | Use |
|------|-----|
| Node.js + Express | HTTP server + REST API (port 5000) |
| Mongoose / MongoDB Atlas | Data layer |
| express-session + connect-mongodb-session | User Portal sessions |
| bcryptjs | Password hashing |
| **helmet** | Security headers (HSTS, X-Frame-Options, nosniff) |
| **express-rate-limit** | Brute-force / cost-abuse protection |
| **express-mongo-sanitize** | NoSQL injection protection |
| multer (memory, limits) | File uploads (15 MB, mime allow-list) |
| web3.js v4 | keccak hashing, signature recovery, server tx |
| @pinata/sdk | Pin files to IPFS |
| @google/generative-ai (Gemini 1.5 Flash) | OCR/extraction + L4 forensics |
| **jimp** | Perceptual hash (L3) |
| nodemailer | Email OTP + recipient notifications |
| qrcode | QR generation |
| Node crypto | L1 SHA-256 + **AES-256-GCM vault** |

### Security services (`docV/services/`)
| Module | Responsibility |
|--------|----------------|
| `securityService.js` | 5-layer orchestrator: SHA-256, pHash, AI forensics, watermark client, verdict |
| `vaultService.js` | Site-gated AES-256-GCM encryption (master key + passphrase) |

### Optional micro-service (`docV/ocr-service/`)
| Tech | Use |
|------|-----|
| Python + FastAPI + Uvicorn | Layer-2 service on port 8100 |
| invisible-watermark (DWT-DCT) | Embed/verify invisible watermark (L2) |
| imagehash + Pillow + OpenCV | pHash / image ops |
| PaddleOCR (optional) | High-accuracy OCR |

### Blockchain / Storage
| Tech | Use |
|------|-----|
| Solidity ^0.8.19, `DocVerifyRegistry.sol` | On-chain registry |
| **Remix IDE** | Compile + deploy (never Hardhat/Truffle) |
| Ethereum Sepolia + Infura RPC | Network + provider |
| IPFS via Pinata | Off-chain encrypted storage |

---

## 4. The 5-Layer Anti-Copy Security System

Only the **original digital file** passes all five layers.

| Layer | Mechanism | Implemented with | Catches |
|------|-----------|------------------|---------|
| **L1** | SHA-256 exact file hash | Node `crypto` (`securityService`) | any re-save / screenshot (different bytes) |
| **L2** | Invisible DWT-DCT watermark | Python FastAPI (`ocr-service`) *(optional)* | screenshots, photocopies (watermark destroyed) |
| **L3** | Perceptual hash (pHash) | `jimp` (in-process) | crops, brightness, re-saves (Hamming distance) |
| **L4** | AI forensics | Google Gemini Vision | moiré, scan lines, perspective, JPEG artifacts |
| **L5** | Blockchain immutable record | `DocVerifyRegistry.sol` on Sepolia | unregistered / tampered docs |

**Verdict engine** (`computeVerdict`): weighted score 0–100; **hard-fail** if the
hash mismatches, watermark is broken, AI says "copy", pHash is not similar, or
there's no matching on-chain record. Endpoint: `POST /api/security/check`
(User Portal → "Authenticity Check").

### Attack matrix
| Attack | L1 | L2 | L3 | L4 | L5 |
|--------|:--:|:--:|:--:|:--:|:--:|
| Screenshot | catches | catches | maybe | catches | validates |
| Photocopy | catches | catches | maybe | catches | validates |
| Phone photo | catches | catches | catches | catches | validates |
| Re-saved JPEG | catches | passes | maybe | passes | validates |
| Edit/Photoshop | catches | catches | catches | catches | validates |
| **Original file** | **pass** | **pass** | **pass** | **pass** | **pass** |

---

## 5. Site-Gated Encryption Vault

The privacy layer for stored documents. **Goal: a document only opens when the
passphrase is entered on our site** — a leaked CID is useless.

- **Algorithm:** AES-256-GCM
- **Key derivation:** `scrypt(passphrase + DOC_MASTER_KEY, salt)` — needs **both** the user's passphrase **and** the server's secret master key (`DOC_MASTER_KEY`, in `.env`, never sent to clients)
- **Blob format:** `MAGIC "DVSITE01" (8B) | salt (16B) | iv (12B) | authTag (16B) | ciphertext`
- **What's on IPFS:** only the ciphertext blob — anyone fetching the CID gets unreadable bytes starting `DVSITE01…`
- **Encrypt:** at publish, server-side, after optional watermarking + fingerprinting
- **Decrypt:** only on the server, after login + wallet signature + correct passphrase (HTTP `428` → passphrase prompt → retry)
- **Trade-off:** not zero-knowledge — the server can decrypt during an authorized view (required for "only opens on our site"). Server never stores the passphrase or plaintext.

> ⚠️ `DOC_MASTER_KEY` must be kept secret and backed up. If lost, all encrypted docs are unrecoverable.

---

## 6. Smart Contract — `DocVerifyRegistry.sol` (Sepolia)

```solidity
struct Document {
    bytes32 fileHash;   // keccak256 of stored bytes
    address issuer;     // sender wallet
    address receiver;   // recipient wallet
    string  ipfsCID;    // IPFS CID (encrypted blob)
    string  docType;
    string  docNumber;
    uint256 issuedAt;
    bool    exists;
}
```
| Function | Purpose |
|----------|---------|
| `issueDocument(docId, fileHash, receiver, ipfsCID, docType, docNumber)` | Publish (issuer's MetaMask, pays gas) |
| `getDocument(docId)` | Read full record |
| `canAccess(docId, wallet)` | True only for issuer or receiver |
| `verifyHash(docId, fileHash)` | Confirm a file matches on-chain |
| `getIssuedDocs / getReceivedDocs(wallet)` | Enumerate a wallet's docs |

---

## 7. Data Model (MongoDB)

| Collection | Key fields |
|------------|-----------|
| `users` | fullName, email (unique), password (bcrypt), phone, walletAddress (unique, sparse) |
| `issued_documents` | docId, fileHash, **sha256, pHash, watermarked**, issuerWallet, receiverWallet, **receiverEmail**, documentCID, **mimeType, fileName**, docType, docNumber, transactionHash, **encrypted**, issuedAt |
| `document_verifications` | qrId, docType, docNumber, fileHash, transactionHash, verificationStatus, userId, documentCID |
| `authorized_documents` | docNumber (unique), docType |
| `user_settings`, `contact_messages`, `otps` (TTL 5 min), `sessions` | profile, messages, OTP, session store |

---

## 8. API Reference

**Auth (User Portal, session):** `POST /api/auth/{send-email-otp, verify-email-otp, signup, signin, logout}`
**Profile:** `GET/PUT /api/profile` · `POST /api/profile/{link-wallet, unlink-wallet}` · `PUT /api/settings`
**User docs:** `POST /api/verify` · `GET /api/documents` · `POST /api/documents/:id/view` · `GET /api/stats` · `GET /api/qr-check` · `POST /api/qr-verify-signature`
**5-layer:** `POST /api/security/check`
**Received:** `GET /api/received-documents` · `POST /api/received-documents/:id/view` (passphrase-gated)
**Issuer (wallet-signature):** `POST /api/issuer/{upload, record, documents}` · `POST /api/issuer/documents/:id/view` (passphrase-gated)

---

## 9. Core Flows

### 9.1 Issuer publishes an encrypted document
```mermaid
sequenceDiagram
    actor I as Issuer (Browser)
    participant FE as Vanilla SPA
    participant MM as MetaMask
    participant BE as Express
    participant OCR as Python OCR (opt)
    participant IPFS as Pinata
    participant CH as Sepolia
    participant DB as MongoDB

    I->>FE: file + receiver(wallet+email) + passphrase
    FE->>BE: POST /api/issuer/upload (plaintext + passphrase)
    BE->>OCR: embed watermark (L2, if running)
    BE->>BE: SHA-256 + pHash fingerprints (L1/L3)
    BE->>BE: vaultEncrypt(plaintext, passphrase + masterKey)
    BE->>IPFS: pin ENCRYPTED blob → CID
    BE-->>FE: docId, CID, fileHash, fingerprints
    FE->>MM: issueDocument(...) tx
    MM->>CH: write record (issuer pays gas)
    CH-->>FE: txHash
    FE->>BE: POST /api/issuer/record (mirror)
    BE->>DB: save issued_document
    BE->>I: email recipient
```

### 9.2 Recipient opens a document (site-gated)
```mermaid
sequenceDiagram
    actor R as Recipient (Browser)
    participant FE as SPA
    participant BE as Express
    participant IPFS as Pinata
    R->>FE: Received Documents → View
    FE->>BE: POST /received-documents/:id/view (wallet signature)
    BE->>IPFS: fetch ciphertext (DVSITE01 blob)
    BE-->>FE: 428 needsPassphrase
    FE->>R: prompt passphrase (on our site)
    FE->>BE: retry with passphrase
    BE->>BE: vaultDecrypt(masterKey + passphrase)
    BE-->>FE: decrypted file (correct mime) → opens
```

### 9.3 5-Layer Authenticity Check
```mermaid
sequenceDiagram
    actor U as User
    participant BE as Express
    participant J as jimp
    participant G as Gemini
    participant OCR as Python (opt)
    participant CH as Sepolia
    U->>BE: POST /api/security/check (file)
    BE->>BE: L1 SHA-256 → match registered original
    BE->>J: L3 pHash (nearest match)
    BE->>OCR: L2 watermark verify (if running)
    BE->>G: L4 AI forensics (images)
    BE->>CH: L5 on-chain record check
    BE-->>U: VERIFIED / REJECTED + score + per-layer detail
```

---

## 10. Security Model

| Concern | Mechanism |
|---------|-----------|
| User auth | httpOnly session cookie, bcrypt, email OTP |
| Issuer auth | MetaMask `personal_sign` → server recovers + matches address |
| Doc access | issuer/receiver wallet signature; recipient also matched by email |
| Confidentiality | Site-gated AES-256-GCM vault (master key + passphrase) |
| Integrity / anti-copy | 5-layer model + on-chain `verifyHash` |
| Transport/app | Helmet headers, rate limiting, mongo-sanitize, upload limits, CORS lock |
| Secrets | `.env` (gitignored): `DOC_MASTER_KEY`, `PRIVATE_KEY`, DB/Pinata/Gemini/SMTP keys |

---

## 11. Directory Structure

```
Final_Doc_V-main/
├── ARCHITECTURE.md            ← this file
├── PROJECT_NOTES.md           ← build log / checkpoints
└── docV/
    ├── server.js              ← Express app + all routes
    ├── services/
    │   ├── securityService.js ← 5-layer orchestrator (L1/L3/L4 + L2 client)
    │   └── vaultService.js    ← site-gated AES-256-GCM vault
    ├── contracts/
    │   ├── DocVerifyRegistry.sol
    │   └── README_REMIX.md
    ├── ocr-service/           ← optional Python L2 service
    │   ├── main.py · requirements.txt · README.md
    ├── frontend/              ← served SPA
    │   ├── index.html · script.js · style.css · contract.js
    ├── .env                   ← secrets (gitignored)
    └── package.json
```

---

## 12. Environment Variables (`docV/.env`)

| Variable | Purpose |
|----------|---------|
| `MONGODB_URI` | MongoDB Atlas |
| `PORT` | 5000 |
| `SESSION_SECRET` | session signing |
| `WEB3_PROVIDER_URL` | Infura Sepolia RPC |
| `ACCOUNT_ADDRESS` / `PRIVATE_KEY` | server wallet (User Portal tx) |
| `PINATA_API_KEY` / `PINATA_SECRET_API_KEY` | IPFS pinning |
| `GEMINI_API_KEY` | Gemini AI |
| `EMAIL_USER` / `EMAIL_PASS` | Gmail SMTP |
| **`DOC_MASTER_KEY`** | **vault master key (site-gated encryption)** |
| `OCR_SERVICE_URL` | optional Python L2 service URL |
| `CLIENT_ORIGIN` | optional CORS origin |

> Contract address lives in `frontend/contract.js` (`CONTRACT_ADDRESS`).

---

## 13. Run

```bash
# Main app
cd docV
npm install
npm start                  # → http://localhost:5000

# Optional Layer-2 watermark service (second terminal)
cd docV/ocr-service
python -m venv venv && venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --port 8100
# then set OCR_SERVICE_URL=http://localhost:8100 in docV/.env and restart
```

Issuer actions need MetaMask on **Sepolia** + a little test ETH.

---

## 14. Notes & Limitations
- L2 (watermark) requires the optional Python service; otherwise it reports "off" and the verdict uses L1/L3/L4/L5.
- AI layer uses **Gemini** (Claude Vision is an alternative in the design docs).
- Sepolia testnet only; mainnet/Polygon = redeploy contract + update `contract.js` + RPC.
- For production: serve over HTTPS, `NODE_ENV=production` (secure cookies), rotate all secrets, back up `DOC_MASTER_KEY`.

*See `PROJECT_NOTES.md` for the running build log.*
