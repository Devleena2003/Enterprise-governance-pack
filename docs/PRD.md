# Product Requirements Document (PRD): Enterprise Document Intelligence Platform

**Version:** 1.0  
**Audience:** Customer Product Owners, Engineering Leadership, Security & Platform Teams  
**Status:** Ready for Customer Integration (Stage 1)

---

## 1. Executive Summary & Problem Statement

Enterprise teams in finance, insurance, legal, and regulatory compliance spend significant analyst hours manually reading multi-page, inconsistently formatted PDFs to answer operational questions, verify clauses, extract tabular values, and trigger downstream actions.

Generic chatbots fail in these environments because they:
- Corrupt multi-page tables and strip page provenance during ingestion.
- Hallucinate citations or fabricate answers when source documents lack evidence.
- Lack human approval gates before executing external or destructive actions.
- Offer zero regression metrics when models, prompts, or thresholds change.

This platform solves those failures through four decoupled, independently testable services:
1. **Ingestion & Retrieval Engine (`P1`):** Deterministic messy-PDF parsing, hybrid vector + keyword retrieval, and non-fabricable page citations.
2. **Agent Orchestration Layer (`P2`):** Stateful LangGraph workflow supporting multi-step reasoning, deterministic table analytics, live external APIs, and Human-in-the-Loop (HITL) pauses.
3. **Evaluation & Observability Harness (`P3`):** Real-world benchmarking, LLM faithfulness judging, OpenTelemetry tracing, Prometheus metrics, and CI regression gates.
4. **Constrained Infrastructure (`P4`):** Network-segmented, memory-capped (`~2.1 GB`) container deployment operable at `$0/month` recurring infrastructure cost.

---

## 2. Target User Personas

| Persona | Primary Need | Key Workflow |
| :--- | :--- | :--- |
| **Compliance / Operations Analyst** | Fast answers from messy PDFs with clickable page proof and zero hallucinations. | Uploads PDFs -> queries natural language -> verifies `[1]` page citation -> approves sensitive actions. |
| **Platform / SRE Engineer** | Predictable RAM/CPU bounds, clean health probes, rapid rollbacks, and alerts. | Deploys via `deploy.ps1` -> monitors `/health/ready` & Prometheus `:9090` -> executes runbooks. |
| **AI / Forward Deployed Engineer** | Measurable quality metrics when tuning retrieval thresholds, prompts, or LLMs. | Runs `benchmark_runner.py` -> inspects failures -> enforces `regression_gate.py`. |

---

## 3. Functional Requirements

### FR-1: Document Ingestion & Management (`P1`)
- Accept `.pdf` uploads up to `MAX_UPLOAD_SIZE_MB` (`20 MB` default) with `doc_type`, `source`, and `metadata_json`.
- Detect and deduplicate identical uploads via SHA-256 `file_hash`.
- Strip repeating headers/footers/page numbers, repair line-wrap hyphens, convert gridded tables to Markdown, and preserve `page_number`, `page_end`, and `section_title`.
- Explicitly reject corrupted (`422 CORRUPTED_PDF`) or scanned image-only (`422 EMPTY_PDF_TEXT`) PDFs.

### FR-2: Grounded Hybrid Retrieval (`P1`)
- Combine `pgvector` HNSW cosine search and PostgreSQL `tsvector` GIN full-text search using Reciprocal Rank Fusion (`RRF`), with date-format query expansion and metadata filtering.
- Support optional cross-encoder reranking (`use_reranker: true/false`).
- Enforce minimum relevance thresholds; return `sufficient_evidence: false` with zero citations when evidence is insufficient.

### FR-3: Stateful Agent Orchestration & Governance (`P2`)
- Classify requests across 5 categories: `retrieval`, `multi_step_reasoning`, `external_tool`, `sensitive_action`, and `out_of_scope`.
- Maintain multi-turn conversation context via persistent `thread_id` checkpoints.
- Perform deterministic Python parsing/stats on Markdown tables rather than relying on LLM arithmetic.
- Pause `sensitive_action` requests via LangGraph `interrupt()` (`status: "awaiting_approval"`) until explicitly approved or rejected via `/api/v1/agent/approve`.
- Track per-node latency traces, token consumption, and estimated cost per run.

### FR-4: Evaluation, Tracing & Regression Gating (`P3`)
- Measure `Recall@K`, `Precision@K`, `MRR`, `Citation Accuracy`, `Refusal Accuracy`, `Workflow Success Rate`, `Faithfulness`, `Hallucination Rate`, and `P50`/`P95` latency.
- Expose live HTML dashboard and Prometheus `/metrics` (`:8002`) plus OTLP trace export.

---

## 4. Non-Functional Requirements & Measured Baseline SLOs

| Dimension | Target / Constraint | Measured Stage 1 Baseline (`eval_20261128_145930`) |
| :--- | :--- | :--- |
| **Infrastructure Budget** | `$0/month` (local / Always Free) | **`$0.00/mo`** (`2,176 MB` container cap) |
| **Retrieval Recall@5** | `>= 0.80` | **`1.0000`** (8-case real-world suite) |
| **Citation Page Accuracy** | `>= 0.85` | **`1.0000`** |
| **Unanswerable Refusal Accuracy** | `>= 0.80` | **`1.0000`** |
| **Hallucination Rate** | `<= 0.05` | **`0.0000`** |
| **End-to-End P95 Latency** | `<= 30,000 ms` SLO | **`34,596 ms`** *(Currently breaches 30s SLO due to free-tier reasoning LLM latency—flagged by Regression Gate)* |

---

## 5. Explicit Non-Goals (Stage 1 Scope Boundaries)

- **No OCR for scanned image PDFs** (explicitly rejected with `422 EMPTY_PDF_TEXT`).
- **No multi-tenant user authentication/RBAC yet** (added in **Project 6** API Gateway).
- **No cross-document SQL warehouse for 50-page un-totaled tables** (top-K retrieval covers bounded context windows).