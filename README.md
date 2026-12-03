# Agape — Surplus Food Redistribution & Impact Platform

**Agape** is a full-stack food donation and redistribution platform that connects surplus food donors (restaurants, caterers, and hospitality providers) with verified NGOs and platform administrators. It provides role-based workflows, multi-step provider verification (including FSSAI credentials and document uploads), pickup reservations, proof-of-donation auditing, and a transparent public impact board.

---

## Live Deployments

- **Frontend (Vercel):** `https://agape-ten-orcin.vercel.app`
- **Backend API (Render):** `https://agape-jzfi.onrender.com/api/v1`

---

## Core Features & User Roles

### 1. Donor / Provider (`/provider`)
- **Two-Step Onboarding & Verification:** Submits entity details, FSSAI license information, and compliance documents (PDF, JPG, PNG).
- **Food Listings:** Publishes surplus food items with pickup windows and quantity estimates once verified.
- **Pickup Coordination:** Tracks reserved pickups with partner NGOs.

### 2. NGO (`/ngo`)
- **Live Food Board:** Browses available surplus food listings in real time.
- **Pickup Reservations:** Claims and reserves listings for collection.
- **Proof of Donation (`/ngo/pickups/:id/proof`):** Submits geotagged distribution photos, signed beneficiary sheets/receipts, and notes for admin verification.

### 3. Admin (`/admin`)
- **Provider Verification Review:** Audits submitted FSSAI certificates and business proofs before granting listing privileges.
- **Proof Auditing:** Reviews NGO proof-of-donation uploads to verify completed redistributions.
- **Platform Oversight:** Monitors platform-wide statistics and user activity.

### 4. Public Impact Board (`/impact`)
- Accessible without authentication.
- Displays live redistribution metrics (**Meals Redistributed** and **Kilograms Diverted from Landfills**), explicitly labeled as scientific estimates (`0.40 kg / meal`).

---

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS (hosted on **Vercel**)
- **Backend:** Python 3.12, FastAPI, SQLAlchemy, Uvicorn (hosted on **Render**)
- **Database:** PostgreSQL (hosted on **Render**)
- **File Storage:** Magic-byte validated private document & proof storage (`PRIVATE_UPLOAD_DIR`, defaulting to `/tmp/agape/private` on ephemeral container filesystems)
- **CI/CD:** GitHub Actions + Ruff linting

---

## System Architecture

```text
┌──────────────────────┐      ┌──────────────────────┐      ┌──────────────────────┐
│   Donor / Provider   │      │         NGO          │      │        Admin         │
│  - FSSAI Onboarding  │      │  - Browse Board      │      │  - Verify Providers  │
│  - Create Listings   │      │  - Reserve Pickups   │      │  - Audit Proofs      │
│                      │      │  - Upload Proof      │      │  - View Stats        │
└──────────┬───────────┘      └──────────┬───────────┘      └──────────┬───────────┘
           │                             │                             │
           └─────────────────────────────┼─────────────────────────────┘
                                         ▼
                        ┌─────────────────────────────────┐
                        │    React + Vite Frontend        │
                        │            (Vercel)             │
                        └────────────────┬────────────────┘
                                         │ HTTPS / REST (JWT)
                                         ▼
                        ┌─────────────────────────────────┐
                        │        FastAPI Backend          │
                        │            (Render)             │
                        └───────┬─────────────────┬───────┘
                                │                 │
                ┌───────────────▼──┐           ┌──▼────────────────────┐
                │    PostgreSQL    │           │ Private File Storage  │
                │    (Render DB)   │           │  /tmp/agape/private   │
                └──────────────────┘           └───────────────────────┘
```

---

## Project Structure

```text
Agape/
├── frontend/                   # React + Vite web application
│   ├── src/                    # Role views, components, API client
│   └── package.json
├── backend/                    # FastAPI backend service
│   ├── app/
│   │   ├── common/             # Shared utilities & secure upload handler (uploads.py)
│   │   ├── db/                 # SQLAlchemy models & database session setup
│   │   ├── reservations/       # Pickup reservations & proof storage (storage.py)
│   │   └── ...                 # Auth, provider, admin, listings, and impact routers
│   └── requirements.txt
└── .github/workflows/          # CI/CD pipelines (linting, testing, image builds)
```

---

## Local Development Setup

### Prerequisites
- **Node.js** 18+ and **npm**
- **Python** 3.12+
- **PostgreSQL** (or SQLite/Docker database configured via `DATABASE_URL`)

### 1. Backend Setup

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Configure environment variables
export DATABASE_URL="postgresql://user:password@localhost:5432/agape"
export JWT_SECRET="change-me-in-production"
export CORS_ORIGINS="http://localhost:5173"
export PRIVATE_UPLOAD_DIR="/tmp/agape/private"

# Start the FastAPI server
uvicorn app.main:app --reload --port 8000
```

### 2. Frontend Setup

```bash
cd frontend
npm install

# Configure environment variables
export VITE_API_BASE="http://localhost:8000/api/v1"
export VITE_USE_MOCKS="false"

# Start the Vite dev server
npm run dev
```

---

## Environment Variables

### Frontend (Vercel)
| Variable | Description | Example |
| :--- | :--- | :--- |
| `VITE_API_BASE` | Base URL for the FastAPI backend | `https://agape-jzfi.onrender.com/api/v1` |
| `VITE_USE_MOCKS` | Toggle mock data (`false` for live API) | `false` |

### Backend (Render)
| Variable | Description | Example |
| :--- | :--- | :--- |
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://...` |
| `CORS_ORIGINS` | Allowed frontend origins | `https://agape-ten-orcin.vercel.app` |
| `PRIVATE_UPLOAD_DIR` | Directory for private identity & proof files | `/tmp/agape/private` |
| `MAX_UPLOAD_BYTES` | Maximum upload file size in bytes (default 10 MB) | `10485760` |

---

## Security & Upload Handling

- **File Validation:** All identity documents (`fssai_cert`, `business_proof`, `pan`, `aadhaar`, `passport`, `ngo_reg`) and donation proofs (`proof_photo`, `proof_letter`) are validated using both file extension and content magic bytes (`PDF`, `JPG`, `PNG`).
- **Path Traversal Protection:** Uploaded files are saved under segregated subdirectories (`identity/` and `proofs/`) using randomized UUID filenames and resolved safely against `PRIVATE_UPLOAD_DIR`.
- **Storage Note:** On Render's ephemeral filesystem, uploads default to `/tmp/agape/private`. For persistent file retention across container restarts in long-term production, mount a persistent disk and point `PRIVATE_UPLOAD_DIR` to the mount path (or integrate object storage).
