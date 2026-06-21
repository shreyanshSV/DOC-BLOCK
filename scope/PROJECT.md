# DocVerify — Unified Project & Architecture Document

**Blockchain-Powered Document Verification & Publishing Platform with 5-Layer Anti-Copy Security**

> A two-portal web application that lets organisations **publish** original
> documents on-chain and lets users **verify** documents against an immutable
> blockchain + IPFS record, with wallet-gated access, AI-assisted forgery
> detection, and a five-layer anti-copy security model that rejects screenshots,
> photocopies, and phone photos.

- **Version:** 2.0
- **Last updated:** 2026-06-06
- **Network:** Ethereum **Sepolia** testnet (Chain ID: `11155111`)
- **Explorer:** `sepolia.etherscan.io`
- **Faucet:** `sepoliafaucet.com`, `faucets.chain.link/sepolia`, `sepolia-faucet.pk910.de`
- **Contract deployment:** Remix IDE (browser) — **never Hardhat/Truffle**
- **Deployed contract (current build):** `0xf0Ad70110e8016c2777E09465b40CA43f72a45c5`

> **About this document.** It merges three sources into one reference:
> the shipped **ARCHITECTURE.md** (the running build), the **DocVerify v2 Complete
> Build Guide** (the Next.js rebuild + full 5-layer implementation), and the
> **5-Layer Security Map** PDF. Where the running build and the v2 rebuild differ,
> both are shown and clearly labelled **[Current build]** vs **[v2 rebuild target]**.

---

## 1. Overview

DocVerify solves a single problem: **proving a document is authentic and
unaltered, and controlling who can open it.** It does this by combining
independent trust anchors:

| Anchor | Purpose |
|--------|---------|
| **Blockchain (Sepolia)** | Immutable record of each document's fingerprint(s), issuer, receiver |
| **IPFS (Pinata)** | Decentralised storage of the actual file (optionally encrypted) |
| **Wallet signatures (MetaMask / SIWE)** | Wallet-based identity & access control (only sender/receiver) |
| **AI + hashing + watermark + pHash** | The 5-layer anti-copy model: forgery/screenshot detection and exact-match fingerprinting |

The product is split into **two portals served by one application**:

- **User Portal** — email/password accounts. Users upload documents to *verify*
  them (AI extraction → authorisation check → hash on-chain → IPFS → QR code).
  MetaMask is used to *unlock* full details of a verified document.
- **Issuer Portal** — pure MetaMask login (no password). An issuer *publishes*
  an original document, binding it to a **receiver** wallet. The file is
  optionally encrypted in-browser. Only the **issuer** and **receiver** wallets
  can open it.

**Key architectural decision** — the two portals use *different* blockchain write models:

- **User Portal** → the **server** signs the tx with `PRIVATE_KEY` (centralised, server pays gas).
- **Issuer Portal** → the **issuer's MetaMask** signs the tx (decentralised, issuer pays gas).

---

## 2. The 5-Layer Anti-Copy Security System

This is the centerpiece of DocVerify and what makes it reject screenshots,
photocopies, and phone photos. **Only the original digital file passes all five
layers.**

```
┌─────────────────────────────────────────────────────────────────┐
│            5-LAYER ANTI-COPY SECURITY SYSTEM                       │
│  SHA-256 · Invisible Watermark · Perceptual Hash · AI · Blockchain │
│                    Zero-Copy Tolerance                             │
└─────────────────────────────────────────────────────────────────┘
                              │
   LAYER 1  ▼  SHA-256 Exact File Hash
            crypto.createHash · raw file bytes · 64-char hex · on-chain
            File uploaded → SHA-256(bytes) → compare blockchain → exact match = original
                              │
   LAYER 2  ▼  Invisible Watermark (DWT-DCT Steganography)
            invisible-watermark · frequency domain · survives compression
            Original image → embed doc_id → extract watermark → intact = authentic
                              │
   LAYER 3  ▼  Perceptual Hash (pHash)
            imagehash · 64-bit fingerprint · Hamming distance · visual similarity
            Compute pHash → Hamming distance → 0–5 = identical → 6–15 = suspicious
                              │
   LAYER 4  ▼  AI Forensics (Claude Vision)
            Claude Sonnet Vision · moiré detection · scan-line analysis · forgery class
            Image analysis → AI pattern check → classify method → confidence score
                              │
   LAYER 5  ▼  Blockchain Immutable Record (Sepolia / Polygon)
            DocVerifyRegistry.sol · SHA-256 + pHash + watermark status on-chain
            All fingerprints stored → cannot be altered → anyone can verify → trustless
                              │
                              ▼
        ✓ All 5 layers pass → VERIFIED (original file from legitimate holder)
        ✗ Any layer fails   → REJECTED ("This appears to be a screenshot" · 94% confidence)
```

### How it works

When an issuer **registers** a document, three fingerprints are created and
stored on-chain:

1. SHA-256 hash of raw file bytes
2. Perceptual hash (pHash) of visual content
3. Invisible watermark embedded in the image

When someone **uploads** a document for verification, all five layers check it.

### Layer 1 — SHA-256 Exact File Hash

Computes SHA-256 of the raw file bytes and checks the blockchain for a match.
A screenshot is different bytes → a different hash → an instant reject.

```typescript
// server/services/security.ts
import crypto from "crypto";

export function computeFileHash(buffer: Buffer): string {
  return crypto.createHash("sha256").update(buffer).digest("hex");
}

export function verifyFileHash(buffer: Buffer, expectedHash: string): boolean {
  return computeFileHash(buffer) === expectedHash;
}
```

> **[Current build]** uses `web3.utils.sha3(fileBytes)` (keccak256) instead of
> SHA-256 for the on-chain fingerprint. **[v2 rebuild]** standardises on SHA-256.

### Layer 2 — Invisible Watermark (DWT-DCT Steganography)

Embeds hidden data (the doc ID) into image pixels using frequency-domain
encoding. Survives JPEG compression but is destroyed by screenshots and
photocopies. Library: `pip install invisible-watermark`.

```python
# ocr-service/main.py — watermark endpoints
from imwatermark import WatermarkEncoder, WatermarkDecoder
import cv2
import numpy as np

@app.post("/watermark/embed")
async def embed_watermark(file: UploadFile, doc_id: str):
    img = cv2.imdecode(np.frombuffer(await file.read(), np.uint8), cv2.IMREAD_COLOR)
    encoder = WatermarkEncoder()
    encoder.set_watermark("bytes", doc_id.encode("utf-8"))
    watermarked = encoder.encode(img, "dwtDct")
    _, buffer = cv2.imencode(".png", watermarked)
    return Response(content=buffer.tobytes(), media_type="image/png")

@app.post("/watermark/verify")
async def verify_watermark(file: UploadFile, expected_id: str):
    img = cv2.imdecode(np.frombuffer(await file.read(), np.uint8), cv2.IMREAD_COLOR)
    decoder = WatermarkDecoder("bytes", len(expected_id) * 8)
    extracted = decoder.decode(img, "dwtDct")
    match = extracted.decode("utf-8", errors="ignore").strip("\x00") == expected_id
    return {"intact": match, "extracted": extracted.decode("utf-8", errors="ignore")}
```

> **[Current build]** lists L2 as a **design target** (documented, not in the
> Node build). **[v2 rebuild]** implements it in the PaddleOCR FastAPI service.

### Layer 3 — Perceptual Hash (pHash)

Creates a visual fingerprint independent of file format/resolution. Two images
that look the same have similar pHashes. Catches slight crops, brightness
adjustments, and re-saves. Library: `pip install imagehash`.

```python
# ocr-service/main.py — pHash endpoints
import imagehash
from PIL import Image
import io

@app.post("/phash/compute")
async def compute_phash(file: UploadFile):
    img = Image.open(io.BytesIO(await file.read()))
    ph = str(imagehash.phash(img))
    return {"phash": ph}

@app.post("/phash/compare")
async def compare_phash(file: UploadFile, expected_phash: str):
    img = Image.open(io.BytesIO(await file.read()))
    current = imagehash.phash(img)
    expected = imagehash.hex_to_hash(expected_phash)
    distance = current - expected
    return {"distance": int(distance), "similar": distance < 10, "identical": distance < 5}
```

Hamming distance interpretation: `0–5` = identical, `6–15` = suspicious.

> **[Current build]** lists L3 as a **design target**. **[v2 rebuild]** implements it.

### Layer 4 — AI Forensics (Claude Vision)

Detects physical signs of copying: moiré patterns (screen), scan lines
(photocopy), perspective distortion (phone photo), screen reflections, JPEG
artifacts, and colour banding.

```typescript
// server/services/ai-forensics.ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

export async function analyzeDocumentAuthenticity(imageBase64: string) {
  const response = await client.messages.create({
    model: "claude-sonnet-4-20250514",
    max_tokens: 500,
    messages: [{
      role: "user",
      content: [
        {
          type: "image",
          source: { type: "base64", media_type: "image/png", data: imageBase64 }
        },
        {
          type: "text",
          text: `Analyze this document image for signs of copying or tampering.
Check for: moiré patterns (screen photo), scan lines (photocopy),
perspective distortion (phone photo), JPEG artifacts, screen bezels,
reflections, color banding, unnatural sharpness.
Respond ONLY with JSON:
{"is_original": boolean, "method": "original_scan|screenshot|photocopy|phone_photo|edited|unknown", "confidence": 0.0-1.0, "details": "brief explanation"}`
        }
      ]
    }]
  });
  return JSON.parse(response.content[0].text);
}
```

> **[Current build]** uses **Google Gemini 1.5 Flash** for the AI layer
> (image analysis + field extraction). **[v2 rebuild]** uses **Claude Sonnet
> Vision**. The security-map PDF references Claude Vision / PaddleOCR conceptually.

### Layer 5 — Blockchain Immutable Record (Sepolia)

All fingerprints are stored permanently on Ethereum Sepolia via
`DocVerifyRegistry.sol`:

- `bytes32 fileHash` — SHA-256
- `bytes32 pHash` — perceptual hash
- `bool watermarked` — whether a watermark was embedded

Anyone can call `verifyDocument(hash)` for **free** to check all fingerprints.
Records cannot be altered after registration.

### Attack Matrix — what catches what

| Attack | L1 SHA-256 | L2 Watermark | L3 pHash | L4 AI | L5 Chain |
|--------|:----------:|:------------:|:--------:|:-----:|:--------:|
| Screenshot of screen | CATCHES | CATCHES | Maybe | CATCHES | Validates |
| Photocopy of paper | CATCHES | CATCHES | Maybe | CATCHES | Validates |
| Phone photo of paper | CATCHES | CATCHES | CATCHES | CATCHES | Validates |
| Re-saved JPEG | CATCHES | Passes | Maybe | Passes | Validates |
| Photoshop edit | CATCHES | CATCHES | CATCHES | CATCHES | Validates |
| Crop / brightness adj | CATCHES | CATCHES | CATCHES | CATCHES | Validates |
| **Original file (legit)** | **Passes** | **Passes** | **Passes** | **Passes** | **Passes** |

Only the original digital file passes all five layers.

### 5-Layer Verification Flow (step by step)

1. **User uploads document** → Zod validates file type (PDF/PNG/JPEG) and size (<10MB)
2. **SHA-256 hash** → compute hash of raw bytes → check blockchain → exact match = instant verified
3. **PaddleOCR** → extract document number via GPU → fallback to Claude Vision if down
4. **Database lookup** → check document number against `AuthorizedDocument` whitelist
5. **Watermark check** → send to `/watermark/verify` → intact = authentic, degraded = copy
6. **pHash comparison** → compute pHash → compare with on-chain pHash → Hamming distance
7. **AI forensics** → if watermark degraded OR pHash suspicious → Claude Vision analyzes for copy artifacts
8. **Final verdict** → all layers pass = verified; any critical fail = rejected with reason

### Security Orchestrator

```typescript
// server/services/security.ts — main orchestrator
export async function runSecurityCheck(fileBuffer: Buffer, docId: string) {
  const results = {
    sha256: { hash: "", match: false },
    watermark: { intact: false, extracted: "" },
    phash: { hash: "", distance: 0, similar: false },
    aiForensics: { isOriginal: true, method: "unknown", confidence: 0 },
    blockchain: { exists: false, revoked: false },
  };

  // Layer 1: SHA-256
  results.sha256.hash = computeFileHash(fileBuffer);
  // check against blockchain...

  // Layer 2: Watermark
  const wmResult = await fetch("http://localhost:8100/watermark/verify", {
    method: "POST",
    body: createFormData(fileBuffer, docId),
  });
  results.watermark = await wmResult.json();

  // Layer 3: pHash
  const phResult = await fetch("http://localhost:8100/phash/compute", {
    method: "POST",
    body: createFormData(fileBuffer),
  });
  results.phash = await phResult.json();
  // compare with on-chain pHash...

  // Layer 4: AI Forensics (only if L2 or L3 suspicious)
  if (!results.watermark.intact || results.phash.distance > 5) {
    const base64 = fileBuffer.toString("base64");
    results.aiForensics = await analyzeDocumentAuthenticity(base64);
  }

  // Layer 5: Blockchain verification
  // call contract.verifyDocument(hash)...

  // Verdict
  const passed = results.sha256.match
    && results.watermark.intact
    && results.phash.similar
    && results.aiForensics.isOriginal
    && results.blockchain.exists
    && !results.blockchain.revoked;

  return { passed, results };
}
```

> The Issuer Portal adds a 6th protection the map doesn't cover: **client-side
> AES-GCM encryption**, so the IPFS bytes are unreadable without the passphrase
> (see §11).

---

## 3. Technology Stack

The table contrasts the running build (v1/current) with the v2 rebuild target.

| Layer | Current build (shipped) | v2 rebuild target | Why |
|-------|-------------------------|-------------------|-----|
| Frontend | Vanilla HTML + CDN Tailwind (ES modules, no build step) | Next.js 15 + TypeScript + Tailwind + shadcn/ui | SSR for QR pages, real routing, type safety |
| Wallet | Raw `window.ethereum` + web3.js / ethers.js v5.7.2 | wagmi v2 + viem + RainbowKit | Type-safe, multi-wallet, tree-shakeable |
| Auth | Express session + bcrypt passwords + email OTP | NextAuth + SIWE (Sign-In with Ethereum) | Zero passwords, wallet IS identity |
| API | Express.js monolith (`server.js`) | Next.js API routes + tRPC | End-to-end type safety, co-located |
| Validation | None | Zod schemas (shared client + server) | Single source of truth |
| Database | MongoDB Atlas + Mongoose | MongoDB + Prisma ORM | Type-safe queries, auto-complete |
| Cache/Queue | None | Local Redis + BullMQ | Job queue, rate limiting, sessions |
| OCR / extraction | Google Gemini 1.5 Flash | PaddleOCR GPU (RTX 4060) + Claude Vision fallback | 97% accuracy, sub-1s, free locally |
| Anti-copy | L1 + L4 + L5 (L2/L3 design targets) | Full 5-layer (SHA-256 + watermark + pHash + AI + blockchain) | Rejects screenshots, photocopies, phone photos |
| Blockchain | Sepolia + `DocVerifyRegistry.sol` | Sepolia + Solidity contract (AccessControl) | On-chain queryability, events, access control |
| Contract tools | Remix IDE (browser) | Remix IDE + OpenZeppelin + Etherscan | No local framework, deploy from browser |
| RPC | Infura | Alchemy or Infura (Sepolia endpoint) | Free tier, better dashboard |
| IPFS | Pinata | Pinata (keep) | Free tier works |
| Indexing | None | The Graph (Sepolia subgraph) | Query verified docs via GraphQL |
| Automation | None | n8n self-hosted + OpenClaw | Email alerts, WhatsApp bot |
| Encryption | Web Crypto AES-GCM (client-side) | Web Crypto AES-GCM (client-side) | IPFS bytes unreadable without passphrase |
| QR | qrcode + html5-qrcode | qrcode + SSR verify page | Public QR status check |
| DevOps | None | Local Docker Compose → VPS later | Local first, cloud when stable |
| Testing | None | Vitest + Playwright | Unit + E2E tests |

Additional current-build libraries: Multer (multipart uploads), Pinata SDK,
Nodemailer (OTP email), Chart.js (analytics dashboard).

---

## 4. High-Level Architecture

### Current build (Express monolith)

```mermaid
graph TB
    subgraph Client["🌐 Browser"]
        UP["User Portal<br/>(email/password)"]
        IP["Issuer Portal<br/>(MetaMask)"]
        MM["MetaMask Wallet"]
    end

    subgraph Server["🖥️ Express Server (server.js, port 5000)"]
        AUTH["Auth & Sessions"]
        VAPI["/api/verify (User)"]
        IAPI["/api/issuer/* (Issuer)"]
        SIG["Signature Verifier"]
    end

    subgraph External["☁️ External Services"]
        DB[("MongoDB Atlas")]
        IPFS[("IPFS / Pinata")]
        GEM["Google Gemini AI"]
        MAIL["Gmail SMTP"]
    end

    subgraph Chain["⛓️ Ethereum Sepolia"]
        SC["DocVerifyRegistry.sol<br/>0xf0Ad…45c5"]
    end

    UP -->|REST + cookie| AUTH
    UP -->|upload doc| VAPI
    IP -->|REST + wallet sig| IAPI
    IP -.->|issueDocument tx| MM --> SC
    IP -.->|read getDocument| SC

    VAPI --> GEM
    VAPI --> IPFS
    VAPI -->|backend key tx| SC
    IAPI --> IPFS
    IAPI --> DB
    AUTH --> DB
    AUTH --> MAIL
    VAPI --> DB
    IAPI --> SIG
```

### v2 rebuild (Next.js + services)

```mermaid
graph TB
    subgraph Client["🌐 Browser (Next.js 15)"]
        NEXT["App Router UI + shadcn/ui"]
        RK["RainbowKit / wagmi / viem"]
    end

    subgraph Edge["🖥️ Next.js Server"]
        TRPC["tRPC routers"]
        NAUTH["NextAuth + SIWE"]
        SEC["security.ts (5-layer orchestrator)"]
        AIF["ai-forensics.ts (Claude Vision)"]
    end

    subgraph Local["🧰 Local services (Docker / GPU)"]
        OCR["PaddleOCR FastAPI :8100 (RTX 4060)"]
        REDIS[("Redis + BullMQ")]
        MONGO[("MongoDB + Prisma")]
        N8N["n8n webhooks"]
    end

    subgraph External["☁️ External"]
        IPFS[("IPFS / Pinata")]
        GRAPH["The Graph subgraph"]
    end

    subgraph Chain["⛓️ Ethereum Sepolia"]
        SC["DocVerifyRegistry.sol"]
    end

    NEXT --> TRPC
    NEXT --> RK --> SC
    TRPC --> NAUTH
    TRPC --> SEC
    SEC --> AIF
    SEC --> OCR
    SEC --> IPFS
    SEC --> SC
    TRPC --> REDIS
    TRPC --> MONGO
    TRPC --> N8N
    GRAPH --> SC
```

---

## 5. Smart Contracts

The contract stores fingerprints only — never the file itself. Deployed via
**Remix IDE** to Sepolia.

### 5.1 Current build — `DocVerifyRegistry.sol` (issuer/receiver model)

```solidity
struct Document {
    bytes32 fileHash;   // keccak256 of the raw file bytes
    address issuer;     // sender / publishing wallet
    address receiver;   // recipient wallet allowed to access
    string  ipfsCID;    // IPFS content identifier
    string  docType;    // e.g. "Degree Certificate"
    string  docNumber;  // human-readable number
    uint256 issuedAt;   // block timestamp
    bool    exists;
}
mapping(bytes32 => Document) documents;       // by docId
mapping(address => bytes32[]) issuedBy;       // issuer -> docIds
mapping(address => bytes32[]) receivedBy;     // receiver -> docIds
```

| Function | Access | Purpose |
|----------|--------|---------|
| `issueDocument(docId, fileHash, receiver, ipfsCID, docType, docNumber)` | issuer wallet | Publish a record (emits `DocumentIssued`) |
| `getDocument(docId)` | view | Read full record |
| `canAccess(docId, wallet)` | view | True only for issuer or receiver |
| `verifyHash(docId, fileHash)` | view | Confirm a file matches what was published |
| `getIssuedDocs(wallet)` | view | docIds a wallet issued |
| `getReceivedDocs(wallet)` | view | docIds a wallet received |

> All on-chain data is public by nature. The contract restricts *who is
> authorised* (`canAccess`); confidentiality of the file is enforced by the app
> layer + optional AES encryption.

### 5.2 v2 rebuild — `DocVerifyRegistry.sol` (AccessControl + fingerprints)

Solidity `^0.8.20`, uses OpenZeppelin AccessControl. Stores SHA-256 + pHash +
watermark flag on-chain.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/AccessControl.sol";

contract DocVerifyRegistry is AccessControl {

    bytes32 public constant ISSUER_ROLE = keccak256("ISSUER_ROLE");

    struct Document {
        address issuer;
        uint256 timestamp;
        string  docType;
        string  ipfsCID;
        bytes32 pHash;
        bool    watermarked;
        bool    revoked;
    }

    mapping(bytes32 => Document) public documents;
    mapping(address => bytes32[]) public issuerDocuments;
    uint256 public totalDocuments;

    event DocumentRegistered(
        bytes32 indexed fileHash,
        address indexed issuer,
        string  docType,
        string  ipfsCID,
        bytes32 pHash,
        bool    watermarked,
        uint256 timestamp
    );

    event DocumentRevoked(
        bytes32 indexed fileHash,
        address indexed revokedBy,
        uint256 timestamp
    );

    constructor() {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
        _grantRole(ISSUER_ROLE, msg.sender);
    }

    function registerDocument(
        bytes32 _fileHash,
        string calldata _docType,
        string calldata _ipfsCID,
        bytes32 _pHash,
        bool    _watermarked
    ) external onlyRole(ISSUER_ROLE) {
        require(documents[_fileHash].timestamp == 0, "Already registered");
        require(_fileHash != bytes32(0), "Empty hash");
        require(bytes(_ipfsCID).length > 0, "Empty CID");

        documents[_fileHash] = Document({
            issuer: msg.sender,
            timestamp: block.timestamp,
            docType: _docType,
            ipfsCID: _ipfsCID,
            pHash: _pHash,
            watermarked: _watermarked,
            revoked: false
        });

        issuerDocuments[msg.sender].push(_fileHash);
        totalDocuments++;

        emit DocumentRegistered(
            _fileHash, msg.sender, _docType, _ipfsCID,
            _pHash, _watermarked, block.timestamp
        );
    }

    function verifyDocument(bytes32 _fileHash)
        external view returns (
            bool exists,
            address issuer,
            uint256 timestamp,
            string memory docType,
            string memory ipfsCID,
            bytes32 pHash,
            bool watermarked,
            bool revoked
        )
    {
        Document storage doc = documents[_fileHash];
        if (doc.timestamp == 0) {
            return (false, address(0), 0, "", "", bytes32(0), false, false);
        }
        return (
            true, doc.issuer, doc.timestamp,
            doc.docType, doc.ipfsCID, doc.pHash,
            doc.watermarked, doc.revoked
        );
    }

    function revokeDocument(bytes32 _fileHash) external onlyRole(ISSUER_ROLE) {
        Document storage doc = documents[_fileHash];
        require(doc.timestamp != 0, "Not found");
        require(!doc.revoked, "Already revoked");
        require(
            doc.issuer == msg.sender || hasRole(DEFAULT_ADMIN_ROLE, msg.sender),
            "Not authorized"
        );
        doc.revoked = true;
        emit DocumentRevoked(_fileHash, msg.sender, block.timestamp);
    }

    function batchRegister(
        bytes32[] calldata _fileHashes,
        string[] calldata _docTypes,
        string[] calldata _ipfsCIDs,
        bytes32[] calldata _pHashes,
        bool[] calldata _watermarked
    ) external onlyRole(ISSUER_ROLE) {
        require(_fileHashes.length == _docTypes.length, "Mismatch");
        require(_fileHashes.length == _ipfsCIDs.length, "Mismatch");
        require(_fileHashes.length == _pHashes.length, "Mismatch");
        require(_fileHashes.length == _watermarked.length, "Mismatch");
        require(_fileHashes.length <= 100, "Max 100");

        for (uint256 i = 0; i < _fileHashes.length; i++) {
            bytes32 h = _fileHashes[i];
            require(documents[h].timestamp == 0, "Duplicate");

            documents[h] = Document({
                issuer: msg.sender,
                timestamp: block.timestamp,
                docType: _docTypes[i],
                ipfsCID: _ipfsCIDs[i],
                pHash: _pHashes[i],
                watermarked: _watermarked[i],
                revoked: false
            });

            issuerDocuments[msg.sender].push(h);
            emit DocumentRegistered(
                h, msg.sender, _docTypes[i], _ipfsCIDs[i],
                _pHashes[i], _watermarked[i], block.timestamp
            );
        }
        totalDocuments += _fileHashes.length;
    }

    function addIssuer(address _issuer) external onlyRole(DEFAULT_ADMIN_ROLE) {
        require(_issuer != address(0), "Zero address");
        grantRole(ISSUER_ROLE, _issuer);
    }

    function removeIssuer(address _issuer) external onlyRole(DEFAULT_ADMIN_ROLE) {
        revokeRole(ISSUER_ROLE, _issuer);
    }

    function getIssuerDocCount(address _issuer) external view returns (uint256) {
        return issuerDocuments[_issuer].length;
    }

    function isIssuer(address _addr) external view returns (bool) {
        return hasRole(ISSUER_ROLE, _addr);
    }
}
```

### Deploy via Remix IDE

1. Open `remix.ethereum.org`
2. Create file `DocVerifyRegistry.sol`, paste the code
3. Plugin Manager → install the **OpenZeppelin** plugin
4. Compiler tab → Solidity `0.8.20+` → Compile
5. Deploy tab → Environment = "Injected Provider - MetaMask"
6. Ensure MetaMask is on **Sepolia** (Chain ID `11155111`)
7. Click Deploy → MetaMask confirms → contract deployed
8. Copy address → `contracts/deployed-addresses.json`
9. Copy ABI (Compilation Details → ABI) → `contracts/abi.json`
10. On `sepolia.etherscan.io` → find contract → Verify & Publish → paste source

---

## 6. Data Models

### 6.1 Current build — MongoDB (Mongoose)

| Collection | Model | Key fields |
|------------|-------|-----------|
| `users` | User | fullName, email (unique), password (bcrypt), phone, walletAddress (unique, sparse) |
| `document_verifications` | DocumentVerification | qrId, docId, docType, docNumber, fileHash, transactionHash, verificationStatus, userId, documentCID |
| `issued_documents` | IssuedDocument | docId (unique), fileHash, issuerWallet, receiverWallet, documentCID, docType, docNumber, transactionHash, **encrypted**, issuedAt |
| `authorized_documents` | AuthorizedDocument | docNumber (unique), docType |
| `contact_messages` | ContactMessage | subject, message, submittedBy |
| `user_settings` | UserSettings | userId, emailNotifications, smsNotifications |
| `otps` | OTP | email, otp, createdAt (TTL 5 min) |
| `sessions` | (connect-mongodb-session) | session store |

### 6.2 v2 rebuild — Prisma (MongoDB)

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "mongodb"
  url      = env("DATABASE_URL")
}

model User {
  id              String    @id @default(auto()) @map("_id") @db.ObjectId
  walletAddress   String    @unique
  fullName        String?
  email           String?   @unique
  phone           String?
  role            Role      @default(USER)
  emailVerified   Boolean   @default(false)
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt

  verifications   Verification[]
  settings        UserSettings?
  messages        ContactMessage[]
}

model Issuer {
  id              String    @id @default(auto()) @map("_id") @db.ObjectId
  name            String
  walletAddress   String    @unique
  contactEmail    String
  verified        Boolean   @default(false)
  createdAt       DateTime  @default(now())

  authorizedDocs  AuthorizedDocument[]
}

model AuthorizedDocument {
  id              String    @id @default(auto()) @map("_id") @db.ObjectId
  docNumber       String    @unique
  docType         DocType
  issuerId        String    @db.ObjectId
  issuer          Issuer    @relation(fields: [issuerId], references: [id])
  issuedDate      DateTime?
  expiryDate      DateTime?
  createdAt       DateTime  @default(now())
}

model Verification {
  id                String    @id @default(auto()) @map("_id") @db.ObjectId
  qrId              String    @unique @default(uuid())
  docType           DocType
  docNumber         String
  fileHash          String
  pHash             String?
  watermarked       Boolean   @default(false)
  transactionHash   String?
  ipfsCID           String?
  status            VerificationStatus @default(PENDING)
  blockNumber       Int?
  securityScore     Float?
  rejectionReason   String?
  userId            String    @db.ObjectId
  user              User      @relation(fields: [userId], references: [id])
  submittedAt       DateTime  @default(now())
  verifiedAt        DateTime?
  revokedAt         DateTime?
}

model UserSettings {
  id                  String    @id @default(auto()) @map("_id") @db.ObjectId
  userId              String    @unique @db.ObjectId
  user                User      @relation(fields: [userId], references: [id])
  emailNotifications  Boolean   @default(true)
  webhookUrl          String?
}

model ContactMessage {
  id            String    @id @default(auto()) @map("_id") @db.ObjectId
  subject       String
  message       String
  userId        String    @db.ObjectId
  user          User      @relation(fields: [userId], references: [id])
  createdAt     DateTime  @default(now())
}

enum Role {
  USER
  ADMIN
  ISSUER
}

enum DocType {
  DEGREE
  MARKSHEET
  CERTIFICATE
  LICENSE
  ID_CARD
  OTHER
}

enum VerificationStatus {
  PENDING
  VERIFIED
  REJECTED
  REVOKED
}
```

---

## 7. API Reference (Current build — Express)

### Authentication (User Portal — session based)
| Method | Route | Purpose |
|--------|-------|---------|
| POST | `/api/auth/send-email-otp` | Send email OTP |
| POST | `/api/auth/verify-email-otp` | Verify OTP |
| POST | `/api/auth/signup` | Create account |
| POST | `/api/auth/signin` | Log in (session cookie) |
| POST | `/api/auth/logout` | Destroy session |

### User Profile & Documents (session protected)
| Method | Route | Purpose |
|--------|-------|---------|
| GET/PUT | `/api/profile` | Read/update profile |
| PUT | `/api/settings` | Notification settings |
| POST | `/api/profile/link-wallet` | Link a MetaMask wallet |
| POST | `/api/profile/unlink-wallet` | Unlink wallet |
| POST | `/api/verify` | Upload + AI extract + hash + IPFS + on-chain + QR |
| GET | `/api/documents` | List the user's verified documents |
| POST | `/api/documents/:docId/view` | Fetch file from IPFS (MetaMask signature gated) |
| GET | `/api/stats` | Dashboard statistics |
| GET | `/api/qr-check` | Public QR status check |
| POST | `/api/qr-verify-signature` | Reveal full details after wallet signature |

### Issuer Portal (wallet-signature gated — no session)
| Method | Route | Purpose |
|--------|-------|---------|
| POST | `/api/issuer/upload` | Pin (encrypted) file to IPFS, return keccak hash |
| POST | `/api/issuer/record` | Mirror an on-chain record in MongoDB |
| POST | `/api/issuer/documents` | List docs issued by OR received by a wallet |
| POST | `/api/issuer/documents/:docId/view` | Fetch file (issuer/receiver only) |

Every issuer route verifies a payload of `{ walletAddress, signature, message }`
via `verifyWalletSignature()` (recovers the signer with
`web3.eth.accounts.recover` and checks it matches the claimed address).

> **[v2 rebuild]** replaces these with **tRPC** routers (`auth`, `verify`,
> `profile`, `admin`) plus Next.js API routes:
> `api/auth/[...nextauth]`, `api/trpc/[trpc]`, `api/verify`, `api/upload`, `api/webhook`.

---

## 8. Core Flows (Current build)

### 8.1 User Portal — Verify a document
```mermaid
sequenceDiagram
    actor U as User
    participant FE as Frontend
    participant BE as Server
    participant AI as Gemini
    participant IPFS as Pinata
    participant CH as Sepolia

    U->>FE: Upload doc + type + number
    FE->>BE: POST /api/verify (multipart)
    BE->>AI: Analyse image, extract fields
    AI-->>BE: docType, docNumber, fullText
    BE->>BE: keccak256(file) = fileHash
    BE->>BE: Check authorized_documents
    BE->>IPFS: Pin file → CID
    BE->>CH: sendHashToBlockchain (server key)
    CH-->>BE: txHash
    BE->>BE: Generate QR (qrId)
    BE-->>FE: Verified + hash + CID + QR
```

### 8.2 Issuer Portal — Publish a document
```mermaid
sequenceDiagram
    actor I as Issuer
    participant FE as Frontend
    participant MM as MetaMask
    participant BE as Server
    participant IPFS as Pinata
    participant CH as Sepolia

    I->>FE: Connect MetaMask + sign login
    I->>FE: Receiver wallet + file + passphrase
    FE->>FE: AES-GCM encrypt file (Web Crypto)
    FE->>BE: POST /api/issuer/upload (sig-gated)
    BE->>IPFS: Pin ciphertext → CID
    BE-->>FE: CID + keccak fileHash
    FE->>MM: issueDocument(...) tx
    MM->>CH: Publish record (issuer pays gas)
    CH-->>FE: txHash
    FE->>BE: POST /api/issuer/record (mirror)
    BE-->>FE: Stored ✓
```

### 8.3 Issuer Portal — View / decrypt a document
```mermaid
sequenceDiagram
    actor R as Receiver
    participant FE as Frontend
    participant BE as Server
    participant IPFS as Pinata

    R->>FE: Click "View"
    FE->>BE: POST /api/issuer/documents/:id/view (sig)
    BE->>BE: Verify signer == issuer or receiver
    BE->>IPFS: Fetch ciphertext
    BE-->>FE: base64 content
    FE->>FE: Detect DOCVENC1 header
    FE->>R: Prompt passphrase
    FE->>FE: AES-GCM decrypt (Web Crypto)
    FE->>R: Open document in new tab
```

---

## 9. OCR Service — Complete FastAPI (`ocr-service/main.py`)

All endpoints run on the RTX 4060 at `localhost:8100`. (v2 rebuild component.)

```python
from fastapi import FastAPI, UploadFile, File, Form
from fastapi.responses import Response
from paddleocr import PaddleOCR
from imwatermark import WatermarkEncoder, WatermarkDecoder
import imagehash
from PIL import Image
import numpy as np
import cv2
import io

app = FastAPI()

# Load PaddleOCR model once at startup (GPU)
ocr = PaddleOCR(use_angle_cls=True, lang="en", use_gpu=True)

# ── OCR ──
@app.post("/ocr")
async def extract_text(file: UploadFile = File(...)):
    contents = await file.read()
    image = Image.open(io.BytesIO(contents)).convert("RGB")
    img_array = np.array(image)
    result = ocr.ocr(img_array, cls=True)
    lines = []
    if result and result[0]:
        for line in result[0]:
            lines.append({"text": line[1][0], "confidence": line[1][1]})
    full_text = "\n".join([l["text"] for l in lines])
    return {"text": full_text, "lines": lines}

# ── Watermark Embed ──
@app.post("/watermark/embed")
async def embed_watermark(file: UploadFile = File(...), doc_id: str = Form(...)):
    img = cv2.imdecode(np.frombuffer(await file.read(), np.uint8), cv2.IMREAD_COLOR)
    encoder = WatermarkEncoder()
    encoder.set_watermark("bytes", doc_id.encode("utf-8"))
    watermarked = encoder.encode(img, "dwtDct")
    _, buffer = cv2.imencode(".png", watermarked)
    return Response(content=buffer.tobytes(), media_type="image/png")

# ── Watermark Verify ──
@app.post("/watermark/verify")
async def verify_watermark(file: UploadFile = File(...), expected_id: str = Form(...)):
    img = cv2.imdecode(np.frombuffer(await file.read(), np.uint8), cv2.IMREAD_COLOR)
    decoder = WatermarkDecoder("bytes", len(expected_id) * 8)
    extracted = decoder.decode(img, "dwtDct")
    decoded = extracted.decode("utf-8", errors="ignore").strip("\x00")
    return {"intact": decoded == expected_id, "extracted": decoded}

# ── pHash Compute ──
@app.post("/phash/compute")
async def compute_phash(file: UploadFile = File(...)):
    img = Image.open(io.BytesIO(await file.read()))
    ph = str(imagehash.phash(img))
    return {"phash": ph}

# ── pHash Compare ──
@app.post("/phash/compare")
async def compare_phash(file: UploadFile = File(...), expected_phash: str = Form(...)):
    img = Image.open(io.BytesIO(await file.read()))
    current = imagehash.phash(img)
    expected = imagehash.hex_to_hash(expected_phash)
    distance = current - expected
    return {"distance": int(distance), "similar": distance < 10, "identical": distance < 5}

# ── Health ──
@app.get("/health")
async def health():
    return {"status": "ok", "gpu": True, "endpoints": ["/ocr", "/watermark/embed", "/watermark/verify", "/phash/compute", "/phash/compare"]}
```

### requirements.txt
```
paddlepaddle-gpu==2.6.1.post118
paddleocr
fastapi
uvicorn
python-multipart
invisible-watermark
imagehash
Pillow
opencv-python-headless
numpy
```

### Run the OCR service
```bash
cd ocr-service
python -m venv venv
venv\Scripts\activate              # Windows
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8100
```

---

## 10. wagmi Config & Contract Hooks (v2 rebuild)

```typescript
// lib/wagmi-config.ts
import { http, createConfig } from "wagmi";
import { sepolia } from "wagmi/chains";
import { getDefaultConfig } from "@rainbow-me/rainbowkit";

export const config = getDefaultConfig({
  appName: "DocVerify v2",
  projectId: process.env.NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID!,
  chains: [sepolia],
  transports: {
    [sepolia.id]: http(process.env.NEXT_PUBLIC_SEPOLIA_RPC),
  },
  ssr: true,
});
```

```typescript
// hooks/use-verify-document.ts
import { useReadContract } from "wagmi";
import { sepolia } from "wagmi/chains";
import abi from "@/contracts/abi.json";

const CONTRACT = process.env.NEXT_PUBLIC_CONTRACT_ADDRESS as `0x${string}`;

export function useCheckVerification(fileHash: `0x${string}`) {
  return useReadContract({
    address: CONTRACT,
    abi,
    functionName: "verifyDocument",
    args: [fileHash],
    chainId: sepolia.id,
  });
}
```

```typescript
// hooks/use-register-document.ts
import { useWriteContract } from "wagmi";
import abi from "@/contracts/abi.json";

const CONTRACT = process.env.NEXT_PUBLIC_CONTRACT_ADDRESS as `0x${string}`;

export function useRegisterDocument() {
  return useWriteContract({
    address: CONTRACT,
    abi,
    functionName: "registerDocument",
  });
}
```

---

## 11. Client-Side Encryption (Issuer Portal)

True wallet-to-wallet encryption is **not possible** because MetaMask removed
`eth_getEncryptionPublicKey` / `eth_decrypt`. DocVerify therefore uses
**passphrase-based AES** (chosen approach):

- **Algorithm:** AES-GCM-256, key derived via PBKDF2 (150,000 iterations, SHA-256)
- **Where:** entirely in the browser (Web Crypto API) — server/IPFS only see ciphertext
- **Self-describing blob format:**
  `magic "DOCVENC1" (8B) | mimeLen (2B) | mime | salt (16B) | iv (12B) | ciphertext`
- **Passphrase:** shared by the issuer with the receiver **out of band**; never transmitted
- **Decryption:** the viewer detects the magic header, prompts for the passphrase,
  decrypts locally. Wrong passphrase → AES-GCM auth-tag failure → friendly error.

---

## 12. Security Model

| Concern | Mechanism |
|---------|-----------|
| User auth | Session cookie (httpOnly), bcrypt passwords, email OTP **[Current]** / NextAuth + SIWE **[v2]** |
| Issuer auth | MetaMask `personal_sign` → server recovers & matches address |
| Document access (User) | Owner wallet signature must match record |
| Document access (Issuer) | Signer must be issuer or receiver (app + `canAccess` on-chain) |
| Integrity | keccak256 / SHA-256 file hash stored on-chain; `verifyHash` / `verifyDocument` |
| Anti-copy | The full 5-layer model (§2): SHA-256 + watermark + pHash + AI + blockchain |
| Confidentiality | Optional AES-GCM client-side encryption |
| Tamper evidence | Immutable on-chain record; anyone can re-verify |
| Validation | Zod schemas shared client + server **[v2]** |
| Rate limiting | Redis + per-endpoint middleware **[v2]** |

> **Signature message gotcha (resolved):** the issuer login message is kept
> **single-line** because multipart/form-data normalises `\n` → `\r\n`, which
> would change the signed bytes and break signature recovery.

---

## 13. Project Structure

### 13.1 Current build

```
Final_Doc_V-main/
├── ARCHITECTURE.md
├── PROJECT_NOTES.md             ← working checkpoint / task log
├── DocVerify_5Layer_Security_Map.pdf
└── docV/
    ├── server.js                ← Express server + all API routes
    ├── package.json
    ├── .env                     ← secrets (NOT committed)
    ├── .env.example
    ├── contracts/
    │   ├── DocVerifyRegistry.sol
    │   └── README_REMIX.md       ← Remix deploy guide
    ├── frontend/                ← THE SERVED APP (vanilla)
    │   ├── index.html            ← all pages (guest, auth, user dash, issuer)
    │   ├── script.js             ← all client logic (~4000 lines)
    │   ├── style.css             ← custom + luxe theme
    │   └── contract.js           ← CONTRACT_ADDRESS + ABI + chain config
    ├── services/                ← emailService, otpService
    ├── models/                  ← OTP model
    └── src/                     ← React/TS redesign (not served)
```

### 13.2 v2 rebuild

```
docverify-v2/
├── apps/
│   └── web/                              # Next.js 15 app
│       ├── app/
│       │   ├── layout.tsx                # Root layout with providers
│       │   ├── page.tsx                  # Landing page
│       │   ├── globals.css
│       │   ├── (auth)/
│       │   │   ├── sign-in/page.tsx      # SIWE wallet sign-in
│       │   │   └── sign-up/page.tsx      # Create account + link wallet
│       │   ├── dashboard/
│       │   │   ├── layout.tsx
│       │   │   ├── page.tsx              # Overview stats
│       │   │   ├── verify/page.tsx       # Upload + verify document
│       │   │   ├── history/page.tsx
│       │   │   ├── profile/page.tsx
│       │   │   └── settings/page.tsx
│       │   ├── verify/[qrId]/
│       │   │   └── page.tsx              # Public QR verification (SSR)
│       │   ├── admin/
│       │   │   ├── layout.tsx
│       │   │   ├── page.tsx              # Analytics dashboard
│       │   │   ├── issuers/page.tsx
│       │   │   ├── documents/page.tsx
│       │   │   └── whitelist/page.tsx    # Authorized doc numbers
│       │   └── api/
│       │       ├── auth/[...nextauth]/route.ts
│       │       ├── trpc/[trpc]/route.ts
│       │       ├── verify/route.ts
│       │       ├── upload/route.ts
│       │       └── webhook/route.ts      # n8n receiver
│       ├── components/
│       │   ├── ui/                       # shadcn/ui
│       │   ├── layout/                   # navbar, sidebar, footer, mobile-nav
│       │   ├── wallet/                   # connect-button, wallet-provider, network-switcher
│       │   ├── verify/                   # upload-form, verification-result, qr-display, qr-scanner
│       │   └── shared/                   # file-dropzone, stats-card, loading-spinner, copy-button
│       ├── lib/
│       │   ├── wagmi-config.ts
│       │   ├── contract.ts               # ABI + deployed address
│       │   ├── pinata.ts
│       │   ├── ocr.ts                    # PaddleOCR client → Claude fallback
│       │   ├── redis.ts
│       │   ├── db.ts                     # Prisma singleton
│       │   ├── auth.ts                   # NextAuth + SIWE config
│       │   ├── trpc.ts
│       │   ├── queue.ts                  # BullMQ job queue
│       │   ├── ai.ts                     # Claude API (classification + forensics)
│       │   └── graph.ts                  # The Graph client
│       ├── server/
│       │   ├── routers/
│       │   │   ├── auth.ts
│       │   │   ├── verify.ts
│       │   │   ├── profile.ts
│       │   │   ├── admin.ts
│       │   │   └── index.ts              # Merged router
│       │   ├── middleware/
│       │   │   ├── auth.ts               # isAuthenticated, isAdmin
│       │   │   ├── rate-limit.ts
│       │   │   └── validate.ts           # Zod middleware
│       │   └── services/
│       │       ├── blockchain.ts         # registerDocument(), verifyDocument()
│       │       ├── security.ts           # 5-layer orchestrator (NEW)
│       │       ├── ai-forensics.ts       # Claude Vision forgery detection (NEW)
│       │       ├── ipfs.ts
│       │       ├── ocr.ts                # PaddleOCR → Claude fallback
│       │       ├── qr.ts
│       │       └── notification.ts       # n8n webhook trigger
│       ├── hooks/
│       │   ├── use-verify-document.ts
│       │   ├── use-check-verification.ts
│       │   ├── use-wallet-auth.ts        # SIWE hook
│       │   └── use-upload.ts
│       ├── schemas/
│       │   ├── verify.ts                 # Zod: docType, docNumber, file
│       │   ├── auth.ts
│       │   ├── profile.ts
│       │   └── admin.ts
│       ├── prisma/
│       │   └── schema.prisma
│       ├── .env.local
│       ├── next.config.ts
│       ├── tailwind.config.ts
│       ├── tsconfig.json
│       └── package.json
├── contracts/                            # Deployed via Remix IDE (browser)
│   ├── DocVerifyRegistry.sol
│   ├── abi.json
│   ├── deployed-addresses.json           # {"sepolia": "0x...", "mainnet": "0x..."}
│   └── README.md
├── ocr-service/                          # PaddleOCR + watermark + pHash (RTX 4060)
│   ├── main.py                           # FastAPI server
│   ├── requirements.txt
│   ├── Dockerfile
│   └── README.md
├── subgraph/                             # The Graph (Sepolia)
│   ├── schema.graphql
│   ├── subgraph.yaml
│   └── src/mapping.ts
├── docker-compose.yml                    # Local: MongoDB + Redis + n8n
├── docker-compose.prod.yml
├── docs/
│   ├── SETUP.md
│   ├── API.md
│   ├── ARCHITECTURE.md
│   └── SECURITY.md
├── .gitignore
├── .env.example
├── turbo.json
├── package.json
└── README.md
```

---

## 14. Environment Variables

### 14.1 Current build (`docV/.env`)

| Variable | Purpose |
|----------|---------|
| `MONGODB_URI` | MongoDB Atlas connection string |
| `PORT` | Server port (5000) |
| `SESSION_SECRET` | Express session secret |
| `WEB3_PROVIDER_URL` | Infura Sepolia RPC endpoint |
| `ACCOUNT_ADDRESS` | Server wallet (User Portal tx) |
| `PRIVATE_KEY` | Server wallet private key |
| `PINATA_API_KEY` / `PINATA_SECRET_API_KEY` | IPFS pinning |
| `GEMINI_API_KEY` | Google Gemini AI |
| `EMAIL_USER` / `EMAIL_PASS` | Gmail SMTP (OTP) |

> The deployed **contract address** lives in `frontend/contract.js`
> (`CONTRACT_ADDRESS`), not in `.env`, because the frontend calls the contract
> directly via the issuer's MetaMask.

### 14.2 v2 rebuild (`.env.local`)

```env
# === Database (local) ===
DATABASE_URL="mongodb://localhost:27017/docverify_v2"

# === Auth ===
NEXTAUTH_SECRET="generate-with: node -e \"console.log(require('crypto').randomBytes(32).toString('hex'))\""
NEXTAUTH_URL="http://localhost:3000"

# === Blockchain — Sepolia Testnet ===
NEXT_PUBLIC_SEPOLIA_RPC="https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY"
NEXT_PUBLIC_CONTRACT_ADDRESS="0x..."
DEPLOYER_PRIVATE_KEY="..."
NEXT_PUBLIC_CHAIN_ID="11155111"
NEXT_PUBLIC_BLOCK_EXPLORER="https://sepolia.etherscan.io"

# === IPFS ===
PINATA_API_KEY="..."
PINATA_SECRET_KEY="..."
NEXT_PUBLIC_IPFS_GATEWAY="https://gateway.pinata.cloud/ipfs/"

# === OCR ===
PADDLE_OCR_URL="http://localhost:8100/ocr"
ANTHROPIC_API_KEY="..."

# === Redis (local) ===
REDIS_URL="redis://localhost:6379"

# === WalletConnect ===
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID="..."

# === n8n ===
N8N_WEBHOOK_URL="http://localhost:5678/webhook/"

# === The Graph ===
SUBGRAPH_URL="https://api.studio.thegraph.com/query/YOUR_SUBGRAPH/docverify/v0.1"
```

---

## 15. Setup & Run

### 15.1 Current build

```bash
# 1. Install
cd docV
npm install

# 2. Configure
cp .env.example .env      # fill in your values

# 3. Deploy the contract (one time) via Remix → Sepolia
#    See contracts/README_REMIX.md, then paste the address into
#    frontend/contract.js (CONTRACT_ADDRESS)

# 4. Run
npm start                 # → http://localhost:5000
```

**Prerequisites for the Issuer Portal:** MetaMask on Sepolia + a little Sepolia
test ETH (to pay gas when publishing).

### 15.2 v2 rebuild — commands reference

```bash
# Start services
docker-compose up -d                              # MongoDB + Redis + n8n
cd ocr-service && uvicorn main:app --port 8100    # PaddleOCR (GPU)
cd apps/web && npm run dev                        # Next.js (localhost:3000)

# Database
npx prisma db push                                # Sync schema
npx prisma studio                                 # Visual browser

# Smart Contract
# → remix.ethereum.org (browser) → Deploy to Sepolia via MetaMask
# → Verify on sepolia.etherscan.io

# Testing
npm run test                                      # Vitest
npm run test:e2e                                  # Playwright
```

### 15.3 Docker Compose (local development, v2)

```yaml
version: "3.8"

services:
  mongo:
    image: mongo:7
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db
    restart: unless-stopped
    networks:
      - docverify

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    restart: unless-stopped
    networks:
      - docverify

  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=changeme
    volumes:
      - n8n_data:/home/node/.n8n
    restart: unless-stopped
    networks:
      - docverify

volumes:
  mongo_data:
  redis_data:
  n8n_data:

networks:
  docverify:
    driver: bridge
```

> Note: PaddleOCR runs directly on the machine (not Docker) because it needs
> direct NVIDIA GPU access. Next.js also runs directly for hot-reload during dev.

---

## 16. Build Order (v2 — 4 weeks, all local)

### Week 1 — Foundation
```bash
npx create-next-app@latest docverify-v2 --typescript --tailwind --app --src-dir
cd docverify-v2
npx shadcn@latest init
npm install wagmi viem @rainbow-me/rainbowkit @tanstack/react-query
npm install @trpc/server @trpc/client @trpc/react-query @trpc/next
npm install next-auth siwe ethers zod @prisma/client
npm install bullmq ioredis qrcode
npx prisma init
```
1. Set up Prisma schema → `npx prisma db push`
2. Configure wagmi + RainbowKit for Sepolia
3. Build landing page + SIWE auth flow
4. Set up tRPC router skeleton
5. Start Docker Compose (MongoDB + Redis + n8n)

### Week 2 — Smart Contract + OCR
**Smart Contract (Remix IDE):** open `remix.ethereum.org` → paste
`DocVerifyRegistry.sol` → install OpenZeppelin plugin → compile (0.8.20+) →
MetaMask → Sepolia → Deploy → copy ABI to `contracts/abi.json`, address to
`contracts/deployed-addresses.json` → verify on Etherscan.

**PaddleOCR (RTX 4060):** create `ocr-service/` →
`pip install paddlepaddle-gpu paddleocr fastapi uvicorn invisible-watermark imagehash python-multipart opencv-python-headless`
→ create `main.py` → `uvicorn main:app --port 8100` → test at `localhost:8100/docs`.

### Week 3 — Core Features + Security
1. Build upload form (drag-drop, file validation)
2. Wire OCR: Next.js → PaddleOCR FastAPI → extract text
3. Build the 5-layer security pipeline (SHA-256, watermark embed/verify, pHash compute/compare, AI forensics, blockchain read/write)
4. Build QR generation + SSR verification page
5. Set up BullMQ job queue for OCR
6. Wire n8n webhooks for notifications

### Week 4 — Admin + Polish
1. Build admin panel (issuer management, whitelist)
2. Add The Graph subgraph for Sepolia events
3. Test the complete flow end-to-end:
   - Register a document → all 5 layers create fingerprints
   - Verify with original file → passes
   - Verify with screenshot → rejected
   - Verify with photocopy → rejected
   - Revoke a document → verified as revoked
4. Fix bugs, clean up code
5. Document everything

---

## 17. Sepolia-Specific Notes

- **Chain ID:** `11155111`
- **Currency:** SepoliaETH (test, no value)
- **Block explorer:** `sepolia.etherscan.io`
- **RPC:** Alchemy (free: 300M compute units/mo) or Infura (free: 100K req/day)
- **Gas:** Same mechanics as mainnet, but free since it's test ETH
- **Faucets:** `sepoliafaucet.com`, `faucets.chain.link/sepolia`, `sepolia-faucet.pk910.de`
- **The Graph:** Sepolia supported via Subgraph Studio (`studio.thegraph.com`)
- **Production move:** redeploy the same contract to Ethereum mainnet or Polygon
  mainnet via Remix, then change chain ID + RPC URL in `.env.local` /
  `contract.js` + `WEB3_PROVIDER_URL`.

---

## 18. Design / UI System

- **User Portal:** blue (`brand`) theme, light surfaces, sidebar dashboard.
- **Issuer Portal:** premium **dark luxe** theme — deep emerald/charcoal
  background, **gold** accents, glassmorphism cards. Reusable classes in
  `style.css` (`.luxe-bg`, `.luxe-card`, `.btn-gold`, `.gold-text`, …).
- **Icons:** Heroicons-style inline SVG (no emoji as structural icons).
- **Accessibility:** focus rings, 4.5:1 contrast targets, reduced-motion
  support, keyboard-navigable controls.
- **[v2]** shadcn/ui component library on top of Tailwind for consistent primitives.

---

## 19. Known Limitations & Future Work

- In the **current build**, L2 (invisible watermark) and L3 (perceptual hash) are
  **design targets**, not yet implemented in the Node build; the **v2 rebuild**
  implements both in the PaddleOCR FastAPI service.
- The current build's AI layer uses **Gemini 1.5 Flash**; the v2 rebuild and the
  security-map PDF specify **Claude Vision** for forensics.
- Wallet-to-wallet asymmetric encryption is blocked by MetaMask API removals;
  passphrase-based AES is used instead.
- Currently on Sepolia testnet only — mainnet/Polygon requires redeploying the
  contract and updating `contract.js` + `WEB3_PROVIDER_URL`.
- The two smart-contract designs differ (issuer/receiver access model vs.
  AccessControl + fingerprint model); a production version should consolidate.

---

## 20. Claude Code Prompts (v2 build)

Give Claude Code these files: this guide + `DocVerifyRegistry.sol` + the architecture diagram.

**Prompt 1 (Week 1):**
> Follow the DocVerify architecture. Create a Next.js 15 project with TypeScript,
> Tailwind, shadcn/ui. Set up wagmi v2 + viem + RainbowKit for Ethereum Sepolia
> (chain ID 11155111). Configure Prisma with local MongoDB using the schema from
> the guide. Set up NextAuth with SIWE. Create the folder structure with
> app/(auth), app/dashboard, app/verify/[qrId], app/admin routes. Use Zod for all
> validation. Set up tRPC router with auth, verify, profile, admin routers.

**Prompt 2 (Week 2):**
> The smart contract is deployed on Sepolia at [PASTE ADDRESS]. Here is the ABI:
> [PASTE ABI]. Create lib/contract.ts with the ABI and address. Create wagmi hooks:
> useRegisterDocument, useCheckVerification. Create the PaddleOCR client in
> lib/ocr.ts that calls http://localhost:8100/ocr with fallback to Claude Vision
> API. Set up BullMQ + Redis for the OCR job queue.

**Prompt 3 (Week 3):**
> Build the 5-layer anti-copy security system. Create server/services/security.ts
> as the orchestrator that calls: SHA-256 hash, PaddleOCR FastAPI watermark/verify
> and phash/compare endpoints, and Claude Vision ai-forensics.ts. Build the
> complete verification flow: upload form → OCR → 5-layer check → IPFS upload →
> blockchain register → QR generation. Build the SSR verification page at
> /verify/[qrId].

**Prompt 4 (Week 4):**
> Build the admin panel at /admin with pages for issuer management, document
> whitelist, and analytics. Add n8n webhook triggers in notification.ts. Create
> docker-compose.yml for local MongoDB + Redis + n8n. Test the complete flow and
> fix any issues.

---

*Unified from ARCHITECTURE.md, DocVerify_v2_Complete_Guide.md, and
DocVerify_5Layer_Security_Map.pdf. For the live task log and checkpoints, see
`PROJECT_NOTES.md`.*
