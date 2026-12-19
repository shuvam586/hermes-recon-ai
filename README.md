# Hermes AI

[![CI](https://github.com/shuvam586/hermes-recon-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/shuvam586/hermes-recon-ai/actions/workflows/ci.yml)

Onboards purchase-order exports from any ERP and reconciles vendor invoices against them (3-way match)—built the way a forward-deployed engineer sets up an integration for a new customer.

**The core thesis: the LLM drafts, deterministic code decides.** An LLM drafts column mappings for unseen ERP exports and extracts structured fields from invoice PDFs. Everything downstream is deterministic Python and SQL: approved mappings compile to Polars expressions that execute in milliseconds with zero LLM calls, and every approve/reject decision is governed by auditable, unit-tested arithmetic checks.

> **Scope:** Built as a single-operator local onboarding console. Authentication and multi-tenant packaging are intentionally omitted; routes are open locally with CORS restricted to the operator UI.

---

## Benchmark Highlights

Evaluated end-to-end through the FastAPI upload endpoints, Redis/arq worker queue, and live Postgres + LLM stack across messy multi-ERP exports, schema drift files, and standard + scanned PDF invoices:

| Metric | Result |
| :--- | :--- |
| **Compiled mapping execution** (profile + Polars) | **18 ms** P50 · **26 ms** P95 |
| **End-to-end invoice worker latency** | **2.2 s** P50 · **2.9 s** P95 |
| **Invoice anomaly detection** (precision / recall) | **100% / 100%** (0 false positives) |
| **Schema & semantic drift recovery** | **100%** caught, patched & replayed |
| **PO line state accuracy** (`OPEN` / `PARTIALLY_FULFILLED` / `CLOSED`) | **100%** across split shipments |

---

## Key Capabilities

* **Zero-code customer onboarding:** Profiles unseen CSV, XLSX, or JSON exports and drafts a mapping in a constrained transform DSL (`trim`, `strip_currency`, `to_decimal`, `multiply`, `parse_date`). Operators validate against a 20-row live preview in **Mapping Studio** before compiling it to Polars.
* **Two-tier drift quarantine & recovery:** Renamed columns or silent format shifts (e.g., `10-Jan-27` changing to `2027-01-10`) automatically quarantine the batch. The LLM drafts a targeted patch, and approval is blocked if a dry-run shows the file would still fail validation.
* **Exact `Decimal` 3-way matching:** Validates line-item and total math, duplicate invoices, unknown POs/SKUs, closed POs, vendor/currency mismatches, >2% unit price variance, and cumulative over-billing across split shipments.
* **Resilient document extraction:** Routes digital PDFs to a text model and scans to a vision model, automatically falling back to local OCR (**RapidOCR**) if the vision provider is unreachable—surfacing the fallback state directly to the reviewer.
* **Provider-agnostic LLM layer:** Supports Google Gemini (default) and NVIDIA NIM behind a single `LLM_PROVIDER` switch.
* **Auditable human-in-the-loop review:** Reviewer edits in the side-by-side PDF console are logged to `audit_corrections` and classified as `EXTRACTION_ERROR` or `DOCUMENT_ERROR` to track real field-level extraction accuracy.

---

## Architecture & Pipeline

```mermaid
flowchart TD

operator(("Operator"))

subgraph console["Operator console (React)"]
  ui["Console UI<br/>onboarding · mapping studio · invoice queue · metrics"]
end

subgraph runtime["Backend"]
  api["FastAPI routes"]
  redis["Redis queue"]
  worker["Job worker"]
end

subgraph logic["Processing"]
  erp["ERP onboarding<br/>profiling · drift · mapping DSL"]
  invoice["Invoice reconciliation<br/>PDF extraction · checks · audit"]
end

subgraph data["Supabase"]
  postgres[("Postgres")]
  storage[("Storage")]
end

llm["LLM provider"]
ocr["Local OCR"]

operator -->|uses| ui
ui -->|API calls & uploads| api
api -->|stores files| storage
api -->|writes rows| postgres
api -->|enqueues jobs| redis
redis -->|dispatches| worker
worker --> erp
worker --> invoice
erp -->|mapping drafts| llm
invoice -->|reads PDFs| llm
invoice -.->|fallback| ocr
worker -->|reads PDFs| storage
worker -->|reads/writes records| postgres

classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
classDef rose fill:#ffe4e6,stroke:#e11d48,color:#881337
classDef mint fill:#dcfce7,stroke:#16a34a,color:#14532d
classDef indigo fill:#e0e7ff,stroke:#4f46e5,color:#312e81
class ui blue
class api,redis,worker,postgres,storage rose
class erp,invoice mint
class operator,llm,ocr indigo
```

### Engineering Design Notes

* **Schema profiling over raw file prompts:** The profiler locates the true header row within the first 10 lines (skipping legacy ERP report banners), computes a SHA-256 fingerprint over normalized headers as the `mapping_specs` cache key, and sends only column metadata + distinct value-shape samples to the LLM.
* **Safe DSL compilation:** The LLM outputs a JSON spec of whitelisted transforms—never arbitrary Python. Specs compile into Polars expressions using `strict=False` casts so malformed cells become nulls (surfaced as coercion warnings) rather than runtime crashes.
* **Exact financial arithmetic:** Polars processes values at `Decimal(38, 9)`, Python applies final `ROUND_HALF_UP` rounding, Postgres persists `NUMERIC`, and the reconciler executes all checks in `Decimal`.
* **Structural vs. semantic drift:** *Structural drift* triggers when headers miss the cache key but share Jaccard similarity $\ge 0.60$ with an active spec, prompting a diff-assisted patch. *Semantic drift* triggers when a known header fingerprint fails coercion on $>5\%$ of non-empty values.
* **Concurrency safety:** Reconciliation acquires a transaction-scoped `pg_advisory_xact_lock` per `(client, PO)` so concurrent workers cannot jointly over-bill split shipments.
* **Storage & dedup guardrails:** Duplicate invoices are rejected by file SHA-256 and `(vendor, invoice_number)`. Raw PDFs live in a private bucket accessed via 1-hour signed URLs, with Postgres RLS enabled.

---

## Tech Stack

* **Backend & Workers:** Python 3.11+, FastAPI, Pydantic v2, Polars, SQLAlchemy 2 (async), arq, Redis
* **Database & Storage:** Supabase (PostgreSQL + Private Object Storage)
* **AI & Document Parsing:** Google Gemini / NVIDIA NIM (OpenAI-compatible client), PyMuPDF, RapidOCR
* **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4

---

## Quick Start

### 1. Prerequisites & Environment

Requires **Python 3.11+**, **Node 20+**, **Redis**, a **Supabase** project, and a **Gemini API key**.

```bash
python -m venv .venv
.venv\Scripts\activate                       # Windows (use `source .venv/bin/activate` on macOS/Linux)
pip install -r backend/requirements.txt
cp .env.example .env                         # Add Supabase credentials and GEMINI_API_KEY
```

### 2. Database & Storage Setup

1. In Supabase Storage, create a **private** bucket named `hermes-docs`.
2. Open the Supabase SQL Editor and run `backend/schema.sql` (idempotent; safe to re-run).

### 3. Run Services

Start the API, worker, and React console from the repository root:

```bash
uvicorn backend.app.main:app --port 8000     # API & Swagger docs at http://localhost:8000/docs
arq backend.app.worker.WorkerSettings        # Background queue worker
cd frontend && npm install && npm run dev    # Operator console at http://localhost:5173
```

> **Windows Redis note:** Install Memurai (`winget install Memurai.MemuraiDeveloper`) and keep `REDIS_URL=redis://127.0.0.1:6379` (using `localhost` attempts IPv6 resolution first and can time out `arq`).

---

## Tests & Benchmarks

```bash
pytest backend/tests                         # Unit tests (set TEST_DATABASE_URL to include integration tests)
cd frontend && npm test                      # Frontend component & state tests
python -m backend.scripts.generate_chaos     # Generate synthetic multi-ERP & invoice test suite
python -m backend.scripts.run_benchmark      # Run full benchmark against :8000 + worker (--keep-client to inspect)
```

`test_api.py` exercises the real FastAPI routes and `arq` worker jobs against an isolated Postgres schema and runs automatically in GitHub Actions CI on every push.

---

## Configuration

| Variable | Default | Description |
| :--- | :--- | :--- |
| `LLM_PROVIDER` | `gemini` | `gemini` or `nim` (only the active provider's API key is required) |
| `REDIS_URL` | `redis://127.0.0.1:6379` | Shared Redis queue URL for FastAPI and `arq` |
| `OCR_FALLBACK` | `true` | Falls back to local RapidOCR if vision extraction fails |
| `LLM_MAX_RETRIES` | `6` (Gemini) / `2` (NIM) | Per-call SDK retry ceiling for rate-limit resilience |
| `MAX_UPLOAD_MB` | `25` | Maximum file upload size |

---

## API Reference

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` / `POST` / `DELETE` | `/clients`, `/clients/{id}` | Manage customer workspaces and cascade-delete data/files |
| `POST` | `/onboarding/upload` | Queue an ERP export (`202 QUEUED`) for mapping or drift analysis |
| `POST` | `/onboarding/specs/preview` | Dry-run a transform DSL spec against the first 20 rows |
| `POST` | `/onboarding/specs/approve` | Commit a versioned mapping spec and ingest the full batch |
| `GET` | `/onboarding/batches`, `/onboarding/batches/{id}` | Poll batch status, drift diffs, and coercion warnings |
| `POST` | `/invoices/upload` | Queue an invoice PDF (`202 QUEUED`) or return existing record if duplicate |
| `GET` | `/invoices`, `/invoices/{id}` | Fetch invoice queue and detail payload with a 1-hour signed PDF URL |
| `POST` | `/invoices/{id}/resolve` | Submit reviewer edits, log `audit_corrections`, and refresh PO status |
| `GET` | `/metrics/summary` | Retrieve auto-approval rate, compiled latency, and extraction accuracy |
| `GET` | `/health` | Independent health checks for Postgres, Storage, LLM, and Redis (`503` if Redis is down) |

---

## Repository Layout

```text
backend/
  app/
    main.py         FastAPI routes, CORS, and /health diagnostics
    config.py       Environment settings, async SQLAlchemy engine, Supabase Storage client
    models.py       ORM models, Pydantic DSL schemas, and API contracts
    llm.py          Gemini / NIM client, mapping/patch prompts, and PDF text/vision/OCR pipeline
    erp.py          Header profiler, Polars DSL compiler, and structural/semantic drift checks
    reconciler.py   Decimal 3-way match engine, advisory locking, and audit diff logging
    worker.py       arq worker definitions (process_erp_batch, process_invoice)
  schema.sql        Idempotent PostgreSQL schema
  scripts/          Chaos dataset generator and end-to-end benchmark runner
  tests/            Unit and Postgres-backed API/worker integration tests
frontend/
  src/              React 19 operator console (Mapping Studio, Drift Diff, PDF Reviewer, Metrics)
```