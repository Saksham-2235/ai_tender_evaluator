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
