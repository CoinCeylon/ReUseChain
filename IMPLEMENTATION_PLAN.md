# ReUseChain — Complete Software Implementation Plan

> **Tagline:** *Repair. Verify. Reuse. Trust.*  
> **Target Team:** 5 Undergraduate Computer Engineering Students  
> **Architecture Style:** Modular Monolith (React + TypeScript + FastAPI + PostgreSQL + EVM Testnet Anchoring)

---

## User Review Required

Before starting Day 1 implementation, the team should confirm these three decisions (recommended defaults are pre-selected in this plan):

1. **Testnet Selection:** We recommend **Polygon Amoy** (`chainId: 80002`) for fast ~2s block confirmations during live demos, with **Ethereum Sepolia** (`chainId: 11155111`) as a drop-in alternative if faucets are easier to access.
2. **Frontend Language:** We recommend **TypeScript** with Vite + React so the 5-person team catches API contract mismatches at compile time. (If any member is completely unfamiliar with TypeScript, `strict: false` in `tsconfig.json` keeps the learning curve minimal.)
3. **Role Model:** We recommend a single `role` column (`owner`, `repair_shop`, `admin`) where **every user automatically has device-owner capabilities** (registering personal devices, confirming repairs on their own devices, buying/selling), while `repair_shop` additionally unlocks repair submission and shop profile fields.

---

## Deliverable 1 — Project Overview and Refined Scope

### 1.1 Project Goal
Build a working, end-to-end **blockchain-backed digital passport platform** for electronic devices that records dual-verified repair histories, proves post-finalization record integrity via SHA-256 hashing and EVM testnet anchoring, and connects verified passports to a second-hand marketplace with ownership transfer.

### 1.2 Problem & Proposed Solution
- **Problem:** Second-hand electronics buyers cannot trust seller claims; repair histories are lost across paper receipts and private shop databases; sellers can hide major repairs or replaced parts.
- **Solution:** Every registered device gets a unique **Digital Passport** and **QR code**. Repair shops submit repair records, and **both the repair shop and the device owner must independently confirm** the record before it is finalized, hashed (SHA-256), and anchored on-chain. When the device is sold on the marketplace, ownership transfers cleanly while the immutable repair history stays attached to the device.

### 1.3 Core Value & Target Users
| User Role | Core Value |
|---|---|
| **Device Owner** | Maintains a portable, verifiable maintenance record; increases resale value and buyer trust. |
| **Repair Shop** | Builds verifiable credibility; avoids disputes via dual confirmation; streamlined digital records. |
| **Second-Hand Buyer** | Scans a QR code or opens a marketplace listing to inspect verified repair history before buying. |
| **Administrator (Optional/Light)** | Resolves escalated disputes or verifies repair shop accounts if needed. |

### 1.4 MVP Boundaries
**Included in MVP:**
- JWT authentication + RBAC (`owner`, `repair_shop`, `admin`).
- Universal electronic device registration using a flexible `JSONB` specifications field.
- Digital Device Passport (authenticated owner view + privacy-masked public view) with generated QR code.
- Dual-verification repair workflow (`pending_shop_confirmation` → `pending_owner_confirmation` → `verified` / `disputed` / `cancelled`) with immutable finalized records and linked correction records.
- Canonical JSON serialization + SHA-256 hashing + EVM testnet anchoring (with a modular abstraction layer and local integrity fallback).
- Second-hand marketplace (create listing from owned device, search/filter, view listing + linked passport, mark sold).
- Ownership transfer workflow (seller initiates → buyer accepts → owner updates, history preserved).

**Excluded from MVP (Do Not Build):**
- Payment gateways, escrow, or checkout flows (transactions happen off-platform; ReUseChain handles trust + ownership transfer).
- Shipping/logistics integrations.
- Email/SMS verification or OTPs (standard password registration is sufficient).
- User-managed crypto wallets (MetaMask signing for every user adds severe UX friction; the backend uses a custodial relayer/service wallet to anchor hashes).
- Native mobile apps (responsive web app works on mobile browsers for QR scanning).
- Automated AI diagnostics or OCR invoice parsing.

### 1.5 Technical Assumptions
- Development runs in **WSL 2 (Ubuntu)** on Windows 11 with VS Code Remote-WSL.
- A single PostgreSQL database and local filesystem (`./uploads/`) are used for development and live demonstration.
- Blockchain anchoring is asynchronous-friendly: a failed RPC call marks `blockchain_status = "failed"` and allows manual/automatic retry **without** invalidating the dual-verified repair record.

---

## Deliverable 2 — Feature Prioritization

| Feature | Priority | MVP / Optional | Complexity | Dependencies | Reason |
|---|---|---|---|---|---|
| User Auth & RBAC (JWT + bcrypt) | **P0** | MVP | Low | DB schema | Required for all protected actions and dual verification. |
| Universal Device Registration (`JSONB` specs) | **P0** | MVP | Low | Auth, DB | Foundation for passports, repairs, and marketplace. |
| Digital Device Passport (Owner & Public) | **P0** | MVP | Medium | Device Registration | Core product identity; masks sensitive serial/owner PII publicly. |
| Repair Submission & Dual Verification | **P0** | MVP | High | Auth, Devices | Core trust mechanism; proves both shop and owner agreed. |
| Repair State Machine & Immutability | **P0** | MVP | Medium | Repair Submission | Prevents silent edits; supports disputes & linked corrections. |
| Canonical JSON + SHA-256 Integrity Check | **P0** | MVP | Medium | Repair Finalization | Guarantees tamper detection even without live blockchain. |
| EVM Testnet Anchoring + Abstraction Layer | **P0** | MVP | Medium | SHA-256 Hashing | Core blockchain requirement; abstraction prevents blocking. |
| QR Code Generation (PNG/SVG) | **P0** | MVP | Low | Public Passport URL | Physical-to-digital bridge for second-hand buyers. |
| Basic Second-Hand Marketplace | **P0** | MVP | Medium | Devices, Public Passport | Demonstrates real-world utility of verified passports. |
| Ownership Transfer Workflow | **P0** | MVP | Medium | Marketplace, Devices | Preserves repair history across owners. |
| Repair Evidence / Photo Uploads (Local Disk) | **P1** | MVP (Demo) | Low | Repairs, Marketplace | Makes listings and repairs visually compelling in demo. |
| Dispute Escalation & Linked Correction Flow | **P1** | MVP (Demo) | Medium | Repair State Machine | Shows how mistakes are handled without mutating history. |
| Marketplace Search & Category Filters | **P1** | MVP (Demo) | Low | Marketplace | Essential for browsing during demo. |
| Shop Verification Badge / Admin Panel | **P2** | Optional | Low | Auth | Nice-to-have; can be seeded in DB for demo. |
| Email Notifications / In-App Alerts | **P2** | Optional | Medium | All workflows | Replace with simple dashboard "Pending Actions" badges. |

---

## Deliverable 3 — Recommended Technology Stack

| Layer | Technology | Purpose | Why Selected | Alternatives Considered | Complexity | Setup Requirements |
|---|---|---|---|---|---|---|
| **Frontend** | React 18 + Vite + TypeScript | SPA UI | Fast HMR, strong ecosystem, TS prevents API field typos across 5 devs. | Next.js (unnecessary SSR), Plain JS (more runtime bugs) | Low–Med | Node.js 20+, `npm` |
| **Styling** | Tailwind CSS + `lucide-react` | UI styling & icons | Rapid, consistent, modern SaaS look without writing custom CSS files. | Material UI (heavier, harder to customize quickly) | Low | `tailwindcss` npm pkg |
| **HTTP Client** | Axios + React Router v6 | API calls & routing | Interceptors make JWT token attachment & 401 handling trivial. | `fetch` (more boilerplate) | Low | `axios`, `react-router-dom` |
| **Backend** | Python 3.11+ + FastAPI | REST API | Auto-generated Swagger UI (`/docs`), fast dev speed, Pydantic validation. | Django (heavier), Express.js (less structured validation) | Low | Python `venv`, `pip` |
| **ORM & Migrations** | SQLAlchemy 2.0 + Alembic | DB access & schema versioning | Industry standard with FastAPI; clean schema migrations across team. | Raw SQL (error-prone), Tortoise ORM (smaller community) | Medium | `sqlalchemy`, `alembic`, `psycopg2-binary` |
| **Database** | PostgreSQL 15/16 | Relational + JSONB store | `JSONB` natively handles varying specs across laptops, phones, TVs, etc. | SQLite (weak concurrency/JSONB), MongoDB (weak relational integrity) | Low | `postgresql` in WSL2 |
| **Auth** | `PyJWT` + `passlib[bcrypt]` | Stateless auth & hashing | Simple, secure, zero external auth vendor lock-in. | Auth0 / Firebase (extra setup & network dependency) | Low | `pyjwt`, `passlib[bcrypt]` |
| **Blockchain** | `web3.py` + Solidity `0.8.20` | Testnet anchoring | Lightweight Python integration; 1 tiny contract deployed via Remix/Hardhat. | Hyperledger (way too complex), IPFS+NFTs (overkill) | Medium | `web3`, MetaMask/test wallet, Alchemy/Infura/public RPC |
| **QR Codes** | `qrcode[pil]` | QR image generation | Generates crisp PNG QR codes on backend in ~5 lines of Python. | Frontend-only QR (harder to download/embed consistently) | Low | `qrcode`, `pillow` |
| **File Storage** | Local `./uploads/` + `StaticFiles` | Device & repair photos | Zero cloud config, works offline in WSL2, easily swappable interface. | AWS S3 / Cloudinary (API keys & billing setup overhead) | Low | Local directory |

---

## Deliverable 4 — System Architecture

### 4.1 Architecture Overview
ReUseChain follows a **modular monolith** architecture:
- **React SPA** communicates exclusively with the FastAPI backend over REST/JSON (plus static image URLs).
- **FastAPI Backend** is split into clean domain routers and service layers (`auth`, `devices`, `repairs`, `integrity`, `blockchain`, `passports`, `marketplace`, `transfers`).
- **PostgreSQL** is the single source of truth for users, devices, repair records, transfers, and marketplace listings.
- **Blockchain Abstraction Layer** sits behind `BlockchainProvider`. When `BLOCKCHAIN_MODE=evm`, it submits the SHA-256 hash to a minimal Solidity registry contract on **Polygon Amoy**. When `BLOCKCHAIN_MODE=mock` (or if RPC fails), the system cleanly records `blockchain_status=failed` or runs in local fallback mode without losing the verified repair.

### 4.2 Mermaid Architecture Diagram

```mermaid
flowchart TD
    subgraph Client["Frontend (React + Vite + TypeScript)"]
        UI[Owner / Shop / Buyer UI]
        QRScan[Public Passport View]
    end

    subgraph API["Backend Modular Monolith (FastAPI)"]
        Auth["Auth & RBAC (JWT + bcrypt)"]
        DevSvc["Device & Passport Service"]
        RepSvc["Repair Workflow & State Machine"]
        MktSvc["Marketplace & Transfer Service"]
        HashSvc["Canonicalizer & SHA-256 Service"]
        QRSvc["QR Code Generator (qrcode)"]
        BCAttr["BlockchainProvider Abstraction"]
    end

    subgraph Storage["Local Persistence"]
        PG[("PostgreSQL 16 (Relational + JSONB)")]
        Files["Local File Storage (./uploads)"]
    end

    subgraph Chain["External Blockchain (Optional / Resilient)"]
        RPC["EVM Testnet RPC (Polygon Amoy)"]
        Contract["ReUseChainRegistry.sol"]
    end

    UI -->|REST JSON + Bearer JWT| Auth
    QRScan -->|Public GET| DevSvc
    Auth --> DevSvc
    Auth --> RepSvc
    Auth --> MktSvc
    RepSvc -->|On Dual Confirmation| HashSvc
    HashSvc -->|SHA-256 Digest| BCAttr
    DevSvc --> QRSvc
    DevSvc --> PG
    RepSvc --> PG
    MktSvc --> PG
    DevSvc --> Files
    RepSvc --> Files
    BCAttr -->|EVM Mode: sendRawTransaction| RPC
    RPC --> Contract
```

### 4.3 Security Boundaries & Trust Model
1. **Authentication Boundary:** All mutating endpoints require a valid JWT (`Authorization: Bearer <token>`). Role checks enforce that only `repair_shop` users can submit/confirm shop repairs, and only the `current_owner_id` of a device can confirm/dispute owner repairs, list devices, or initiate transfers.
2. **Privacy Boundary:** Public passport and marketplace endpoints **never** return owner email, phone, address, repair invoices, or full serial numbers. Serial numbers are masked (e.g., `SN-****892A`).
3. **Blockchain Key Boundary:** The testnet private key (`BLOCKCHAIN_PRIVATE_KEY`) lives only in backend `.env`—never in Git or the frontend.
4. **Trust Model Clarification (Important for Presentation):**
   - *Blockchain does NOT prove a repair physically occurred.*
   - **Dual verification** (Shop + Owner independent confirmations) establishes real-world agreement.
   - **SHA-256 + Blockchain anchoring** proves **post-finalization integrity** (that nobody altered the database record after both parties confirmed it).

---

## Deliverable 5 — Database Design

We use a lean **6-table PostgreSQL schema** to avoid unnecessary joins while keeping full relational integrity.

### 5.1 Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ DEVICES : owns
    USERS ||--o{ REPAIR_RECORDS : "submits (shop)"
    USERS ||--o{ MARKETPLACE_LISTINGS : sells
    USERS ||--o{ OWNERSHIP_TRANSFERS : "initiates / receives"
    DEVICES ||--o{ REPAIR_RECORDS : has
    DEVICES ||--o{ MARKETPLACE_LISTINGS : listed_in
    DEVICES ||--o{ OWNERSHIP_TRANSFERS : transferred_via
    REPAIR_RECORDS ||--o{ REPAIR_EVIDENCES : contains
    REPAIR_RECORDS ||--o| REPAIR_RECORDS : "corrects (parent_repair_id)"

    USERS {
        uuid id PK
        string email UK
        string password_hash
        string full_name
        string role "owner | repair_shop | admin"
        string shop_name "nullable"
        string shop_address "nullable"
        timestamp created_at
    }

    DEVICES {
        uuid id PK
        string passport_id UK "e.g. RUC-2026-8F3A1B"
        uuid current_owner_id FK
        string name
        string category "smartphone | laptop | tablet | ..."
        string brand
        string model
        string serial_number "masked in public views"
        date purchase_date
        string condition "mint | good | fair | needs_repair"
        jsonb specifications "flexible key-value specs"
        text description
        string image_url
        string qr_code_url
        timestamp created_at
    }

    REPAIR_RECORDS {
        uuid id PK
        uuid device_id FK
        uuid repair_shop_id FK
        uuid parent_repair_id FK "nullable, for corrections"
        date repair_date
        string repair_type
        text problem_reported
        text diagnosis
        text work_performed
        jsonb parts_replaced
        numeric repair_cost
        string warranty_info
        text notes
        string status "pending_shop | pending_owner | verified | disputed | cancelled"
        timestamp shop_confirmed_at
        timestamp owner_confirmed_at
        timestamp disputed_at
        uuid disputed_by FK
        text dispute_reason
        string record_hash "64-char SHA-256 hex"
        string blockchain_status "not_started | pending | anchored | failed"
        string blockchain_tx_hash
        bigint blockchain_block_number
        string blockchain_network
        timestamp anchored_at
        timestamp created_at
    }

    REPAIR_EVIDENCES {
        uuid id PK
        uuid repair_record_id FK
        string file_url
        string file_type "photo | invoice"
        uuid uploaded_by FK
        timestamp created_at
    }

    OWNERSHIP_TRANSFERS {
        uuid id PK
        uuid device_id FK
        uuid from_owner_id FK
        uuid to_owner_id FK
        uuid listing_id FK "nullable"
        string status "pending | accepted | cancelled | rejected"
        timestamp initiated_at
        timestamp completed_at
    }

    MARKETPLACE_LISTINGS {
        uuid id PK
        uuid device_id FK
        uuid seller_id FK
        string title
        text description
        numeric price
        string condition
        string status "active | sold | cancelled"
        jsonb image_urls
        timestamp created_at
        timestamp sold_at
    }
```

### 5.2 Key Schema & Privacy Notes
- **Universal Device Support:** `devices.specifications` is PostgreSQL `JSONB` (e.g., `{"ram": "16GB", "storage": "512GB SSD", "cpu": "i7-1260P"}` for laptops, or `{"screen_size": "55 inch", "panel": "OLED"}` for Smart TVs). No per-category tables needed.
- **Role Design:** `users.role` is `'owner'`, `'repair_shop'`, or `'admin'`. Every user can own devices; `'repair_shop'` additionally allows submitting repairs.
- **Immutability:** Once `repair_records.status == 'verified'`, the backend rejects `PUT`/`PATCH`/`DELETE` on core repair fields. Corrections create a new `repair_records` row referencing `parent_repair_id`.
- **Sensitive Data:** `devices.serial_number` is never included in the canonical hash payload or public passport response (only masked last 4 chars). `repair_evidences` with `file_type = 'invoice'` are hidden from public passport views.

---

## Deliverable 6 — API Contract (MVP)

Base URL: `/api/v1`

### 6.1 Endpoint Inventory

| Module | Method | Path | Purpose | Role |
|---|---|---|---|---|
| **Auth** | `POST` | `/auth/register` | Register new user (`owner` or `repair_shop`) | Public |
| | `POST` | `/auth/login` | Authenticate & return JWT | Public |
| | `GET` | `/auth/me` | Get current user profile | Authenticated |
| **Devices** | `POST` | `/devices` | Register a new device + generate passport & QR | Authenticated |
| | `GET` | `/devices/my` | List devices owned by current user | Authenticated |
| | `GET` | `/devices/{device_id}` | Get full device details (owner view) | Owner / Shop (with repair) |
| | `POST` | `/devices/{device_id}/image` | Upload device photo | Owner |
| **Passports** | `GET` | `/passports/{passport_id}` | Public privacy-masked device passport | Public |
| | `GET` | `/passports/{passport_id}/qr` | Serve/download QR code PNG | Public |
| **Repairs** | `POST` | `/repairs` | Submit a new repair record (draft/pending_shop) | `repair_shop` |
| | `GET` | `/repairs/my-shop` | List repairs submitted by current shop | `repair_shop` |
| | `GET` | `/repairs/pending-owner` | List repairs awaiting current owner confirmation | Authenticated |
| | `GET` | `/repairs/{repair_id}` | Get repair details | Involved Owner / Shop |
| | `POST` | `/repairs/{repair_id}/evidence` | Upload repair photo or invoice | Involved Shop / Owner |
| **Verification** | `POST` | `/repairs/{repair_id}/shop-confirm` | Shop confirms submitted details | Submitting `repair_shop` |
| | `POST` | `/repairs/{repair_id}/owner-confirm` | Owner confirms → triggers Finalize + Hash + Anchor | Device Owner |
| | `POST` | `/repairs/{repair_id}/dispute` | Owner (or shop) disputes repair with reason | Involved Owner / Shop |
| | `POST` | `/repairs/{repair_id}/cancel` | Cancel unverified repair | Submitting `repair_shop` |
| **Blockchain** | `GET` | `/blockchain/verify/{repair_id}` | Recompute hash, compare DB & on-chain anchor | Public / Authenticated |
| | `POST` | `/blockchain/retry/{repair_id}` | Retry anchoring if `blockchain_status == 'failed'` | Involved Owner / Shop / Admin |
| **Marketplace** | `POST` | `/marketplace/listings` | List an owned device for sale | Device Owner |
| | `GET` | `/marketplace/listings` | Browse/search/filter active listings | Public |
| | `GET` | `/marketplace/listings/{listing_id}` | View listing details + passport summary | Public |
| | `PATCH` | `/marketplace/listings/{listing_id}/mark-sold` | Mark listing as sold | Seller |
| **Transfers** | `POST` | `/transfers` | Initiate ownership transfer to buyer email | Device Owner |
| | `GET` | `/transfers/my` | List incoming & outgoing transfers | Authenticated |
| | `POST` | `/transfers/{transfer_id}/accept` | Buyer accepts transfer → updates `current_owner_id` | Target Buyer |
| | `POST` | `/transfers/{transfer_id}/cancel` | Seller cancels pending transfer | Initiating Seller |

### 6.2 Sample Request & Response JSON (Critical Endpoints)

#### 1. Register a Device (`POST /api/v1/devices`)
**Request:**
```json
{
  "name": "Dell XPS 13 (2022)",
  "category": "laptop",
  "brand": "Dell",
  "model": "XPS 13 9315",
  "serial_number": "DL9315X88421",
  "purchase_date": "2023-01-15",
  "condition": "good",
  "specifications": {
    "cpu": "Intel Core i7-1250U",
    "ram": "16GB LPDDR5",
    "storage": "512GB NVMe SSD"
  },
  "description": "Personal work laptop, minor lid scratch."
}
```
**Response (`201 Created`):**
```json
{
  "id": "b7a1e234-11ab-4c5d-9e12-001122334455",
  "passport_id": "RUC-2026-9A4F2C",
  "name": "Dell XPS 13 (2022)",
  "category": "laptop",
  "brand": "Dell",
  "model": "XPS 13 9315",
  "serial_number_masked": "****8421",
  "condition": "good",
  "specifications": { "cpu": "Intel Core i7-1250U", "ram": "16GB LPDDR5", "storage": "512GB NVMe SSD" },
  "qr_code_url": "/api/v1/passports/RUC-2026-9A4F2C/qr",
  "created_at": "2026-12-02T14:00:00Z"
}
```

#### 2. Submit a Repair (`POST /api/v1/repairs`)
**Request:**
```json
{
  "passport_id": "RUC-2026-9A4F2C",
  "repair_date": "2026-12-02",
  "repair_type": "hardware_replacement",
  "problem_reported": "Battery draining within 45 minutes.",
  "diagnosis": "Degraded 3-cell Li-ion battery (health 41%).",
  "work_performed": "Replaced OEM 51Wh battery and calibrated power IC.",
  "parts_replaced": ["OEM Dell 51Wh Battery (P/N 0V91R)"],
  "repair_cost": 125.00,
  "warranty_info": "6 months parts & labor",
  "notes": "Thermal paste also inspected; normal."
}
```
**Response (`201 Created`):**
```json
{
  "id": "c9f01122-3344-5566-7788-99aabbccdd00",
  "device_id": "b7a1e234-11ab-4c5d-9e12-001122334455",
  "status": "pending_shop_confirmation",
  "blockchain_status": "not_started",
  "created_at": "2026-12-02T14:15:00Z"
}
```

#### 3. Shop Confirmation (`POST /api/v1/repairs/{repair_id}/shop-confirm`)
**Response (`200 OK`):**
```json
{
  "id": "c9f01122-3344-5566-7788-99aabbccdd00",
  "status": "pending_owner_confirmation",
  "shop_confirmed_at": "2026-12-02T14:16:00Z"
}
```

#### 4. Owner Confirmation & Automatic Finalization (`POST /api/v1/repairs/{repair_id}/owner-confirm`)
*Note: Owner confirmation completes dual verification, immediately finalizes the record, computes the SHA-256 hash, and attempts blockchain anchoring.*
**Response (`200 OK`):**
```json
{
  "id": "c9f01122-3344-5566-7788-99aabbccdd00",
  "status": "verified",
  "shop_confirmed_at": "2026-12-02T14:16:00Z",
  "owner_confirmed_at": "2026-12-02T14:18:00Z",
  "record_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "blockchain_status": "anchored",
  "blockchain_tx_hash": "0x7f9fade1c0d57a7af66ab4ead79fade1c0d57a7af66ab4ead7c2c2eb7b11a913",
  "blockchain_block_number": 18492011,
  "blockchain_network": "polygon-amoy",
  "anchored_at": "2026-12-02T14:18:04Z"
}
```

#### 5. Disputing a Repair (`POST /api/v1/repairs/{repair_id}/dispute`)
**Request:**
```json
{
  "reason": "Invoice shows aftermarket battery instead of OEM part."
}
```
**Response (`200 OK`):**
```json
{
  "id": "c9f01122-3344-5566-7788-99aabbccdd00",
  "status": "disputed",
  "disputed_at": "2026-12-02T14:19:00Z",
  "dispute_reason": "Invoice shows aftermarket battery instead of OEM part."
}
```

#### 6. Verifying a Repair Hash (`GET /api/v1/blockchain/verify/{repair_id}`)
**Response (`200 OK`):**
```json
{
  "repair_id": "c9f01122-3344-5566-7788-99aabbccdd00",
  "stored_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "recomputed_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "database_integrity_valid": true,
  "blockchain_status": "anchored",
  "on_chain_match": true,
  "blockchain_tx_hash": "0x7f9fade1c0d57a7af66ab4ead79fade1c0d57a7af66ab4ead7c2c2eb7b11a913",
  "verified_at": "2026-12-02T14:25:00Z"
}
```

#### 7. Creating a Marketplace Listing (`POST /api/v1/marketplace/listings`)
**Request:**
```json
{
  "device_id": "b7a1e234-11ab-4c5d-9e12-001122334455",
  "title": "Dell XPS 13 9315 — Fresh OEM Battery (Verified Passport)",
  "description": "16GB/512GB, battery just replaced at certified shop with blockchain-verified passport.",
  "price": 680.00,
  "condition": "good"
}
```
**Response (`201 Created`):**
```json
{
  "id": "d1122334-5566-7788-99aa-bbccddeeff11",
  "device_id": "b7a1e234-11ab-4c5d-9e12-001122334455",
  "passport_id": "RUC-2026-9A4F2C",
  "status": "active",
  "price": 680.00,
  "created_at": "2026-12-02T15:00:00Z"
}
```

#### 8. Ownership Transfer (`POST /api/v1/transfers` & `POST /api/v1/transfers/{transfer_id}/accept`)
**Initiate Request (`POST /api/v1/transfers`):**
```json
{
  "device_id": "b7a1e234-11ab-4c5d-9e12-001122334455",
  "buyer_email": "buyer@example.com",
  "listing_id": "d1122334-5566-7788-99aa-bbccddeeff11"
}
```
**Accept Response (`POST /api/v1/transfers/{transfer_id}/accept` — `200 OK`):**
```json
{
  "transfer_id": "e5566778-99aa-bbcc-ddee-ff0011223344",
  "device_id": "b7a1e234-11ab-4c5d-9e12-001122334455",
  "status": "accepted",
  "new_owner_id": "a0011223-4455-6677-8899-aabbccddeeff",
  "completed_at": "2026-12-02T15:10:00Z"
}
```

---

## Deliverable 7 — Repair Workflow & State Machine

### 7.1 Repair Verification States
1. **`pending_shop_confirmation`**: Repair shop submitted the record; shop can still edit or cancel it, and must click "Confirm Details".
2. **`pending_owner_confirmation`**: Shop confirmed; record is locked from shop edits. Device owner must review and either **Confirm** or **Dispute**.
3. **`verified`**: Both parties confirmed. Record is **permanently immutable**. Canonical JSON is hashed with SHA-256 and sent to blockchain anchoring.
4. **`disputed`**: Owner rejected/disputed the record with a reason. Does **not** appear as verified on the passport. The shop can submit a **new** corrected repair record linked via `parent_repair_id`.
5. **`cancelled`**: Cancelled by the submitting shop before owner confirmation (e.g., submitted for wrong device).

### 7.2 Separate Blockchain Anchoring States
Stored independently in `blockchain_status`:
- `not_started` → `pending` → `anchored` OR `failed`.
- **Crucial Rule:** If `blockchain_status == 'failed'`, `status` **remains `'verified'`**. A retry button allows anchoring later without losing dual-verification proof.

### 7.3 State Diagram

```mermaid
stateDiagram-v2
    [*] --> pending_shop_confirmation : Shop submits repair
    pending_shop_confirmation --> pending_owner_confirmation : Shop confirms
    pending_shop_confirmation --> cancelled : Shop cancels
    pending_owner_confirmation --> verified : Owner confirms (Finalized + SHA-256)
    pending_owner_confirmation --> disputed : Owner rejects/disputes
    pending_owner_confirmation --> cancelled : Shop cancels (if owner hasn't acted)
    disputed --> pending_shop_confirmation : Shop creates NEW linked record (parent_repair_id)

    state verified {
        [*] --> bc_pending : Trigger anchoring
        bc_pending --> bc_anchored : Tx confirmed
        bc_pending --> bc_failed : RPC/Gas error
        bc_failed --> bc_pending : Manual/Auto retry
    }
```

---

## Deliverable 8 — Blockchain Implementation Plan

### 8.1 Network Comparison & Recommendation
| Option | Block Time | Faucet / Gas | Setup Difficulty | Recommendation |
|---|---|---|---|---|
| **Polygon Amoy (`80002`)** | ~2 seconds | Free test POL | Low (MetaMask + Alchemy/public RPC) | **Recommended** (fast live demo) |
| **Ethereum Sepolia (`11155111`)** | ~12 seconds | Free Sepolia ETH | Low | **Good Backup** (same Solidity code) |
| **Local Hardhat Node** | Instant | Unlimited fake ETH | Low | **Dev / Offline Fallback** |

### 8.2 Minimal Smart Contract (`ReUseChainRegistry.sol`)
Deploy once using **Remix IDE** (zero local Solidity toolchain headache) or Hardhat:
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract ReUseChainRegistry {
    struct Anchor {
        bytes32 recordHash;
        uint256 timestamp;
        address submitter;
        bool exists;
    }

    mapping(bytes32 => Anchor) public anchors;

    event RepairAnchored(bytes32 indexed recordHash, string repairId, uint256 timestamp);

    function anchorRepair(bytes32 _recordHash, string calldata _repairId) external {
        require(!anchors[_recordHash].exists, "Hash already anchored");
        anchors[_recordHash] = Anchor({
            recordHash: _recordHash,
            timestamp: block.timestamp,
            submitter: msg.sender,
            exists: true
        });
        emit RepairAnchored(_recordHash, _repairId, block.timestamp);
    }

    function verifyRepair(bytes32 _recordHash) external view returns (bool exists, uint256 timestamp, address submitter) {
        Anchor memory a = anchors[_recordHash];
        return (a.exists, a.timestamp, a.submitter);
    }
}
```

### 8.3 Off-Chain vs On-Chain Data
- **On-Chain:** Only `bytes32 recordHash` (SHA-256 digest), `repairId` (UUID string in event), `block.timestamp`, and `submitter` (backend relayer address).
- **Off-Chain (PostgreSQL):** All repair descriptions, costs, parts, user IDs, serial numbers, photos, and invoices. **Zero PII or serial numbers ever touch the blockchain.**

### 8.4 Canonicalization & SHA-256 Hashing
To guarantee deterministic hashing across time, construct a Python dictionary with **exact fixed fields**, sort keys alphabetically, serialize with no extra whitespace (`separators=(",", ":")`), and UTF-8 encode:
```python
canonical_payload = {
    "device_id": str(repair.device_id),
    "diagnosis": repair.diagnosis.strip(),
    "owner_confirmed_at": repair.owner_confirmed_at.astimezone(timezone.utc).isoformat(),
    "parts_replaced": sorted([p.strip() for p in (repair.parts_replaced or [])]),
    "problem_reported": repair.problem_reported.strip(),
    "repair_cost": f"{repair.repair_cost:.2f}" if repair.repair_cost is not None else "0.00",
    "repair_date": repair.repair_date.isoformat(),
    "repair_id": str(repair.id),
    "repair_shop_id": str(repair.repair_shop_id),
    "repair_type": repair.repair_type,
    "shop_confirmed_at": repair.shop_confirmed_at.astimezone(timezone.utc).isoformat(),
    "warranty_info": (repair.warranty_info or "").strip(),
    "work_performed": repair.work_performed.strip(),
}
canonical_json = json.dumps(canonical_payload, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
record_hash = hashlib.sha256(canonical_json.encode("utf-8")).hexdigest()
```
**Tamper Detection:** On `GET /blockchain/verify/{repair_id}`, the backend recomputes `record_hash` from the current DB row. If anyone modified the DB directly (e.g., changed `repair_cost` or `parts_replaced`), `recomputed_hash != stored_hash` AND `recomputed_hash` will not exist in the smart contract (`on_chain_match = false`).

### 8.5 Abstraction Layer & Fallback Strategy
Define a Python `BlockchainProvider` protocol with two implementations:
1. `EvmAnchorProvider`: Uses `web3.py` to call `anchorRepair(bytes32, string)` and `verifyRepair(bytes32)`.
2. `LocalIntegrityFallbackProvider` (Mock/Fallback): Activated when `BLOCKCHAIN_MODE=fallback` or RPC is unreachable. It **clearly labels** the UI badge as `"Integrity Mode: Local SHA-256 Verified (On-Chain Anchoring Pending/Offline)"` and **never** fabricates a fake PolygonScan transaction hash.

---

## Deliverable 9 — Frontend Page Plan

### 9.1 Design System
- **Theme:** Clean "Circular Tech" SaaS aesthetic—Light mode default with crisp white cards (`bg-white border border-slate-200 rounded-xl shadow-sm`).
- **Colors:** Primary Emerald (`#059669`), Secondary Slate (`#0F172A`), Verified Badge (Emerald), Pending Badge (Amber), Disputed/Tampered Badge (Rose), Blockchain Badge (Indigo/Violet).
- **Typography:** `Inter` for UI, `JetBrains Mono` for `passport_id`, `record_hash`, and `tx_hash`.

### 9.2 Page-by-Page Breakdown

| Page & Route | Role | Key UI Components | Primary API Endpoints | Actions |
|---|---|---|---|---|
| **Landing** (`/`) | Public | Hero, How Dual-Verification Works, Sample Passport CTA, Marketplace Preview | `GET /marketplace/listings?limit=3` | Navigate to Register, Login, Marketplace |
| **Login / Register** (`/login`, `/register`) | Public | Email/password form, Role selector (`Device Owner` / `Repair Shop` + shop fields) | `POST /auth/login`, `POST /auth/register` | Authenticate & store JWT |
| **Owner Dashboard** (`/dashboard`) | Owner | Summary stats, Pending Owner Confirmations alert card, Recent Devices, Incoming Transfers | `GET /devices/my`, `GET /repairs/pending-owner`, `GET /transfers/my` | Jump to confirm repair, register device, accept transfer |
| **Register Device** (`/devices/new`) | Owner | Category dropdown, dynamic `JSONB` spec key-value builder, photo upload | `POST /devices`, `POST /devices/{id}/image` | Create device & redirect to Passport |
| **My Devices** (`/devices`) | Owner | Device cards with condition badge, passport ID, quick QR modal | `GET /devices/my` | Open Passport, List on Marketplace, Transfer |
| **Device Passport** (`/passports/:passportId`) | Public & Owner | Header (photo, masked SN, owner badge), QR Code card + download, Chronological Repair Timeline, Integrity Verify button, Ownership History | `GET /passports/{id}`, `GET /blockchain/verify/{repairId}` | Scan/Download QR, Verify Hash On-Chain |
| **Repair Shop Dashboard** (`/shop`) | `repair_shop` | Shop stats, Submitted Repairs table (filter by status), Quick "Submit Repair" button | `GET /repairs/my-shop` | Confirm draft, view disputed repairs, submit correction |
| **Submit Repair** (`/shop/repairs/new`) | `repair_shop` | Passport ID lookup, repair form, parts list builder, evidence upload | `GET /passports/{id}`, `POST /repairs`, `POST /repairs/{id}/evidence` | Submit & optionally immediately Shop-Confirm |
| **Repair Verification** (`/repairs/:id/verify`) | Owner / Shop | Side-by-side repair details, evidence viewer, Confirm / Dispute modal | `GET /repairs/{id}`, `POST .../owner-confirm`, `POST .../dispute` | Confirm, Dispute with reason, Retry Blockchain |
| **Marketplace** (`/marketplace`) | Public | Search bar, category & condition filters, listing grid with "Verified Repairs" count badge | `GET /marketplace/listings` | Filter, open listing details |
| **Listing Details** (`/marketplace/:id`) | Public | Photo gallery, price, seller note, **Embedded Passport Trust Summary** + link to full Public Passport | `GET /marketplace/listings/{id}` | Inspect Passport, Mark Sold (if seller) |
| **Ownership Transfer** (`/transfers`) | Owner / Buyer | Initiate transfer form (select device + buyer email), Incoming/Outgoing transfer cards | `POST /transfers`, `GET /transfers/my`, `POST /transfers/{id}/accept` | Initiate, Accept, Cancel transfer |

---

## Deliverable 10 — Team Division (5 Members)

| Member | Primary Role | Owned Modules / Directories | Key Coding Tasks | Dependencies | Testing Duties |
|---|---|---|---|---|---|
| **Member 1** | **Team Lead, Integration & Ownership** | `backend/app/routers/transfers.py`, `passports.py`, `frontend/src/pages/TransfersPage.tsx`, `docs/API_CONTRACT.md` | Repo & GitHub setup; API contract freeze; Public Passport aggregation; Ownership Transfer workflow; PR reviews & final integration | Coordinates with M3 (DB) & M2 (UI) | E2E integration tests, ownership transfer & privacy masking tests |
| **Member 2** | **Frontend Lead** | `frontend/src/components/`, `frontend/src/pages/*`, `frontend/src/api/client.ts` | Vite+React+TS+Tailwind setup; Auth UI; Dashboards; Device Registration & Passport UI; Marketplace & Repair UI; Mock API layer | Uses M1's API contract; integrates with M3/M4/M5 endpoints | UI responsiveness, role-based route guards, demo flow walkthrough |
| **Member 3** | **Backend & Database** | `backend/app/models/`, `alembic/`, `routers/auth.py`, `devices.py`, `marketplace.py`, `core/security.py` | FastAPI skeleton; PostgreSQL + SQLAlchemy models; Alembic migrations; JWT Auth & RBAC; Device CRUD + Image upload; Marketplace APIs | Unblocks everyone on Day 1–2 | Auth tests, RBAC negative tests, Device & Marketplace API tests |
| **Member 4** | **Repair Workflow & Business Logic** | `backend/app/routers/repairs.py`, `services/repair_service.py`, `tests/test_repairs.py` | Repair submission; Shop & Owner confirmation endpoints; State machine enforcement; Immutability guards; Dispute & linked correction logic | Depends on M3's DB models; calls M5's hash/anchor service on finalization | Comprehensive unit & integration tests for all repair state transitions |
| **Member 5** | **Blockchain, Hashing & QR** | `backend/app/services/hashing.py`, `blockchain.py`, `qr_service.py`, `contracts/ReUseChainRegistry.sol` | Canonical JSON + SHA-256; Solidity contract + testnet deployment; `BlockchainProvider` abstraction + fallback; `verify` endpoint; QR PNG generator | Independent prototype on Day 1–2; plugs into M4's finalization hook on Day 4 | Hashing determinism tests, tamper detection tests, testnet & fallback tests |

---

## Deliverable 11 — Task Breakdown and Sprint Plan

### 11.1 Granular Task Breakdown (Key Tasks)

| ID | Task Name | Member | Priority | Dependencies | Acceptance Criteria |
|---|---|---|---|---|---|
| **T1.1** | Init monorepo, `.gitignore`, `docs/API_CONTRACT.md` | M1 | P0 | None | Repo pushed; `main` & `dev` branches live; API JSON shapes frozen. |
| **T1.2** | Init FastAPI, PostgreSQL, SQLAlchemy models & Alembic | M3 | P0 | T1.1 | `alembic upgrade head` creates all 6 tables cleanly; `/health` returns 200. |
| **T1.3** | Init React + Vite + TS + Tailwind + Mock API client | M2 | P0 | T1.1 | App runs on `:5173` with working nav shell and mock login. |
| **T1.4** | Build standalone SHA-256 canonicalizer & Solidity contract | M5 | P0 | None | Contract deployed to Polygon Amoy; Python script hashes & anchors sample JSON. |
| **T2.1** | Implement JWT Auth (`/register`, `/login`, `/me`) & RBAC | M3 | P0 | T1.2 | Users register/login; protected routes reject missing/invalid roles with 401/403. |
| **T2.2** | Implement Device Registration API + QR PNG generation | M3, M5 | P0 | T2.1 | `POST /devices` creates `passport_id` & `GET /passports/{id}/qr` returns PNG. |
| **T2.3** | Build Auth, Dashboard & Device Registration UI | M2 | P0 | T1.3, T2.1 | User can register, login, add a device with dynamic specs, and see it in My Devices. |
| **T3.1** | Implement Repair State Machine (`repairs.py` + `repair_service.py`) | M4 | P0 | T2.2 | Shop submits → confirms → Owner confirms → status becomes `verified`; edits blocked. |
| **T3.2** | Implement Dispute, Cancel & Linked Correction (`parent_repair_id`) | M4 | P1 | T3.1 | Owner disputes with reason; shop creates linked replacement record. |
| **T3.3** | Build Shop Dashboard, Submit Repair & Owner Verify UI | M2 | P0 | T2.3, T3.1 | Full dual-verification flow clickable in browser across two accounts. |
| **T4.1** | Integrate Hashing & Blockchain Anchoring into Finalization | M5, M4 | P0 | T1.4, T3.1 | Owner confirm auto-computes `record_hash` and updates `blockchain_tx_hash` (or `failed`). |
| **T4.2** | Build Public Passport View + Integrity Verification UI | M1, M2 | P0 | T2.2, T4.1 | Public URL shows masked SN, timeline, QR, and green "On-Chain Verified" badge. |
| **T5.1** | Implement Marketplace APIs & UI | M3, M2 | P0 | T2.2 | Owner lists device; public searches/filters and opens listing + linked passport. |
| **T5.2** | Implement Ownership Transfer APIs & UI | M1, M2 | P0 | T5.1 | Seller initiates transfer → Buyer accepts → owner changes, repair history intact. |
| **T6.1** | Full Integration, Seed Script & Negative Security Testing | All | P0 | T4.2, T5.2 | All P0 tests pass; demo seed script resets DB cleanly in <5 seconds. |

### 11.2 7-Day Intensive Sprint Plan (Recommended)

| Day | Goals | Parallel Work | EOD Integration Checkpoint |
|---|---|---|---|
| **Day 1** | Foundation & Contracts | **M1:** Repo + API contract freeze. **M3:** FastAPI + PostgreSQL + 6 tables. **M2:** Vite + Tailwind + Router + Mock API. **M4:** Repair state machine spec + pytest setup. **M5:** Canonical JSON + SHA-256 prototype + Remix contract deploy. | `dev` branch builds both FE & BE; DB tables created; contract address shared. |
| **Day 2** | Auth & Devices | **M3:** Auth + Device APIs. **M5:** QR service. **M2:** Login/Register + Device Registration UI. **M4:** Repair models/schemas + unit test scaffolding. **M1:** Public Passport API (`passports.py`). | User can register, login, register a laptop, and view its QR code via real API. |
| **Day 3** | Repair Workflow Core | **M4:** Submit, Shop Confirm, Owner Confirm, Dispute, Cancel APIs. **M2:** Shop Dashboard + Submit Repair + Owner Verify UI. **M5:** `BlockchainProvider` + `verify` endpoint. **M1:** Integration testing & Passport UI wiring. | **Milestone 1:** End-to-end dual verification works (without blockchain yet). |
| **Day 4** | Integrity & Blockchain | **M4 + M5:** Hook SHA-256 + `EvmAnchorProvider` into `owner-confirm`. **M2:** Verification modal + Tamper/Blockchain status badges. **M3:** Marketplace APIs. **M1:** Ownership Transfer APIs. | **Milestone 2:** Verified repair is hashed, anchored to testnet, and verified in UI. |
| **Day 5** | Marketplace & Transfer | **M2:** Marketplace browse/detail + Transfer UI. **M3:** File upload polish (`uploads/`). **M1:** End-to-end listing → passport → transfer integration. **M4 + M5:** Negative tests & fallback mode tests. | **Milestone 3:** Full lifecycle works (Register → Repair → Verify → Anchor → List → Transfer). |
| **Day 6** | QA, Security & Polish | **All:** Run full test matrix, fix bugs, test tamper detection (edit DB row manually → UI shows red Tampered alert), refine UI spacing & mobile QR view. | Zero P0 bugs; all security/negative tests green. |
| **Day 7** | Demo Prep & Rehearsal | **M1:** Seed script (`seed_demo.py`) + live rehearsal. **All:** Practice 2-account + Buyer demo script, verify testnet RPC & fallback toggle. | Ready for live demonstration. |

- **Compressed Plan (4 Days):** Combine Day 1–2 (Foundation+Auth+Device), Day 3 (Repairs+Hashing), Day 4 (Testnet+Marketplace+Transfer+Demo). Cut P1/P2 items (evidence photo uploads, linked corrections UI, marketplace filters).
- **Comfortable Plan (2 Weeks):** 2 days per phase above, adding thorough pytest/Playwright coverage, polished evidence galleries, and optional cloud deployment (Render + Vercel + Neon).
- **Critical Path:** `T1.1 (API Contract)` → `T1.2 (DB)` → `T2.1 (Auth)` → `T2.2 (Devices)` → `T3.1 (Repairs)` → `T4.1 (Hashing+Blockchain)` → `T5.2 (Transfer)`.

---

## Deliverable 12 — GitHub Collaboration Plan

### 12.1 Repository Directory Structure
```text
reusechain/
├── backend/
│   ├── alembic/
│   ├── app/
│   │   ├── core/          # config.py, database.py, security.py
│   │   ├── models/        # SQLAlchemy models
│   │   ├── schemas/       # Pydantic request/response schemas
│   │   ├── routers/       # auth, devices, passports, repairs, blockchain, marketplace, transfers
│   │   ├── services/      # repair_service, hashing, blockchain, qr_service, storage
│   │   └── main.py
│   ├── tests/
│   ├── uploads/           # gitignored local image storage
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── api/           # axios client + typed API functions
│   │   ├── components/    # Navbar, StatusBadge, QRCard, RepairTimeline
│   │   ├── context/       # AuthContext
│   │   ├── pages/
│   │   └── types/         # Shared TS interfaces matching API contract
│   ├── package.json
│   └── .env.example
├── contracts/
│   └── ReUseChainRegistry.sol
├── docs/
│   └── API_CONTRACT.md
├── scripts/
│   └── seed_demo.py
└── README.md
```

### 12.2 Branching, Commits & PR Rules
- **Branches:** `main` (demo-ready only), `dev` (integration branch), `feat/<member>-<short-name>` (e.g. `feat/m4-repair-workflow`), `fix/<issue-id>-<short-name>`.
- **Commit Convention:** Conventional Commits (`feat: add owner-confirm endpoint`, `fix: mask serial number on public passport`, `test: add negative rbac tests`).
- **PR Rules:** Every PR targets `dev`, requires at least **1 approval** (M1 reviews backend/integration PRs; M2/M1 review frontend PRs), and must pass `pytest` / `npm run build` before merging.
- **Daily Integration:** Merge completed PRs into `dev` every evening at 8:00 PM so no branch diverges for more than 24 hours.

---

## Deliverable 13 — Development Setup Guide (WSL 2 Ubuntu)

> **Important:** Keep all project files inside the **WSL 2 Linux filesystem** (e.g., `~/projects/reusechain`), **not** `/mnt/c/...`, for fast file watching and PostgreSQL performance.

### Step 1 — Windows 11 / VS Code Preparation (Run in Windows PowerShell)
Ensure WSL 2 Ubuntu is installed and open your WSL workspace in VS Code:
```powershell
wsl --status
code --remote wsl+Ubuntu ~/projects/reusechain
```

### Step 2 — System Prerequisites (Run in WSL 2 Ubuntu Terminal)
```bash
sudo apt update && sudo apt install -y git python3 python3-venv python3-pip postgresql postgresql-contrib
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### Step 3 — PostgreSQL Database Setup (Run in WSL 2 Ubuntu Terminal)
```bash
sudo service postgresql start
sudo -u postgres psql -c "CREATE USER reuse_user WITH PASSWORD 'reuse_pass';"
sudo -u postgres psql -c "CREATE DATABASE reusechain OWNER reuse_user;"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE reusechain TO reuse_user;"
```

### Step 4 — Backend Initialization (Run in WSL 2 Ubuntu Terminal)
```bash
cd ~/projects/reusechain/backend
python3 -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn[standard] sqlalchemy alembic psycopg2-binary pydantic-settings pyjwt "passlib[bcrypt]" python-multipart "qrcode[pil]" web3 pytest httpx
```
Create `backend/.env`:
```env
DATABASE_URL=postgresql://reuse_user:reuse_pass@localhost:5432/reusechain
JWT_SECRET_KEY=change-this-to-a-long-random-secret-in-dev
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
BLOCKCHAIN_MODE=evm
BLOCKCHAIN_RPC_URL=https://rpc-amoy.polygon.technology
BLOCKCHAIN_CONTRACT_ADDRESS=0xYourDeployedContractAddress
BLOCKCHAIN_PRIVATE_KEY=0xYourTestnetWalletPrivateKey
PUBLIC_APP_URL=http://localhost:5173
```
Run migrations and start FastAPI:
```bash
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Step 5 — Frontend Initialization (Run in a 2nd WSL 2 Ubuntu Terminal)
```bash
cd ~/projects/reusechain/frontend
npm install
```
Create `frontend/.env`:
```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```
Start Vite dev server:
```bash
npm run dev -- --host
```

### Step 6 — Verify Installation (Windows Browser)
- Frontend: `http://localhost:5173`
- Backend Swagger UI: `http://localhost:8000/docs`

---

## Deliverable 14 — Testing Plan & Test Matrix

| Test ID | Feature | Scenario | Expected Result | Type | Owner |
|---|---|---|---|---|---|
| **TST-01** | Auth / RBAC | Owner tries `POST /repairs` | `403 Forbidden` | API / Security | M3 |
| **TST-02** | Device Privacy | Unauthenticated user fetches `GET /passports/{id}` | `200 OK`; `serial_number` masked (`****8421`), owner email/invoices omitted | API / Security | M1 |
| **TST-03** | Shop Isolation | Shop B tries to confirm Shop A's repair | `403 Forbidden` | API / Security | M4 |
| **TST-04** | Owner Isolation | User B tries to confirm repair on User A's device | `403 Forbidden` | API / Security | M4 |
| **TST-05** | Repair Workflow | Happy path: Submit → Shop Confirm → Owner Confirm | Status `verified`, `record_hash` populated | Integration | M4 |
| **TST-06** | Duplicate Confirm | Owner calls `owner-confirm` twice | Second call returns `409 Conflict` / `400 Bad Request` | Unit / API | M4 |
| **TST-07** | Invalid Transition | Shop calls `shop-confirm` on `disputed` or `verified` record | `400 Bad Request` (invalid state transition) | Unit / API | M4 |
| **TST-08** | Immutability | Attempt to `PATCH` or edit a `verified` repair record | Rejected (`403`/`405`); must create linked `parent_repair_id` record | Unit / API | M4 |
| **TST-09** | Owner Dispute | Owner calls `POST /repairs/{id}/dispute` with reason | Status becomes `disputed`; not shown as verified on passport | Integration | M4 |
| **TST-10** | Tamper Detection | Manually alter `repair_cost` in PostgreSQL on a `verified` row, then call `GET /blockchain/verify/{id}` | `database_integrity_valid: false`, `on_chain_match: false` | Integrity | M5 |
| **TST-11** | Blockchain Failure | Invalid RPC URL during `owner-confirm` | Repair **still** becomes `verified`; `blockchain_status == 'failed'` | Integration | M5 |
| **TST-12** | Ownership Transfer | User B tries to initiate transfer for User A's device | `403 Forbidden` | API / Security | M1 |
| **TST-13** | Marketplace Auth | User B tries to list User A's device on marketplace | `403 Forbidden` | API / Security | M3 |

---

## Deliverable 15 — Risks and Mitigation

| Risk | Probability | Impact | Mitigation | Backup Plan |
|---|---|---|---|---|
| **Testnet RPC / Faucet Failure** | Medium | High | Use `BlockchainProvider` abstraction; deploy contract by Day 2; fund wallet early. | Switch `BLOCKCHAIN_MODE=fallback` (Local SHA-256 Integrity Mode, clearly labeled). |
| **FE/BE API Mismatches** | High | Medium | Freeze `docs/API_CONTRACT.md` & `frontend/src/types/` on Day 1; use FastAPI `/docs`. | M1 reviews all schema PRs before merge. |
| **Team Members Blocking Each Other** | Medium | High | Frontend uses `mockApi.ts` on Day 1–2; M5 builds standalone hashing script first. | Pair-program on blockers during evening sync. |
| **Git Merge Conflicts** | Medium | Medium | Strict module ownership; never edit another member's router/page without coordinating. | Daily 8 PM merge to `dev`; small PRs. |
| **Scope Creep** | High | High | Enforce P0/P1/P2 table; reject payments, emails, and MetaMask popups. | Cut P1/P2 features first if behind schedule. |
| **WSL2 / Windows Path Confusion** | Medium | Low | Keep repo strictly in `~/projects/reusechain`; use VS Code Remote-WSL. | Documented setup commands in Deliverable 13. |

---

## Deliverable 16 — Integration Strategy

To avoid "big-bang integration" at the end:
1. **Day 1 — Contract Freeze:** M1, M2, M3, M4 agree on exact JSON field names, UUIDs, and enum strings (`status`, `blockchain_status`, `role`) in `docs/API_CONTRACT.md`.
2. **Day 1–2 — Mock Data Strategy:** M2 builds `frontend/src/api/mockApi.ts` returning the exact frozen JSON shapes so UI work never waits on backend endpoints.
3. **Integration Order:**
   - **Checkpoint 1 (Day 2):** Auth + Device Registration + QR (M3 + M5 + M2).
   - **Checkpoint 2 (Day 3):** Dual-Verification Repair Workflow (M4 + M2).
   - **Checkpoint 3 (Day 4):** Hashing + Testnet Anchoring + Public Passport (M5 + M4 + M1 + M2).
   - **Checkpoint 4 (Day 5):** Marketplace + Ownership Transfer (M3 + M1 + M2).
4. **Shared Files Protocol:** Only M3 edits `alembic/versions/` and `models/`; only M1 merges changes to `docs/API_CONTRACT.md` and `main.py` router registrations.

---

## Deliverable 17 — Live Demo Storyline (~8 Minutes)

*Setup: Open 2 browser windows (Normal = Device Owner / Seller; Incognito = Repair Shop, later Buyer). Database pre-seeded with 2–3 marketplace devices for visual richness.*

1. **Register & Login (Owner):** Owner logs in and registers a `"Dell XPS 13 9315"` laptop (`JSONB` specs + photo).
2. **Digital Passport & QR:** Show the generated Passport (`RUC-2026-...`) and QR code.
3. **Repair Submission (Incognito — Repair Shop):** Shop looks up the Passport ID, submits a `"Battery Replacement"` repair, and clicks **Shop Confirm**.
4. **Owner Confirmation:** Switch to Owner window → Pending Notification appears → Owner reviews details and clicks **Confirm Repair**.
5. **Hashing & Blockchain Anchoring:** Repair immediately flips to **Verified**, displays the SHA-256 hash, and shows the **Polygon Amoy Tx Hash** (click link to open PolygonScan explorer).
6. **Tamper Detection Demo (Showstopper):** In a terminal, run a quick SQL `UPDATE` changing `repair_cost` from `125.00` to `50.00`. Click **"Verify Integrity"** on the Passport → UI flags **TAMPERED (Hash Mismatch vs On-Chain Record)**. Restore `125.00` → turns **Verified Green** again.
7. **Marketplace & Public Passport:** Owner lists the laptop on the Marketplace. Open Incognito as **Buyer** → browse Marketplace → click listing → open **Public Passport** (point out masked serial number `****8421` and verified repair timeline).
8. **Ownership Transfer:** Owner initiates transfer to Buyer's email → Buyer accepts → Laptop moves to Buyer's "My Devices", listing marks **Sold**, and the verified repair history remains intact!

*Demo Backup:* If Wi-Fi or Polygon Amoy RPC fails live, flip `BLOCKCHAIN_MODE=fallback` in `.env` and show the Local SHA-256 Integrity & Tamper Detection step + pre-captured PolygonScan screenshot.

---

## Deliverable 18 — Final Recommended Execution Order (Tomorrow Morning Checklist)

1. **9:00 AM (All 5 Members):** Create GitHub repo, clone into WSL2 `~/projects/reusechain`, create `dev` branch, and confirm the 3 User Review items.
2. **9:30 AM (M1 + All):** Freeze `docs/API_CONTRACT.md` (status enums, JSON payloads, DB table names).
3. **10:00 AM (Parallel Kickoff):**
   - **M3:** Set up PostgreSQL in WSL2, initialize FastAPI + SQLAlchemy + Alembic, push initial 6-table migration to `dev`.
   - **M2:** Initialize Vite + React + TypeScript + Tailwind + Router + `mockApi.ts`.
   - **M5:** Write `hashing.py` (canonical JSON + SHA-256) and deploy `ReUseChainRegistry.sol` to Polygon Amoy via Remix.
   - **M4:** Write `repair_service.py` state-transition rules and `pytest` cases against the frozen contract.
   - **M1:** Set up `contracts/`, `scripts/seed_demo.py` skeleton, and `passports.py` public masking logic.
4. **End of Day 1:** Merge foundation PRs into `dev`; verify `uvicorn` + `vite` + `psql` all run cleanly together.
5. **Day 2–5:** Follow the Daily Integration Checkpoints (Auth/Devices → Dual Verification → Blockchain/QR → Marketplace/Transfer).
6. **Day 6:** Run the full 13-case Test Matrix (Deliverable 14) and fix all P0 bugs.
7. **Day 7:** Run `seed_demo.py` and rehearse the 8-minute Demo Storyline twice.
