# DocVerify v2 — Complete Build Guide

## Blockchain Document Verification with 5-Layer Anti-Copy Security

> **Network:** Ethereum Sepolia Testnet (Chain ID: 11155111)
> **Explorer:** sepolia.etherscan.io
> **Faucet:** sepoliafaucet.com (free test ETH)
> **Contract deployment:** Remix IDE (browser)
> **Run:** Everything local first on your RTX 4060 machine

---

## Tech Stack

| Layer | v1 (current) | v2 (rebuild) | Why |
|-------|-------------|-------------|-----|
| Frontend | Vanilla HTML + CDN Tailwind | Next.js 15 + TypeScript + Tailwind + shadcn/ui | SSR for QR pages, real routing, type safety |
| Wallet | Raw window.ethereum + web3.js | wagmi v2 + viem + RainbowKit | Type-safe, multi-wallet, tree-shakeable |
| Auth | Express session + bcrypt passwords | NextAuth + SIWE (Sign-In with Ethereum) | Zero passwords, wallet IS identity |
| API | Express.js monolith (629 lines) | Next.js API routes + tRPC | End-to-end type safety, co-located |
| Validation | None | Zod schemas (shared client + server) | Single source of truth |
| Database | MongoDB (Mongoose, no validation) | MongoDB + Prisma ORM | Type-safe queries, auto-complete |
| Cache/Queue | None (single Tesseract worker) | Local Redis + BullMQ | Job queue, rate limiting, sessions |
| OCR | Tesseract.js (broken, O/0 confusion) | PaddleOCR GPU (RTX 4060) + Claude Vision fallback | 97% accuracy, sub-1s, free locally |
| Anti-Copy | None | 5-layer security (SHA-256 + watermark + pHash + AI + blockchain) | Rejects screenshots, photocopies, phone photos |
| Blockchain | Sepolia, raw tx, no contract | Sepolia + Solidity smart contract (DocVerifyRegistry.sol) | On-chain queryability, events, access control |
| Contract tools | None | Remix IDE (browser) + OpenZeppelin + Etherscan | No local framework, deploy from browser |
| RPC | Infura | Alchemy or Infura (Sepolia endpoint) | Free tier, better dashboard |
| IPFS | Pinata | Pinata (keep) | Free tier works |
| Indexing | None | The Graph (Sepolia subgraph) | Query verified docs via GraphQL |
| Automation | None | n8n self-hosted + OpenClaw | Email alerts, WhatsApp bot |
| DevOps | None | Local Docker Compose → VPS later | Local first, cloud when stable |
| Testing | None | Vitest + Playwright | Unit + E2E tests |

---

## Project Structure

```
docverify-v2/
│
├── apps/
│   └── web/                              # Next.js 15 app
│       ├── app/
│       │   ├── layout.tsx                # Root layout with providers
│       │   ├── page.tsx                  # Landing page
│       │   ├── globals.css               # Tailwind base
│       │   │
│       │   ├── (auth)/
│       │   │   ├── sign-in/page.tsx      # SIWE wallet sign-in
│       │   │   └── sign-up/page.tsx      # Create account + link wallet
│       │   │
│       │   ├── dashboard/
│       │   │   ├── layout.tsx            # Dashboard shell
│       │   │   ├── page.tsx              # Overview stats
│       │   │   ├── verify/page.tsx       # Upload + verify document
│       │   │   ├── history/page.tsx      # Verification history
│       │   │   ├── profile/page.tsx      # Profile + wallet
│       │   │   └── settings/page.tsx     # Notification prefs
│       │   │
│       │   ├── verify/[qrId]/
│       │   │   └── page.tsx              # Public QR verification (SSR)
│       │   │
│       │   ├── admin/
│       │   │   ├── layout.tsx            # Admin shell
│       │   │   ├── page.tsx              # Analytics dashboard
│       │   │   ├── issuers/page.tsx      # Manage issuers
│       │   │   ├── documents/page.tsx    # Browse verified docs
│       │   │   └── whitelist/page.tsx    # Authorized doc numbers
│       │   │
│       │   └── api/
│       │       ├── auth/[...nextauth]/route.ts   # NextAuth + SIWE
│       │       ├── trpc/[trpc]/route.ts          # tRPC handler
│       │       ├── verify/route.ts               # Verification endpoint
│       │       ├── upload/route.ts               # IPFS upload
│       │       └── webhook/route.ts              # n8n receiver
│       │
│       ├── components/
│       │   ├── ui/                       # shadcn/ui (button, card, dialog, input, toast...)
│       │   ├── layout/                   # navbar, sidebar, footer, mobile-nav
│       │   ├── wallet/                   # connect-button, wallet-provider, network-switcher
│       │   ├── verify/                   # upload-form, verification-result, qr-display, qr-scanner
│       │   └── shared/                   # file-dropzone, stats-card, loading-spinner, copy-button
│       │
│       ├── lib/
│       │   ├── wagmi-config.ts           # Sepolia chain config + transports
│       │   ├── contract.ts               # ABI + deployed address
│       │   ├── pinata.ts                 # Pinata SDK wrapper
│       │   ├── ocr.ts                    # PaddleOCR client → Claude fallback
│       │   ├── redis.ts                  # Local Redis client
│       │   ├── db.ts                     # Prisma singleton
│       │   ├── auth.ts                   # NextAuth + SIWE config
│       │   ├── trpc.ts                   # tRPC router setup
│       │   ├── queue.ts                  # BullMQ job queue
│       │   ├── ai.ts                     # Claude API (classification + forensics)
│       │   └── graph.ts                  # The Graph client
│       │
│       ├── server/
│       │   ├── routers/
│       │   │   ├── auth.ts               # Auth procedures
│       │   │   ├── verify.ts             # Verification procedures
│       │   │   ├── profile.ts            # Profile procedures
│       │   │   ├── admin.ts              # Admin procedures
│       │   │   └── index.ts              # Merged router
│       │   │
│       │   ├── middleware/
│       │   │   ├── auth.ts               # isAuthenticated, isAdmin
│       │   │   ├── rate-limit.ts         # Per-endpoint limiting
│       │   │   └── validate.ts           # Zod middleware
│       │   │
│       │   └── services/
│       │       ├── blockchain.ts         # registerDocument(), verifyDocument()
│       │       ├── security.ts           # 5-layer orchestrator (NEW)
│       │       ├── ai-forensics.ts       # Claude Vision forgery detection (NEW)
│       │       ├── ipfs.ts               # uploadToIPFS(), getCID()
│       │       ├── ocr.ts                # PaddleOCR → Claude fallback
│       │       ├── qr.ts                 # generateQR(), parseQR()
│       │       └── notification.ts       # n8n webhook trigger
│       │
│       ├── hooks/
│       │   ├── use-verify-document.ts    # wagmi contract write
│       │   ├── use-check-verification.ts # wagmi contract read
│       │   ├── use-wallet-auth.ts        # SIWE hook
│       │   └── use-upload.ts             # Upload with progress
│       │
│       ├── schemas/
│       │   ├── verify.ts                 # Zod: docType, docNumber, file
│       │   ├── auth.ts                   # Zod: wallet, signature
│       │   ├── profile.ts               # Zod: fullName, phone, email
│       │   └── admin.ts                  # Zod: issuer, whitelist
│       │
│       ├── prisma/
│       │   └── schema.prisma
│       │
│       ├── .env.local
│       ├── next.config.ts
│       ├── tailwind.config.ts
│       ├── tsconfig.json
│       └── package.json
│
├── contracts/                            # Deployed via Remix IDE (browser)
│   ├── DocVerifyRegistry.sol
│   ├── abi.json                          # Copy from Remix after compile
│   ├── deployed-addresses.json           # {"sepolia": "0x...", "mainnet": "0x..."}
│   └── README.md
│
├── ocr-service/                          # PaddleOCR + watermark + pHash (RTX 4060)
│   ├── main.py                           # FastAPI server
│   ├── requirements.txt
│   ├── Dockerfile
│   └── README.md
│
├── subgraph/                             # The Graph (Sepolia)
│   ├── schema.graphql
│   ├── subgraph.yaml
│   └── src/
│       └── mapping.ts
│
├── docker-compose.yml                    # Local: MongoDB + Redis + n8n
├── docker-compose.prod.yml               # Production (later)
│
├── docs/
│   ├── SETUP.md
│   ├── API.md
│   ├── ARCHITECTURE.md
│   └── SECURITY.md
│
├── .gitignore
├── .env.example
├── turbo.json
├── package.json
└── README.md
```

---

## Environment Variables

```env
# .env.example — copy to .env.local, fill real values
# NEVER commit .env.local to git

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

## Database Schema (Prisma)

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

## Smart Contract — DocVerifyRegistry.sol

Deploy via Remix IDE (remix.ethereum.org) to Sepolia testnet.
Get free test ETH from sepoliafaucet.com.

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

1. Open remix.ethereum.org
2. Create file `DocVerifyRegistry.sol`, paste the code above
3. Go to Plugin Manager → install "OpenZeppelin" plugin
4. Compiler tab → select Solidity 0.8.20+ → Compile
5. Deploy tab → Environment = "Injected Provider - MetaMask"
6. Make sure MetaMask is on **Sepolia** (Chain ID 11155111)
7. Click Deploy → MetaMask confirms → contract deployed
8. Copy the contract address → save in `contracts/deployed-addresses.json`
9. Copy the ABI from Remix (Compilation Details → ABI) → save as `contracts/abi.json`
10. Go to sepolia.etherscan.io → find your contract → Verify & Publish → paste source code

### Sepolia faucets (free test ETH)

- sepoliafaucet.com (Alchemy — needs account)
- faucets.chain.link/sepolia (Chainlink)
- sepolia-faucet.pk910.de (PoW faucet, no account needed)

---

## 5-Layer Anti-Copy Security System

This is what makes DocVerify reject screenshots, photocopies, and phone photos. Only the original digital file passes.

### How it works

When an issuer registers a document, 3 fingerprints are created and stored on-chain:
1. SHA-256 hash of raw file bytes
2. Perceptual hash (pHash) of visual content
3. Invisible watermark embedded in the image

When someone uploads a document for verification, all 5 layers check it:

### Layer 1 — SHA-256 Exact File Hash

Computes SHA-256 of the raw file bytes. Checks blockchain for a match.
Screenshot = different bytes = different hash = instant reject.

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

### Layer 2 — Invisible Watermark (DWT-DCT Steganography)

Embeds hidden data (doc ID) into image pixels using frequency-domain encoding.
Survives JPEG compression. Destroyed by screenshots and photocopies.
Library: `pip install invisible-watermark`

```python
# ocr-service/main.py — add these endpoints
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

### Layer 3 — Perceptual Hash (pHash)

Creates a visual fingerprint independent of file format/resolution.
Two images that look the same have similar pHashes.
Catches slight crops, brightness adjustments, re-saves.
Library: `pip install imagehash`

```python
# ocr-service/main.py — add these endpoints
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

### Layer 4 — AI Forensics (Claude Vision)

Detects physical signs of copying: moiré patterns (screen), scan lines (photocopy),
perspective distortion (phone photo), screen reflections, color banding.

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

### Layer 5 — Blockchain Immutable Record (Sepolia)

All fingerprints stored permanently on Ethereum Sepolia via DocVerifyRegistry.sol:
- `bytes32 fileHash` — SHA-256
- `bytes32 pHash` — perceptual hash
- `bool watermarked` — whether watermark was embedded

Anyone can call `verifyDocument(hash)` for FREE to check all fingerprints.
Cannot be altered after registration.

### Attack Matrix

| Attack | L1 SHA-256 | L2 Watermark | L3 pHash | L4 AI | L5 Chain |
|--------|:----------:|:------------:|:--------:|:-----:|:--------:|
| Screenshot of screen | CATCHES | CATCHES | Maybe | CATCHES | Validates |
| Photocopy of paper | CATCHES | CATCHES | Maybe | CATCHES | Validates |
| Phone photo of paper | CATCHES | CATCHES | CATCHES | CATCHES | Validates |
| Re-saved JPEG | CATCHES | Passes | Maybe | Passes | Validates |
| Photoshop edit | CATCHES | CATCHES | CATCHES | CATCHES | Validates |
| Crop / brightness | CATCHES | CATCHES | CATCHES | CATCHES | Validates |
| **Original file (legit)** | **Passes** | **Passes** | **Passes** | **Passes** | **Passes** |

Only the original digital file passes all 5 layers.

### 5-Layer Verification Flow (step by step)

1. **User uploads document** → Zod validates file type (PDF/PNG/JPEG) and size (<10MB)
2. **SHA-256 hash** → compute hash of raw bytes → check blockchain → exact match = instant verified
3. **PaddleOCR** → extract document number via GPU → fallback to Claude Vision if down
4. **Database lookup** → check document number against AuthorizedDocument whitelist
5. **Watermark check** → send to /watermark/verify → intact = authentic, degraded = copy
6. **pHash comparison** → compute pHash → compare with on-chain pHash → Hamming distance
7. **AI forensics** → if watermark degraded OR pHash suspicious → Claude Vision analyzes for copy artifacts
8. **Final verdict** → all layers pass = verified, any critical fail = rejected with reason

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

---

## OCR Service — Complete FastAPI (ocr-service/main.py)

All endpoints running on your RTX 4060 at localhost:8100:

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

## wagmi Config (Sepolia)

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

### Contract interaction hooks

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

## Docker Compose (local development)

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

Note: PaddleOCR runs directly on your machine (not Docker) because it needs direct NVIDIA GPU access. Next.js also runs directly for hot-reload during development.

---

## Build Order (4 weeks, all local)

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

**Smart Contract (browser — Remix IDE):**
1. Open remix.ethereum.org
2. Paste DocVerifyRegistry.sol
3. Install OpenZeppelin plugin
4. Compile (Solidity 0.8.20+)
5. MetaMask → Sepolia → Deploy
6. Copy ABI → `contracts/abi.json`
7. Copy address → `contracts/deployed-addresses.json`
8. Verify on sepolia.etherscan.io

**PaddleOCR (your RTX 4060):**
1. Create ocr-service/ folder
2. Install: `pip install paddlepaddle-gpu paddleocr fastapi uvicorn invisible-watermark imagehash python-multipart opencv-python-headless`
3. Create main.py (full code above)
4. Run: `uvicorn main:app --port 8100`
5. Test: open http://localhost:8100/docs → upload test image

### Week 3 — Core Features + Security

1. Build upload form (drag-drop, file validation)
2. Wire OCR: Next.js → PaddleOCR FastAPI → extract text
3. Build 5-layer security pipeline:
   - SHA-256 hashing (server/services/security.ts)
   - Watermark embed at registration, verify at check
   - pHash compute and compare
   - AI forensics (server/services/ai-forensics.ts)
   - Blockchain read/write via wagmi
4. Build QR generation + SSR verification page
5. Set up BullMQ job queue for OCR
6. Wire n8n webhooks for notifications

### Week 4 — Admin + Polish

1. Build admin panel (issuer management, whitelist)
2. Add The Graph subgraph for Sepolia events
3. Test complete flow end-to-end:
   - Register a document → all 5 layers create fingerprints
   - Verify with original file → passes
   - Verify with screenshot → rejected
   - Verify with photocopy → rejected
   - Revoke a document → verified as revoked
4. Fix bugs, clean up code
5. Document everything

---

## Commands Reference

```bash
# Start services
docker-compose up -d                    # MongoDB + Redis + n8n
cd ocr-service && uvicorn main:app --port 8100   # PaddleOCR (GPU)
cd apps/web && npm run dev              # Next.js (localhost:3000)

# Database
npx prisma db push                      # Sync schema
npx prisma studio                       # Visual browser

# Smart Contract
# → remix.ethereum.org (browser)
# → Deploy to Sepolia via MetaMask
# → Verify on sepolia.etherscan.io

# Testing
npm run test                            # Vitest
npm run test:e2e                        # Playwright

# OCR service
cd ocr-service
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8100
# Test: http://localhost:8100/docs
```

---

## Sepolia-Specific Notes

- **Chain ID:** 11155111
- **Currency:** SepoliaETH (test, no value)
- **Block explorer:** sepolia.etherscan.io
- **RPC:** Use Alchemy (free: 300M compute units/mo) or Infura (free: 100K req/day)
- **Gas:** Same as Ethereum mainnet gas mechanics, but free since it's test ETH
- **Faucets:** sepoliafaucet.com, faucets.chain.link/sepolia
- **The Graph:** Sepolia is supported via Subgraph Studio (studio.thegraph.com)
- **When ready for production:** Redeploy same contract to Ethereum mainnet or Polygon mainnet via Remix. Change chain ID and RPC URL in .env.local. That's it.

---

## Claude Code Prompts

Give Claude Code these files: this .md guide + DocVerifyRegistry.sol + the architecture PNG.

**Prompt 1 (Week 1):**

> Follow the DocVerify_v2_Complete_Guide.md architecture. Create a Next.js 15 project with TypeScript, Tailwind, shadcn/ui. Set up wagmi v2 + viem + RainbowKit for Ethereum Sepolia (chain ID 11155111). Configure Prisma with local MongoDB using the schema from the guide. Set up NextAuth with SIWE. Create the folder structure from the guide with app/(auth), app/dashboard, app/verify/[qrId], app/admin routes. Use Zod for all validation. Set up tRPC router with auth, verify, profile, admin routers.

**Prompt 2 (Week 2):**

> The smart contract is deployed on Sepolia at address [PASTE ADDRESS]. Here is the ABI: [PASTE ABI]. Create lib/contract.ts with the ABI and address. Create wagmi hooks: useRegisterDocument, useCheckVerification. Create the PaddleOCR client in lib/ocr.ts that calls http://localhost:8100/ocr with fallback to Claude Vision API. Set up BullMQ + Redis for the OCR job queue.

**Prompt 3 (Week 3):**

> Build the 5-layer anti-copy security system from the guide. Create server/services/security.ts as the orchestrator that calls: SHA-256 hash, PaddleOCR FastAPI watermark/verify and phash/compare endpoints, and Claude Vision ai-forensics.ts. Build the complete verification flow: upload form → OCR → 5-layer check → IPFS upload → blockchain register → QR generation. Build the SSR verification page at /verify/[qrId].

**Prompt 4 (Week 4):**

> Build the admin panel at /admin with pages for issuer management, document whitelist, and analytics. Add n8n webhook triggers in notification.ts. Create docker-compose.yml for local MongoDB + Redis + n8n. Test the complete flow and fix any issues.
