# ReUseChain — Frozen MVP API Contract (v1)

> **Purpose:** Single source of truth for all 5 team members (`M1`–`M5`).  
> Any change to field names, enum values, or endpoints requires a PR reviewed by **M1** and **M2/M3**.

**Base URL:** `/api/v1`  
**Auth Header:** `Authorization: Bearer <access_token>`  
**ID Format:** UUID v4 strings (`"b7a1e234-11ab-4c5d-9e12-001122334455"`)  
**Timestamps:** ISO-8601 UTC (`"2026-12-02T14:00:00Z"`)

---

## 1. Frozen Enums

| Enum | Allowed Values |
|---|---|
| `user.role` | `"owner"` \| `"repair_shop"` \| `"admin"` |
| `device.category` | `"smartphone"` \| `"laptop"` \| `"desktop"` \| `"tablet"` \| `"smartwatch"` \| `"smart_tv"` \| `"accessory"` \| `"other"` |
| `device.condition` | `"mint"` \| `"good"` \| `"fair"` \| `"needs_repair"` |
| `repair.status` | `"pending_shop_confirmation"` \| `"pending_owner_confirmation"` \| `"verified"` \| `"disputed"` \| `"cancelled"` |
| `repair.blockchain_status` | `"not_started"` \| `"pending"` \| `"anchored"` \| `"failed"` |
| `evidence.file_type` | `"photo"` \| `"invoice"` |
| `listing.status` | `"active"` \| `"sold"` \| `"cancelled"` |
| `transfer.status` | `"pending"` \| `"accepted"` \| `"cancelled"` \| `"rejected"` |

---

## 2. Endpoint Inventory

### Auth (`/api/v1/auth`)
- `POST /auth/register` *(Public)* — Register `owner` or `repair_shop`
- `POST /auth/login` *(Public)* — Authenticate & return `{ access_token, token_type, user }`
- `GET /auth/me` *(Authenticated)* — Current user profile

### Devices (`/api/v1/devices`)
- `POST /devices` *(Authenticated)* — Register device, generate `passport_id` (`RUC-YYYY-XXXXXX`) & QR URL
- `GET /devices/my` *(Authenticated)* — List devices where `current_owner_id == me`
- `GET /devices/{device_id}` *(Owner / Involved Shop)* — Full device details
- `POST /devices/{device_id}/image` *(Owner)* — Upload device image (`multipart/form-data`)

### Public Passports (`/api/v1/passports`)
- `GET /passports/{passport_id}` *(Public)* — Privacy-masked passport (serial masked `****1234`, no owner email/phone, no invoices)
- `GET /passports/{passport_id}/qr` *(Public)* — QR code PNG image

### Repairs & Verification (`/api/v1/repairs`)
- `POST /repairs` *(`repair_shop`)* — Submit repair (`status = "pending_shop_confirmation"`)
- `GET /repairs/my-shop` *(`repair_shop`)* — Repairs submitted by current shop
- `GET /repairs/pending-owner` *(Authenticated)* — Repairs awaiting current owner's confirmation
- `GET /repairs/{repair_id}` *(Involved Owner / Shop)* — Repair details
- `POST /repairs/{repair_id}/evidence` *(Involved Owner / Shop)* — Upload `photo` or `invoice`
- `POST /repairs/{repair_id}/shop-confirm` *(Submitting `repair_shop`)* — Transitions `pending_shop_confirmation` → `pending_owner_confirmation`
- `POST /repairs/{repair_id}/owner-confirm` *(Device Owner)* — Transitions `pending_owner_confirmation` → `verified`, computes SHA-256, triggers blockchain anchoring
- `POST /repairs/{repair_id}/dispute` *(Involved Owner / Shop)* — Transitions to `disputed` with `{ "reason": "..." }`
- `POST /repairs/{repair_id}/cancel` *(Submitting `repair_shop`)* — Cancels unverified repair

### Blockchain Verification (`/api/v1/blockchain`)
- `GET /blockchain/verify/{repair_id}` *(Public)* — Recomputes canonical SHA-256, compares with DB `record_hash` and smart contract
- `POST /blockchain/retry/{repair_id}` *(Involved Owner / Shop / Admin)* — Retries anchoring when `blockchain_status == "failed"`

### Marketplace (`/api/v1/marketplace`)
- `POST /marketplace/listings` *(Device Owner)* — Create listing for an owned device
- `GET /marketplace/listings` *(Public)* — List/search/filter active listings (`?category=&condition=&search=`)
- `GET /marketplace/listings/{listing_id}` *(Public)* — Listing details + linked passport summary
- `PATCH /marketplace/listings/{listing_id}/mark-sold` *(Seller)* — Mark listing `sold`

### Ownership Transfers (`/api/v1/transfers`)
- `POST /transfers` *(Device Owner)* — Initiate transfer `{ device_id, buyer_email, listing_id? }`
- `GET /transfers/my` *(Authenticated)* — Incoming & outgoing transfers
- `POST /transfers/{transfer_id}/accept` *(Target Buyer)* — Transfers `current_owner_id`, marks linked listing `sold`, preserves all repair history
- `POST /transfers/{transfer_id}/cancel` *(Initiating Seller)* — Cancel pending transfer

---

## 3. Canonical Hashing Contract (M4 & M5)

Exact sorted-key JSON payload used for `SHA-256` (`record_hash`):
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
# json.dumps(canonical_payload, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
```
