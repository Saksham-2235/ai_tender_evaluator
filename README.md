# CRPF Tender Evaluation Platform

**AI-Based Tender Evaluation & Eligibility Analysis for Government Procurement** — *Decision-Support Platform for CRPF*

---

## 📋 Project Overview & Executive Summary

| Attribute | Details |
| :--- | :--- |
| **Project Title** | CRPF Tender Evaluation Platform (`ai_tender_evaluator`) |
| **Summary** | An end-to-end, AI-powered decision-support and secure document ingestion platform designed for Central Reserve Police Force (CRPF) procurement officers to extract eligibility criteria from tender documents, parse heterogeneous bidder submissions, and generate explainable, courtroom-grade audit verdicts. |
| **Kind of Project** | Internship / Applied Government Decision-Support System |
| **Timeline** | May 2026 – July 2026 |
| **Current Status** | Working Prototype (Layer 1 Secure Ingestion & Full-Stack Evaluation Console Complete; Layers 2–7 Architected) |
| **Ownership & Contribution** | **Solo Developer (100% Ownership)** — Architected, designed, implemented, tested, and containerized the entire system end-to-end (system architecture, backend microservices, database schema, security/audit pipelines, frontend dashboard, and Docker orchestration). |
| **Author** | Saksham Sinha (`23EC39019`, Department of E&ECE, IIT Kharagpur) |

### Core Deliverables Built End-to-End (100% Solo Work)
* **Architected** the complete 7-layer modular ingestion and evaluation pipeline designed for deterministic reproducibility and CVC/judicial auditability.
* **Engineered** the Layer 1 Secure Ingestion microservice in **FastAPI**, integrating real-time **ClamAV** antivirus scanning over TCP (`pyclamd`), **SHA-256** cryptographic hashing, 3-tier document classification, and database-backed deduplication.
* **Designed** an append-only, hash-chained **PostgreSQL** audit ledger (`audit_ledger`) with cryptographic tamper-verification endpoints (`GET /api/v1/audit/verify`) and RBAC-enforced file vaulting (`vault_access`).
* **Built** the **Next.js 16 (App Router)** and **TypeScript** procurement console featuring cookie-based Edge middleware (`proxy.ts`), a 7-step live ingestion pipeline visualizer, a 3-panel criterion evaluation drill-down view, and a committee decision matrix.
* **Containerized** and wired the multi-service infrastructure (`FastAPI`, `PostgreSQL 15`, `ClamAV`) using **Docker** and **Docker Compose** with automated SQL schema initialization (`infra/init.sql`).

### Technology Breakdown

| Language | Approx. Lines Written | Primary Purpose |
| :--- | :--- | :--- |
| **Python** | ~1,400 | FastAPI backend, ClamAV TCP scanner, SHA-256 hasher, 3-tier document classifier, RBAC vault, hash-chained audit ledger |
| **TypeScript / TSX** | ~1,800 | Next.js 16 App Router dashboard, Edge auth middleware, interactive evaluation & committee views |
| **SQL** | ~150 | PostgreSQL 15 schema initialization (`documents`, `audit_ledger`, `vault_access`), relational constraints |
| **YAML / Dockerfile** | ~120 | Multi-container Docker Compose orchestration and service definitions |

* **Frameworks & Tools:** Python 3.10, FastAPI, Uvicorn, SQLAlchemy 2.0, PostgreSQL 15, ClamAV (`pyclamd`), hashlib (SHA-256), Docker, Docker Compose, Next.js 16 (App Router), TypeScript, Tailwind CSS, Axios.

### Hardest Technical Problem & Resolution
* **Challenge:** Ensuring bit-for-bit auditability, tamper-evidence, and zero silent rejections across multi-stage document ingestion while coordinating synchronous antivirus scanning (`ClamAV`), cryptographic deduplication, and RBAC file storage without leaving orphaned files or broken audit states on partial failures.
* **Solution:** Implemented a deterministic, sequential 7-stage ingestion state machine (`Receive → Scan → Hash → Dedup → Classify → Vault → Audit`) backed by PostgreSQL transactions and a cryptographic hash-chained ledger where every event entry hashes the previous record's digest, guaranteeing verifiable ledger integrity via `/api/v1/audit/verify`.

### Measurable Benchmarks & System Capabilities
* **Document Throughput & Limits:** Supports multi-format uploads (`PDF`, `JPG`, `PNG`, `TIFF`, `XLSX`, `DOCX`) up to **50 MB** per file with instant **O(1)** SHA-256 duplicate detection (`HTTP 200 DUPLICATE`).
* **Security Validation:** Verified active threat rejection (`HTTP 406`) against standard EICAR antivirus test signatures via live `clamd` daemon scanning.
* **Audit Integrity:** 100% cryptographic chain verification across all ingestion and override events via automated ledger traversal.

### Testing, Verification & Deployment
* [x] **Dockerized Multi-Container Stack** (`crpf_fastapi`, `crpf_postgres`, `crpf_clamav`)
* [x] **End-to-End Integration Verification Checklist** (Health checks, Swagger UI, EICAR malware rejection, SHA-256 deduplication, and ledger chain verification)
* [ ] Cloud Production Deployment (Currently configured for identical local & cloud VM Docker deployment)

### Skills Applied

| Skill | Proficiency (1–5) | Concrete Implementation in This Project |
| :--- | :---: | :--- |
| **Python** | 4 | Built async FastAPI ingestion endpoints, ClamAV TCP client, 3-tier classifier, and cryptographic audit chaining. |
| **Back-end** | 4 | Designed RESTful multipart ingestion APIs, RBAC vault permissions, and deterministic state-machine ingestion. |
| **Front-end** | 4 | Developed Next.js 16 App Router UI with Edge route protection, 3-panel evidence drill-down, and committee matrix. |
| **Databases & SQL** | 4 | Modeled relational tables (`documents`, `audit_ledger`, `vault_access`) in PostgreSQL 15 with SQLAlchemy 2.0. |
| **AI / ML** | 4 | Architected hybrid evaluation pipeline (deterministic rules + LLM criterion matching) and 3-tier document classification. |
| **DevOps / Docker** | 4 | Orchestrated PostgreSQL, ClamAV daemon, and FastAPI services via Docker Compose with automated SQL bootstrapping. |

---

## 📑 Table of Contents

1. [What We Are Building](#1-what-we-are-building)
2. [System Architecture](#2-system-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Project Structure](#4-project-structure)
5. [Part 1 — Backend: Layer 1 Secure Ingestion](#5-part-1--backend-layer-1-secure-ingestion)
   - [Prerequisites](#prerequisites)
   - [Environment Setup](#environment-setup)
   - [Boot the Infrastructure](#boot-the-infrastructure)
   - [Verification Checklist](#verification-checklist)
   - [API Reference](#api-reference)
6. [Part 2 — Frontend: Next.js Dashboard](#6-part-2--frontend-nextjs-dashboard)
   - [Prerequisites](#prerequisites-1)
   - [Setup](#setup)
   - [Pages & Routes](#pages--routes)
   - [Authentication](#authentication)
7. [End-to-End Test Walkthrough](#7-end-to-end-test-walkthrough)
8. [Design Philosophy](#8-design-philosophy)
9. [Database Schema](#9-database-schema)
10. [Troubleshooting](#10-troubleshooting)
11. [Roadmap — Layers 2–7](#11-roadmap--layers-27)

---

## 1. What We Are Building

The platform:
* Extracts eligibility criteria from tender documents
* Parses heterogeneous bidder submissions (scanned PDFs, photographs, Excel, Hindi certificates)
* Produces explainable, criterion-level verdicts
* Preserves a **courtroom-grade audit trail** defensible under CVC audit or judicial review
* Keeps the procurement officer in authority at every step — the AI supports, never decides

### Six Core Commitments
1. **Speed without compromise:** Reduce evaluation time from days to hours, without reducing rigour.
2. **Deterministic reproducibility:** Produce identical verdicts when the same bid is evaluated twice on the same system version.
3. **Zero silent rejections:** Every borderline case is escalated to human reviewers, never buried.
4. **Complete provenance:** Every verdict traces to: `which criterion → which document → which page → which value → which rule → which confidence`.
5. **Real-world Indian document support:** Work reliably on scanned, photographed, handwritten, bilingual (Hindi/English), and stamped Indian documents.
6. **Long-term auditability:** Be auditable years later — the full decision trail must be reproducible bit-for-bit.

---

## 2. System Architecture

```text
L7  Reporting, Audit Trail, RTI-Ready Export
L6  Human-in-the-Loop Console (review, override, sign-off)
L5  Evaluation Engine — Hybrid (deterministic rules + LLM judgment)
L4  Matching Layer — Criterion ←→ Evidence Graph
L3  L3a: Tender Criterion Extractor | L3b: Bidder Evidence Extractor
L2  Document Processing — OCR, Layout, Table, Stamp, Signature, QR
L1  Secure Ingestion — hashing, virus scan, classification, vault     ← BUILT ✅

---

## 3. Technology Stack

| Layer | Technology | Reason |
| :--- | :--- | :--- |
| **Backend API** | Python 3.10 + FastAPI + Uvicorn | High-performance async, clean OpenAPI docs |
| **Database** | PostgreSQL 15 (Alpine) | Append-only audit ledger, relational RBAC |
| **Virus Scanner** | ClamAV (Official Docker Image) + `pyclamd` | Real scan, not mocked — proves security |
| **Hashing** | Python `hashlib` SHA-256 | Document identity, deduplication |
| **ORM** | SQLAlchemy 2.0 | Type-safe DB access |
| **Orchestration** | Docker + Docker Compose | Identical local and cloud VM behaviour |
| **Frontend** | Next.js 16 (App Router) + TypeScript | SSR, file-based routing, Edge middleware |
| **Styling** | Tailwind CSS + CSS custom properties | Design tokens, dark/light mode |
| **HTTP Client** | Axios | Promise-based, interceptor support |
| **Auth** | Cookie-based (`crpf_auth`) + Next.js proxy middleware | Edge-runtime route protection |

---

## 4. Project Structure

```text
crpf_tender_evaluator/
│
├── docker-compose.yml              ← Wires PostgreSQL + ClamAV + FastAPI
├── .env                            ← Environment secrets (never commit)
├── .env.example                    ← Template — copy to .env
│
├── infra/
│   └── init.sql                    ← PostgreSQL schema (3 tables, auto-runs on first boot)
│
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py                     ← FastAPI app entry point
│   ├── models/
│   │   └── db.py                   ← SQLAlchemy ORM models
│   ├── routers/
│   │   └── ingest.py               ← POST /api/v1/ingest endpoint
│   └── services/
│       ├── virus_scanner.py        ← ClamAV TCP scan
│       ├── hasher.py               ← SHA-256 + dedup check
│       ├── classifier.py           ← Three-tier document classifier
│       ├── vault.py                ← RBAC-enforced file write
│       └── audit.py                ← Hash-chained ledger writer
│
└── frontend/
    ├── proxy.ts                    ← Next.js Edge middleware (route protection)
    ├── app/
    │   ├── layout.tsx              ← Root layout + Navbar
    │   ├── globals.css             ← Design tokens (CSS variables)
    │   ├── page.tsx                ← Dashboard (/)
    │   ├── login/page.tsx          ← Login page (/login)
    │   ├── upload/page.tsx         ← Document ingestion (/upload)
    │   ├── evaluate/page.tsx       ← 3-panel criterion view (/evaluate)
    │   └── committee/page.tsx      ← Committee grid (/committee)
    └── components/
        └── Navbar.tsx              ← Sticky navigation bar
```

---

## 5. Part 1 — Backend: Layer 1 Secure Ingestion

### Prerequisites
* Docker Desktop (Windows/Mac) or Docker Engine (Linux)
* Docker Compose v2 (included with Docker Desktop)
* At least **6GB RAM** available to Docker (ClamAV alone needs 1–2GB for virus definitions)
* Ports `5432` and `8000` free on your machine

### Environment Setup

```bash
# From the project root (crpf_tender_evaluator/)
cp .env.example .env
```

Edit `.env` and set your passwords:

```env
POSTGRES_USER=crpf
POSTGRES_PASSWORD=your_strong_password_here
POSTGRES_DB=crpf_ingestion
SECRET_KEY=generate_with_python_secrets_token_hex_32
```

Generate a strong secret key:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### Boot the Infrastructure

```bash
# From crpf_tender_evaluator/ (where docker-compose.yml lives)
docker compose up -d --build
```

> **CRITICAL — Wait for ClamAV on first boot:**
> ClamAV downloads ~250MB of virus definitions on first startup. This takes 2–5 minutes. Do not proceed until it's ready.

```bash
# Watch ClamAV startup progress
docker logs -f crpf_clamav
```

Wait until you see this exact line:
```text
socket found, clamd started.
```
Then press `Ctrl+C` to stop following logs.

### Verification Checklist

Run each check in order. All must pass before moving to the frontend.

#### Check 1 — All three containers are running
```bash
docker compose ps
```
Expected output:
```text
NAME             STATUS
crpf_fastapi     Up
crpf_postgres    Up (healthy)
crpf_clamav      Up
```

#### Check 2 — FastAPI health endpoint
```bash
curl http://localhost:8000/
```
Expected response:
```json
{
  "status": "Layer 1 Ingestion API is LIVE",
  "platform": "CRPF Tender Evaluation Platform",
  "layer": "Layer 1 — Secure Ingestion"
}
```

#### Check 3 — Swagger UI is accessible
Open `http://localhost:8000/docs` in your browser to view the interactive API documentation with the `POST /api/v1/ingest` endpoint listed.

#### Check 4 — Audit chain is intact
```bash
curl http://localhost:8000/api/v1/audit/verify
```
Expected response:
```json
{
  "valid": true,
  "total_entries": 1,
  "broken_at_id": null,
  "message": "Audit chain intact. All entries verified."
}
```

#### Check 5 — PostgreSQL has all 3 tables
```bash
docker exec crpf_postgres psql -U crpf -d crpf_ingestion -c "\dt"
```
Expected output:
```text
List of relations
 Schema |     Name     | Type  | Owner
--------+--------------+-------+-------
 public | audit_ledger | table | crpf
 public | documents    | table | crpf
 public | vault_access | table | crpf
```

#### Check 6 — Upload a real file (full pipeline test)
```bash
curl -X POST http://localhost:8000/api/v1/ingest \
  -F "file=@/path/to/any/document.pdf" \
  -F "tender_id=TENDER_CRPF_2026_034" \
  -F "actor_role=officer"
```
Expected `201` response:
```json
{
  "status": "INGESTED",
  "document_hash": "a3f2b1...<64 hex chars>",
  "filename": "document.pdf",
  "vault_path": "TENDER_CRPF_2026_034/a3f2b1....pdf",
  "classification": {
    "doc_type": "tender",
    "classification_status": "confirmed",
    "confidence_tier": 1,
    "reason": "Tier 1 regex matched tender pattern in 'document.pdf'"
  },
  "virus_scan": "clean",
  "file_size_bytes": 12345
}
```

#### Check 7 — Deduplication works
Run the exact same `curl` command again. Expected `200` response with `"status": "DUPLICATE"`, proving SHA-256 deduplication works.

#### Check 8 — Virus scan rejects infected files (EICAR test)
```bash
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > eicar.txt

curl -X POST http://localhost:8000/api/v1/ingest \
  -F "file=@eicar.txt"
```
Expected `406 Not Acceptable` response:
```json
{
  "detail": {
    "error": "VIRUS_DETECTED",
    "threat": "Eicar-Signature",
    "message": "File rejected. Threat detected by ClamAV."
  }
}
```

#### Check 9 — Audit chain grows with each action
```bash
curl http://localhost:8000/api/v1/audit/verify
```
`total_entries` should now be higher than `1`, and `valid` must still be `true`.

### API Reference

#### `POST /api/v1/ingest`
Ingests a single document through the full Layer 1 pipeline (`multipart/form-data`).

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `file` | File | ✅ | The document (`PDF`, `JPG`, `PNG`, `TIFF`, `XLSX`, `DOCX`) — max 50MB |
| `tender_id` | string | No | Portal-provided tender identifier |
| `bidder_id` | string | No | Portal-provided bidder identifier |
| `actor_role` | string | No | `officer` / `evaluator` / `admin` (default: `officer`) |
| `actor_id` | string | No | Session/user ID for audit trail |

**Response Codes:**

| Code | Meaning |
| :---: | :--- |
| `201` | Document successfully ingested |
| `200` | Duplicate — document already exists |
| `406` | Virus detected or scan error — file rejected |
| `403` | RBAC permission denied for this tender |
| `413` | File exceeds 50MB limit |
| `500` | Internal error |

#### `GET /api/v1/audit/verify`
Walks the entire audit ledger and verifies the hash chain is unbroken. Use during CVC audit or to demonstrate tamper-evidence.

#### `GET /`
Health check returning platform and layer status.

#### `GET /docs`
Interactive Swagger UI to test all endpoints directly from the browser.

---

## 6. Part 2 — Frontend: Next.js Dashboard

### Prerequisites
* Node.js 20+ installed locally, OR Docker (for WSL2 users)
* Backend must be running (`docker compose up -d`) before testing the upload page

### Setup

**Option A — Local Node.js:**
```bash
cd frontend
npm install
npm run dev
```

**Option B — Docker (recommended for WSL2 to avoid filesystem bottlenecks):**
```bash
# From crpf_tender_evaluator/ root
docker run --rm -it -v $(pwd)/frontend:/app -w /app node:20 npm install
cd frontend
npm run dev
```

Frontend runs at `http://localhost:3000`.

### Pages & Routes

| Route | Page | Description |
| :--- | :--- | :--- |
| `/login` | Login | Auth gate. Demo credentials: `CRPF-ADMIN` / `admin123` |
| `/` | Dashboard | Stats overview + layer status + quick navigation |
| `/upload` | Ingest Documents | Drag-drop upload → real-time pipeline animation → ingestion report |
| `/evaluate` | Criterion Evaluation | 3-panel view: bidder list + criterion table + evidence drill-down |
| `/committee` | Committee Grid | Full matrix: all bidders × all criteria with filter tabs |

### Authentication
Route protection is handled by `proxy.ts` (Next.js Edge Middleware). Every request to a protected route is checked for the `crpf_auth` cookie before the page loads.

* **Demo Username:** `CRPF-ADMIN`
* **Demo Password:** `admin123`
* **Logout:** Clear the `crpf_auth` cookie from browser DevTools → Application → Cookies.

*(Note: Replace the hardcoded credential check in `app/login/page.tsx` with a real API call when JWT auth is implemented; the cookie name and middleware check pattern are already in place.)*

---

## 7. End-to-End Test Walkthrough

1. **Start the backend:**
   ```bash
   docker compose up -d
   docker logs -f crpf_clamav   # Wait for "socket found, clamd started."
   ```
2. **Start the frontend:**
   ```bash
   cd frontend && npm run dev
   ```
3. **Open the app:** Navigate to `http://localhost:3000` (redirects to `/login`).
4. **Log in:** Enter `CRPF-ADMIN` / `admin123` and click **AUTHENTICATE** to reach `/`.
5. **Ingest a document:**
   * Click **Ingest Documents** in the navbar or dashboard card.
   * Drag any PDF onto the dropzone, enter `TENDER_CRPF_2026_034` in **Tender ID**, leave **Bidder ID** blank, keep **Actor Role** as `officer`, and click **INGEST DOCUMENT →**.
   * Observe the 7-step animated pipeline: `Receive → Scan → Hash → Dedup → Classify → Vault → Audit`, followed by the green ingestion report with SHA-256 hash, vault path, and classification.
6. **Test deduplication:** Upload the exact same file again to verify an instant amber **DUPLICATE** response.
7. **Explore the evaluation view:** Navigate to `/evaluate`. Switch bidders in the left panel, inspect criterion rows to update the evidence drill-down on the right, and test **Override** (requires a mandatory reason string).
8. **Explore the committee grid:** Navigate to `/committee` and use the filter tabs (*Mandatory Only*, *Financial*, *Technical*, *Compliance*) to observe mandatory `FAIL` propagation on the `OVERALL` row.
9. **Verify the audit chain:** Run `curl http://localhost:8000/api/v1/audit/verify` to confirm `"valid": true` and updated `total_entries`.

---

## 8. Design Philosophy

* **Human-in-the-Loop Sovereignty:** AI assists procurement officers by extracting evidence, surfacing anomalies, and evaluating deterministic rules, while reserving all binding eligibility decisions and overrides strictly for authorized human evaluators.
* **Defense-in-Depth Security:** Every uploaded artifact passes real antivirus scanning (`ClamAV`), cryptographic fingerprinting (`SHA-256`), and role-based vault isolation before touching downstream processing layers.
* **Auditability by Construction:** Rather than bolting logging on afterward, every state transition writes an immutable, hash-chained record into PostgreSQL so any post-hoc CVC or judicial inquiry can mathematically verify ledger integrity.
* **Zero Silent Failures:** Borderline confidence scores, OCR ambiguities, or missing mandatory fields trigger explicit escalation flags rather than silent filtering.

---

## 9. Database Schema

Initialized automatically on first container boot via `infra/init.sql`:

| Table | Purpose | Key Columns & Constraints |
| :--- | :--- | :--- |
| **`documents`** | Stores cryptographic identity, metadata, vault location, and classification results for every ingested file. | `document_hash` (`VARCHAR(64)`, Primary Key — SHA-256), `tender_id`, `bidder_id`, `filename`, `vault_path`, `doc_type`, `classification_status`, `confidence_tier`, `file_size_bytes`, `ingested_at` |
| **`audit_ledger`** | Append-only, tamper-evident event log linking every action cryptographically to the preceding record. | `id` (Serial PK), `event_type`, `document_hash`, `actor_id`, `actor_role`, `payload` (`JSONB`), `prev_hash` (`VARCHAR(64)`), `entry_hash` (`VARCHAR(64)`), `created_at` |
| **`vault_access`** | Role-Based Access Control (RBAC) mapping governing which roles/actors can ingest or inspect documents per tender. | `id` (Serial PK), `tender_id`, `actor_role`, `actor_id`, `permission_level`, `granted_at` |

---

## 10. Troubleshooting

| Symptom | Cause | Resolution |
| :--- | :--- | :--- |
| `POST /api/v1/ingest` returns `406` with scan connection error | `crpf_clamav` container is still downloading virus definitions (~250 MB) on initial startup. | Monitor `docker logs -f crpf_clamav` until `socket found, clamd started.` appears, then retry. |
| `crpf_clamav` exits or restarts repeatedly | Insufficient memory allocated to Docker Desktop / WSL2. | Increase Docker memory allocation to at least **6 GB** (ClamAV requires ~1.5–2 GB RAM for signature databases). |
| `npm install` is extremely slow on Windows/WSL2 | Cross-filesystem I/O overhead between `/mnt/c` and Linux container/WSL2. | Move the repo inside the native WSL2 filesystem (`~/projects/`) or use Option B (`docker run ... node:20 npm install`). |
| Port `5432` or `8000` already in use | Local PostgreSQL instance or another API server is occupying the port. | Stop the conflicting local service or remap host ports in `docker-compose.yml`. |
| Redirected back to `/login` after authentication | Browser blocked or cleared the `crpf_auth` cookie. | Ensure cookies are enabled for `localhost:3000` and inspect DevTools → Application → Cookies. |

---

## 11. Roadmap — Layers 2–7

* **Layer 2 (Document Processing):** OCR for bilingual Hindi/English scans, layout analysis, table extraction, and stamp/signature/QR verification.
* **Layer 3 (Extraction):** Dual extractors for Tender Criteria (`L3a`) and Bidder Evidence (`L3b`).
* **Layer 4 (Matching Layer):** Criterion-to-Evidence knowledge graph construction.
* **Layer 5 (Evaluation Engine):** Hybrid deterministic rule engine combined with explainable LLM judgment.
* **Layer 6 (Human-in-the-Loop Console):** Full committee sign-off and mandatory-reason audit overrides.
* **Layer 7 (Reporting):** RTI-ready export packages and CVC-compliant audit dossiers.
