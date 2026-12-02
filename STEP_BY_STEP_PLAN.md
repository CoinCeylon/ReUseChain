# ReUseChain — Step-by-Step Implementation Plan

This is the **chronological, step-by-step execution guide** for the 5-member team to build **ReUseChain** from an empty repository to a working, demonstrable MVP.  
For full schemas, API JSON examples, and architecture diagrams, refer to [`IMPLEMENTATION_PLAN.md`](./IMPLEMENTATION_PLAN.md).

---

## Team Legend
- **M1:** Team Lead, Integration, Public Passport & Ownership Transfer
- **M2:** Frontend Lead (React + Vite + TypeScript + Tailwind)
- **M3:** Backend & Database Lead (FastAPI, PostgreSQL, Auth, Devices, Marketplace)
- **M4:** Repair Workflow & Business Logic (Dual Verification, State Machine, Tests)
- **M5:** Blockchain, Hashing & QR (SHA-256, Polygon Amoy, Smart Contract, QR)

---

## Phase 1 — Environment, Repository & Contract Freeze (Day 1)

### Step 1: Set Up WSL 2 Development Environment (All Members)
**Where:** Windows PowerShell (for VS Code) + WSL 2 Ubuntu Terminal.
1. Open your project folder in WSL 2 (`~/projects/reusechain` or `~/UOP/ReUseChain`) and launch VS Code in WSL mode:
   ```powershell
   code --remote wsl+Ubuntu ~/UOP/ReUseChain
   ```
2. In the **WSL 2 Ubuntu terminal**, install system dependencies:
   ```bash
   sudo apt update && sudo apt install -y git python3 python3-venv python3-pip postgresql postgresql-contrib
   curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
   sudo apt install -y nodejs
   ```
3. Verify versions: `python3 --version`, `node --version`, `psql --version`, `git --version`.

**Done when:** Every member can run `python3`, `node`, and `git` inside WSL 2 Ubuntu.

---

### Step 2: Initialize GitHub Branches & Monorepo Structure (M1)
1. Create the `dev` branch from `main` and push it to GitHub:
   ```bash
   git checkout -b dev
   git push -u origin dev
   ```
2. Create the top-level directory skeleton and `.gitignore` (ignoring `.venv/`, `node_modules/`, `.env`, `backend/uploads/`, `__pycache__/`):
   ```text
   reusechain/
   ├── backend/
   ├── frontend/
   ├── contracts/
   ├── docs/
   └── scripts/
   ```
3. Create `docs/API_CONTRACT.md` freezing the exact field names, UUIDs, and enum strings:
   - `role`: `owner` | `repair_shop` | `admin`
   - `repair.status`: `pending_shop_confirmation` | `pending_owner_confirmation` | `verified` | `disputed` | `cancelled`
   - `repair.blockchain_status`: `not_started` | `pending` | `anchored` | `failed`
4. Merge into `dev` so all 4 other members can pull and branch off `dev`.

**Done when:** All 5 members have pulled `dev` and created their first `feat/<member>-*` branch.

---

### Step 3: Initialize PostgreSQL & FastAPI Backend (M3)
1. Start PostgreSQL in WSL 2 and create the database:
   ```bash
   sudo service postgresql start
   sudo -u postgres psql -c "CREATE USER reuse_user WITH PASSWORD 'reuse_pass';"
   sudo -u postgres psql -c "CREATE DATABASE reusechain OWNER reuse_user;"
   sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE reusechain TO reuse_user;"
   ```
2. Set up Python virtual environment in `backend/`:
   ```bash
   cd backend
   python3 -m venv .venv
   source .venv/bin/activate
   pip install fastapi uvicorn[standard] sqlalchemy alembic psycopg2-binary pydantic-settings pyjwt "passlib[bcrypt]" python-multipart "qrcode[pil]" web3 pytest httpx
   pip freeze > requirements.txt
   ```
3. Create `backend/app/core/config.py`, `database.py`, `main.py` (with CORS enabled for `http://localhost:5173` and `/health` endpoint).
4. Create all 6 SQLAlchemy models (`users`, `devices`, `repair_records`, `repair_evidences`, `ownership_transfers`, `marketplace_listings`) and run the initial Alembic migration:
   ```bash
   alembic init alembic
   alembic revision --autogenerate -m "initial_schema"
   alembic upgrade head
   ```
5. Open PR to `dev` and merge.

**Done when:** `uvicorn app.main:app --reload` starts cleanly and `GET /health` returns `200 OK`.

---

### Step 4: Initialize React + Vite + TypeScript Frontend (M2)
1. Scaffold frontend in `frontend/`:
   ```bash
   cd frontend
   npm create vite@latest . -- --template react-ts
   npm install axios react-router-dom lucide-react
   npm install -D tailwindcss @tailwindcss/vite
   ```
2. Configure Tailwind CSS, `src/types/` (matching `docs/API_CONTRACT.md`), `src/api/client.ts` (Axios with JWT interceptor), and `src/api/mockApi.ts` (returning mock JSON so UI work is never blocked).
3. Build the base layout (`Navbar`, `Sidebar`, `StatusBadge`) and placeholder routes.

**Done when:** `npm run dev -- --host` renders the app shell at `http://localhost:5173`.

---

### Step 5: Deploy Minimal Smart Contract & Build Hashing Prototype (M5 — Parallel)
1. Write `contracts/ReUseChainRegistry.sol` (~30 lines, `anchorRepair(bytes32, string)` and `verifyRepair(bytes32)`).
2. Create a dedicated testnet wallet in MetaMask, claim free POL from a **Polygon Amoy** faucet, and deploy the contract using **Remix IDE** (`https://remix.ethereum.org`). Save the contract address.
3. Write a standalone Python script `backend/app/services/hashing.py` that builds the sorted-key canonical JSON and computes the SHA-256 hex digest.
4. Test anchoring a sample hash to Polygon Amoy using `web3.py`.

**Done when:** You have a live contract address on Polygon Amoy and a Python function that deterministically produces 64-char SHA-256 hashes.

---

## Phase 2 — Authentication, Devices & QR Passports (Day 2)

### Step 6: Implement JWT Authentication & RBAC (M3)
1. Implement `backend/app/core/security.py` (bcrypt password hashing + JWT creation/decoding + `get_current_user` & `require_role` dependencies).
2. Implement `backend/app/routers/auth.py`:
   - `POST /api/v1/auth/register` (supports `owner` and `repair_shop` with optional `shop_name`, `shop_address`)
   - `POST /api/v1/auth/login`
   - `GET /api/v1/auth/me`
3. Write pytest tests for valid login, wrong password, and unauthorized access.

**Done when:** Swagger UI (`/docs`) lets you register an Owner and a Repair Shop and authorize with Bearer JWT.

---

### Step 7: Implement Device Registration & QR Code Service (M3 + M5)
1. **M5:** Implement `backend/app/services/qr_service.py` using `qrcode[pil]` to generate a PNG pointing to `${PUBLIC_APP_URL}/passports/{passport_id}`.
2. **M3:** Implement `backend/app/routers/devices.py`:
   - `POST /api/v1/devices` (auto-generates unique `RUC-2026-XXXXXX` `passport_id` and accepts `JSONB` `specifications`)
   - `GET /api/v1/devices/my`
   - `GET /api/v1/devices/{device_id}`
   - `POST /api/v1/devices/{device_id}/image` (saves to `backend/uploads/`)
3. **M1:** Implement `backend/app/routers/passports.py`:
   - `GET /api/v1/passports/{passport_id}` (public view: masks `serial_number` to `****1234`, strips owner email/phone and repair invoices)
   - `GET /api/v1/passports/{passport_id}/qr` (returns QR PNG)

**Done when:** Registering a device returns a `passport_id`, and opening `/api/v1/passports/{passport_id}/qr` displays a scannable QR code.

---

### Step 8: Build Auth, Dashboard & Device UI (M2)
1. Build `/login` and `/register` pages + `AuthContext`.
2. Build `/dashboard` (Owner summary + pending confirmations alert).
3. Build `/devices/new` (category selector + dynamic key-value specs builder + photo upload) and `/devices` (My Devices grid).
4. Wire them to the live FastAPI endpoints (replacing mock calls for Auth and Devices).

**Checkpoint 1 (End of Day 2):** A user can register, log in, register a laptop with custom specs, and view its generated QR code from the real backend.

---

## Phase 3 — Dual-Verification Repair Workflow (Day 3)

### Step 9: Implement Repair State Machine & Endpoints (M4)
1. Build `backend/app/services/repair_service.py` enforcing all valid state transitions:
   - `POST /api/v1/repairs` (`repair_shop` only) → `pending_shop_confirmation`
   - `POST /api/v1/repairs/{id}/shop-confirm` (submitting shop only) → `pending_owner_confirmation`
   - `POST /api/v1/repairs/{id}/owner-confirm` (device owner only) → `verified` (locks record permanently)
   - `POST /api/v1/repairs/{id}/dispute` (owner/shop) → `disputed` (stores `dispute_reason`)
   - `POST /api/v1/repairs/{id}/cancel` (submitting shop before owner acts) → `cancelled`
   - Support `parent_repair_id` when a shop submits a correction for a `disputed` repair.
2. Add immutability guards: reject any edit/delete once `status == 'verified'`.
3. Write unit & integration tests (`tests/test_repairs.py`) covering happy paths and negative cases (wrong shop, wrong owner, duplicate confirm, invalid transition).

**Done when:** All `pytest` repair workflow tests pass.

---

### Step 10: Build Repair Shop & Owner Verification UI (M2)
1. Build `/shop` (Repair Shop Dashboard listing submitted repairs + status badges).
2. Build `/shop/repairs/new` (lookup device by `passport_id`, fill repair details & parts list, upload photo/invoice, submit & confirm).
3. Build `/repairs/:id/verify` (Owner reviews repair details and clicks **Confirm Repair** or **Dispute** with reason modal).

**Checkpoint 2 (End of Day 3):** Using two browser windows (Shop + Owner), a repair goes from submission → shop confirm → owner confirm → `verified` and appears on the device's history.

---

## Phase 4 — Integrity, Blockchain Anchoring & Public Passport (Day 4)

### Step 11: Connect SHA-256 Hashing & Blockchain Anchoring (M5 + M4)
1. **M5:** Build `backend/app/services/blockchain.py` with `BlockchainProvider` abstraction:
   - `EvmAnchorProvider` (calls `ReUseChainRegistry.anchorRepair` & `verifyRepair` via `web3.py`)
   - `LocalIntegrityFallbackProvider` (used when `BLOCKCHAIN_MODE=fallback` or RPC fails; never fabricates a tx hash)
2. **M4 + M5:** Hook `hashing.py` and `blockchain.py` into `owner-confirm` so finalizing a repair:
   - Sets `status = 'verified'`
   - Computes & stores `record_hash`
   - Attempts on-chain anchoring (`blockchain_status = 'anchored'` + `tx_hash`, OR `'failed'` if RPC errors—without reverting `'verified'`).
3. **M5:** Implement `GET /api/v1/blockchain/verify/{repair_id}` (recomputes hash from DB, compares with stored hash and smart contract) and `POST /api/v1/blockchain/retry/{repair_id}`.

**Done when:** Confirming a repair as Owner anchors its SHA-256 hash on Polygon Amoy and `GET /blockchain/verify/{id}` returns `database_integrity_valid: true, on_chain_match: true`.

---

### Step 12: Build Public Device Passport & Verification UI (M1 + M2)
1. Build `/passports/:passportId` (accessible without login):
   - Device header (photo, brand/model, specs, masked serial number `****1234`, current owner display name only).
   - QR Code card with Download PNG button.
   - Chronological Repair Timeline with status badges, parts replaced, and **Blockchain Tx Link** (to PolygonScan).
   - **"Verify Record Integrity"** button that calls `/blockchain/verify/{id}` and shows a green verified modal or red tamper alert.
   - Ownership history timeline.

**Checkpoint 3 (End of Day 4):** Scanning or opening a Passport URL displays the verified repair timeline, PolygonScan link, and live integrity check.

---

## Phase 5 — Marketplace & Ownership Transfer (Day 5)

### Step 13: Implement Marketplace Backend & UI (M3 + M2)
1. **M3:** Implement `backend/app/routers/marketplace.py`:
   - `POST /api/v1/marketplace/listings` (verifies `device.current_owner_id == current_user.id`)
   - `GET /api/v1/marketplace/listings` (supports `category`, `condition`, `search` query params)
   - `GET /api/v1/marketplace/listings/{id}` (includes device passport summary + verified repair count)
   - `PATCH /api/v1/marketplace/listings/{id}/mark-sold`
2. **M2:** Build `/marketplace` (search/filter grid) and `/marketplace/:id` (listing details + embedded Passport trust card + "Inspect Full Passport" link).

**Done when:** An owner can list their verified device and any visitor can browse, filter, and inspect its passport.

---

### Step 14: Implement Ownership Transfer Backend & UI (M1 + M2)
1. **M1:** Implement `backend/app/routers/transfers.py`:
   - `POST /api/v1/transfers` (owner initiates transfer by `device_id` and `buyer_email`)
   - `GET /api/v1/transfers/my` (incoming & outgoing transfers)
   - `POST /api/v1/transfers/{id}/accept` (target buyer accepts → updates `devices.current_owner_id`, marks linked marketplace listing `sold`, preserves all `repair_records`)
   - `POST /api/v1/transfers/{id}/cancel`
2. **M2:** Build `/transfers` page (Initiate Transfer form + Incoming/Outgoing transfer cards with Accept/Cancel buttons).

**Checkpoint 4 (End of Day 5):** Complete end-to-end lifecycle works: Register Device → Repair → Dual Verify → Anchor → List on Marketplace → Transfer Ownership → New owner sees full historical repair records.

---

## Phase 6 — Testing, Demo Seeding & Rehearsal (Days 6–7)

### Step 15: Execute Full Test Matrix & Security Checks (All Members — Day 6)
1. Run `pytest` across all backend unit, RBAC, state-machine, and integrity tests (all 13 scenarios in Deliverable 14 of `IMPLEMENTATION_PLAN.md`).
2. Manually test the **Tamper Detection** scenario:
   - Edit `repair_cost` directly in PostgreSQL on a `verified` record.
   - Click **Verify Integrity** in the UI → confirm it flags **TAMPERED** (`database_integrity_valid: false`).
   - Restore the value → confirm it returns to **Verified**.
3. Test **Fallback Mode**: set `BLOCKCHAIN_MODE=fallback` in `.env` and verify `owner-confirm` still marks the repair `verified` with a clear `"Local SHA-256 Verified (On-Chain Offline)"` badge.

---

### Step 16: Create Demo Seed Script & Rehearse Presentation (M1 + All — Day 7)
1. **M1:** Write `scripts/seed_demo.py` to populate:
   - Demo accounts (Owner, Repair Shop, Buyer)
   - 3 sample electronic devices (e.g., Laptop, Smartphone, Smart TV) with marketplace listings and verified repair history.
2. Rehearse the 8-minute **Live Demo Storyline** (Deliverable 17 of `IMPLEMENTATION_PLAN.md`) twice from a clean seeded database.
3. Verify backup plan (local fallback mode + pre-captured PolygonScan screenshot) in case demo Wi-Fi or testnet RPC is slow.
