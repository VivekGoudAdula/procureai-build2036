![BUILD 2036 - TiE Global Summit](./frontend/public/readmeheader.png)

# ProcureAI

**Safer, smarter global sourcing for Indian MSMEs.**
Find suppliers, send an RFQ in one click, talk across languages (including Hindi), and pay into an escrow flow that releases only after the buyer verifies delivery.

> **BUILD 2036 | TiE Global Summit 2026 | Track: The Rise of New India**
> Team: **Mind Over Model** | Team Leader: **Vivek Goud Adula** | Innovation Partner: **Hack2skill**

<p align="left">
  <img src="https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Python_3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Groq_Llama_3-F55036?style=for-the-badge&logo=meta&logoColor=white" alt="Groq Llama 3" />
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="License: MIT" /></a>
</p>

| Resource | Details |
| :--- | :--- |
| **Live App** | [https://procureai-build2036.vercel.app](https://procureai-build2036.vercel.app) |
| **Demo Video** | [Watch Demo Video](https://drive.google.com/file/d/1_TJHufLSn4Xwi25-iHY3T4Zo0ryZ1Csc/view?usp=sharing) |
| **Demo Login** | Sign up directly on the login page |

> **Note:** The backend may take 30–60 seconds to wake on the first request. Please wait for the initial load.

---

## The Problem

Indian MSMEs that import components face three risks at once:

1. **Language barriers** slow every supplier chat, RFQ, and negotiation.
2. **Unverified suppliers.** Reliability, MOQ, and lead time are hard to judge before paying.
3. **Advance payment risk.** If goods are late, wrong, or never arrive, a small buyer has little recourse.

Most of this still runs on scattered emails and spreadsheets.

---

## What ProcureAI Does

One guided workflow built for Indian MSME buyers:

1. **Requirement:** Enter product, quantity, INR budget, delivery location, and timeline.
2. **Supplier Search & Shortlist:** Ranked by price, MOQ, lead time, and trust signals.
3. **One-Click RFQ:** Generate a PDF Request for Quotation and email it directly to the supplier.
4. **Multilingual Chat (including Hindi):** Communicate across languages with AI-extracted signals such as MOQ flexibility and pricing openness.
5. **Commit & Pay:** Pay through Cashfree (sandbox); funds are held in an escrow flow.
6. **Proof & Verification:** Upload delivery proof and review it before settlement.
7. **Release:** Funds are released only after the buyer approves, with every transition logged in an immutable audit trail.

### Product Walkthrough

| Procurement Dashboard | Top Ranked Suppliers |
| :---: | :---: |
| ![Procurement Dashboard](./frontend/assets/procurement-dashboard.png) | ![Top 3 Suppliers](./frontend/assets/top3.png) |

| Multilingual Translation | One-Click RFQ Mail |
| :---: | :---: |
| ![Translation Workflow](./frontend/assets/translation.png) | ![Supplier Mail](./frontend/assets/mail.png) |

---

## What is Live, Sandbox, and Simulated

We want judges to know exactly what they are looking at:

| Area | Status |
| :--- | :--- |
| **Login, JWT auth, per-user records** | Live |
| **Supplier search** | Live, using Alibaba listings via RapidAPI (prototype data source) |
| **RFQ PDF generation & email** | Live (email runs in dry-run mode unless SMTP is configured) |
| **Multilingual chat** | Live, using Groq-hosted Llama 3 where configured |
| **Payment** | **Sandbox:** Cashfree test mode with server-side payment verification (no real money moves) |
| **Escrow lifecycle** | Live state machine: `CREATED` &rarr; `FUNDED` &rarr; `PROOF_UPLOADED` &rarr; `VERIFIED` &rarr; `RELEASED` (or `REFUNDED`). Invalid transitions are rejected |
| **Settlement payout to supplier** | **Simulated** |
| **Negotiation replies** | **Simulated** |
| **Supplier trust data** | Derived from listing data; not independently verified |

**Production path:** Funds held by a regulated escrow or nodal partner; direct supplier onboarding with GST and Udyam verification; trust scores built from real delivery history. Alibaba is a stand-in for onboarded suppliers, not a dependency.

---

## Where to Look

| Requirement | Where to Find It |
| :--- | :--- |
| **Prototype Brief** | This README and the submission solution deck |
| **Tech Stack** | [Tech Stack](#tech-stack) section below |
| **Working Prototype** | [Live App](https://procureai-build2036.vercel.app) and [Demo Video](https://drive.google.com/file/d/1_TJHufLSn4Xwi25-iHY3T4Zo0ryZ1Csc/view?usp=sharing) |
| **Source Code** | `frontend/` and `backend/` in this repository |
| **Architecture** | [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) |
| **Security Approach** | [docs/SECURITY.md](./docs/SECURITY.md) |
| **Tests** | `tests/` (run with `pytest`) |
| **Roadmap** | [Roadmap](#roadmap) section below |

---

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend:** FastAPI (Python 3.9+), JWT authentication, bcrypt
- **Database:** MongoDB
- **AI:** Groq-hosted Llama 3 (RFQ drafting, translation, negotiation support)
- **Payments:** Cashfree Payment Gateway (sandbox) with server-side verification
- **Documents & Email:** ReportLab (RFQ PDFs), SMTP
- **Supplier Data:** Alibaba listings via RapidAPI (prototype source)
- **Testing:** pytest
- **Deployment:** Vercel (frontend), Render/Cloud (backend); production plan on Microsoft Azure

---

## Architecture

```
Buyer Web App (React + Vite)
        │
        ▼
FastAPI API Layer ──────────────────────► MongoDB (Users, RFQs, Escrow, Audit Trail)
        ├── Groq (Llama 3): RFQ drafting, multilingual translation, supplier scoring
        ├── Supplier Listings: Alibaba via RapidAPI
        ├── Cashfree (Sandbox): Order creation + server-side payment verification
        └── ReportLab + SMTP: RFQ PDF generation & email delivery

Escrow State Machine:
CREATED ──► FUNDED ──► PROOF_UPLOADED ──► VERIFIED ──► RELEASED / REFUNDED
```

---

## Run Locally

**Requirements:** Python 3.9+, Node 18+, and a MongoDB instance.

```bash
# 1. Backend
python -m venv venv
# Windows: venv\Scripts\activate    macOS/Linux: source venv/bin/activate
pip install -r backend/requirements.txt
cp .env.example .env        # then fill in the values
cd backend
uvicorn main:app --reload   # http://localhost:8000

# 2. Frontend (new terminal)
cd frontend
npm install
npm run dev
```

### Environment Variables (see `.env.example`)

| Variable | Purpose |
| :--- | :--- |
| `JWT_SECRET_KEY` | Required. App will not start without it |
| `MONGO_URI`, `MONGO_DB_NAME` | Database connection |
| `GROQ_API_KEY` | AI features (falls back gracefully if missing) |
| `RAPIDAPI_KEY`, `RAPIDAPI_HOST` | Supplier listings |
| `CASHFREE_APP_ID`, `CASHFREE_SECRET_KEY`, `CASHFREE_ENV` | Payments (`sandbox`) |
| `FRONTEND_URL`, `ALLOWED_ORIGINS` | Redirects and CORS |
| `SMTP_EMAIL`, `SMTP_PASSWORD` | Real email sending |
| `EMAIL_DRY_RUN`, `EMAIL_OVERRIDE_TO` | Safe email testing |

Never commit `.env` files or keys.

### Tests

```bash
pytest
```

---

## Try the Demo Flow

1. Log in (or sign up on the login page), open **Procurement**, and enter a product, quantity, INR budget, and delivery details.
2. Pick a supplier, then click **Generate RFQ** and **Send**.
3. Choose **Hindi** in the chat and send a message.
4. Click **Commit to Procurement** and pay using a Cashfree sandbox test method.
5. Upload any invoice image as proof, then verify and release.

The Cashfree checkout runs in sandbox mode. Use a successful test method from Cashfree's sandbox documentation.

---

## Known Limitations

- Supplier data comes from Alibaba listings and may vary or be unavailable if the API quota is reached.
- Settlement payout and negotiation replies are simulated.
- The delivery proof check is a buyer review; it does not authenticate documents.
- Load and performance benchmarks have not yet been measured.
- Hindi RFQ PDFs are planned; the generated RFQ PDF is currently in English.

---

## Roadmap

- **Months 1–2:** Pilot customers and workflow validation with Indian MSMEs
- **Months 3–4:** Regulated payment/escrow partner integration, GST and Udyam verification checks
- **Months 5–6:** Direct domestic & global supplier onboarding, Hindi RFQ PDFs

---

## License

MIT License — see [LICENSE](./LICENSE) if present, or standard MIT terms.
