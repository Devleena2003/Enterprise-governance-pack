# System Architecture Document (SAD) & Data Flow Diagrams

**Audience:** Customer Architects, Backend Engineers, Security Reviewers

---

## 1. High-Level Service Architecture

The platform follows a **decoupled microservice architecture** where services communicate exclusively via versioned HTTP/REST JSON contracts and never import internal Python modules or share database tables across boundaries.

````mermaid
flowchart TB
    Client["Customer / API Caller"] -->|":8000"| P1["Project 1: enterprise-rag-engine<br/>FastAPI + PyMuPDF + FastEmbed ONNX"]
    Client -->|":8001"| P2["Project 2: enterprise-agent-orchestrator<br/>FastAPI + LangGraph + Table/FX Tools"]
    Client -->|":8002"| P3["Project 3: ai-eval-observability<br/>Eval Runner + Judge + Dashboard"]

    P2 -->|"HTTP POST /api/v1/retrieve<br/>(X-Request-ID + Retries)"| P1
    P1 -->|"db_net (internal)"| PG[("PostgreSQL 16 + pgvector<br/>documents + document_chunks")]
    P2 -->|"Local Volume"| SQLite[("SQLite Checkpointer<br/>agent_checkpoints.db")]

    P2 -->|"HTTPS Outbound"| LLM["Free-Tier LLM API<br/>(Groq / Gemini / Ollama)"]
    P2 -->|"HTTPS Outbound"| FX["Frankfurter Live FX API"]

    P3 -->|"HTTP /retrieve & /agent/run"| P1
    P3 -->|"HTTP /agent/run & /approve"| P2
    P3 -.->|"OTLP HTTP :6006"| Phoenix["Arize Phoenix Traces"]
    Prom["Prometheus (:9090)"] -->|"Scrape /metrics"| P3



    ---

# System Architecture Document (SAD) & Data Flow Diagrams

**Audience:** Customer Architects, Backend Engineers, Security Reviewers



---

## 2. Public API Contract Summary

| Service | Port | Endpoint | Purpose |
| :--- | :--- | :--- | :--- |
| **Project 1** | `8000` | `GET /health/live`, `/health/ready` | Process liveness & Postgres+pgvector readiness |
| **Project 1** | `8000` | `POST /api/v1/documents` | Multipart PDF upload, deduplication, chunking, embedding |
| **Project 1** | `8000` | `GET / DELETE /api/v1/documents` | Document listing, inspection, cascade deletion |
| **Project 1** | `8000` | `POST /api/v1/retrieve` | Hybrid vector+keyword RRF search & mandatory citations |
| **Project 2** | `8001` | `GET /health/live`, `/health/ready` | Process liveness, Project 1 reachability & LLM key check |
| **Project 2** | `8001` | `POST /api/v1/agent/run` | Execute/continue stateful LangGraph workflow |
| **Project 2** | `8001` | `POST /api/v1/agent/approve` | Resume paused HITL thread (`approved: true/false`) |
| **Project 2** | `8001` | `GET /api/v1/agent/threads/{id}` | Retrieve conversation history & approval status |
| **Project 3** | `8002` | `GET /`, `/api/v1/reports`, `/metrics` | HTML eval dashboard, JSON reports & Prometheus gauges |

---

## 3. Detailed Data Flow Diagrams (DFDs)

### DFD 1: Document Ingestion Flow (Local-Only Privacy Boundary)

```mermaid
sequenceDiagram
    actor Admin
    participant P1 as "rag_api (:8000)"
    participant Ext as "PyMuPDF + Cleaner + Chunker"
    participant ONNX as "FastEmbed ONNX (Local CPU)"
    participant DB as "rag_postgres (db_net)"

    Admin->>P1: Upload PDF + doc_type + metadata_json
    P1->>P1: Validate .pdf extension & <= 20 MB
    P1->>P1: Compute SHA-256 file_hash
    P1->>DB: SELECT document WHERE file_hash = ?
    alt Already Ready
        DB-->>P1: Existing record
        P1-->>Admin: 200 OK (deduplicated=true)
    else New Document
        P1->>Ext: Parse tables (Markdown), strip margins, chunk
        Ext-->>P1: ChunkDrafts + ExtractionDiagnostics
        P1->>ONNX: Embed chunks (384-dim, batch_size=16)
        ONNX-->>P1: Vectors (Never leaves host!)
        P1->>DB: Atomic INSERT documents + document_chunks
        DB-->>P1: Committed (HNSW + STORED tsvector GIN updated)
        P1-->>Admin: 201 Created
    end
````

### DFD 2: Multi-Step Query, Grounding & External Data Boundary

```mermaid
sequenceDiagram
    actor User
    participant P2 as "agent_api (:8001)"
    participant LLM as "External LLM (Groq/Gemini)"
    participant P1 as "rag_api (:8000)"
    participant FX as "Frankfurter FX API"

    User->>P2: POST /api/v1/agent/run {query, thread_id}
    P2->>LLM: Planner prompt (query + recent messages)
    LLM-->>P2: IntentAndPlan (structured JSON)
    P2->>P1: POST /api/v1/retrieve (X-Request-ID propagated)
    P1-->>P2: Grounded chunks [1..K] OR sufficient_evidence=false
    alt sufficient_evidence == false
        P2-->>User: status="refused", citations=[] (No LLM call!)
    else Evidence Retrieved
        opt needs_table_analysis
            P2->>P2: Deterministic table_analyzer.py
        end
        opt needs_external_fx
            P2->>FX: GET /latest (5s timeout, static fallback)
        end
        P2->>LLM: Synthesize prompt (context + tool_outputs only)
        LLM-->>P2: Grounded answer preserving [1], [2]
        P2-->>User: status="completed", citations, trace, cost_summary
    end
```

### DFD 3: Human-in-the-Loop (HITL) Governance Flow

```mermaid
sequenceDiagram
    actor Operator
    participant P2 as "agent_api (:8001)"
    participant CP as "SQLite Checkpointer"

    Operator->>P2: POST /api/v1/agent/run ("Send external alert")
    P2->>P2: Planner sets intent="sensitive_action"
    P2->>P2: hitl_approval_node calls interrupt(payload)
    P2->>CP: Save frozen AgentState under thread_id
    P2-->>Operator: 200 {status: "awaiting_approval", approval_request}

    Note over Operator,CP: Graph remains paused safely across minutes/restarts

    Operator->>P2: POST /api/v1/agent/approve {thread_id, approved: true}
    P2->>CP: Verify snapshot.next & approval_status == "pending"
    P2->>CP: Resume via Command(resume={approved, reviewer})
    P2-->>Operator: 200 {status: "completed", tool_outputs, trace}
```

### DFD 4: Evaluation & Observability Telemetry Flow

```mermaid
flowchart LR
    Bench["benchmark_runner.py"] -->|"HTTP eval queries"| P1["Project 1 (:8000)"]
    Bench -->|"HTTP agent runs"| P2["Project 2 (:8001)"]
    Bench -->|"OTLP HTTP"| Phx["Arize Phoenix (:6006)"]
    Bench -->|"Writes"| Rep["reports/eval_*.json & .md"]
    Rep --> Gate["regression_gate.py (Exit 0/1)"]
    Rep --> Dash["eval_dashboard (:8002)"]
    Dash -->|"/metrics"| Prom["Prometheus (:9090)"]
```

# Architecture Decision Records

Every major architectural trade-off across Projects 1–4 is documented below for customer engineering review.

---

### ADR-001: Single PostgreSQL + `pgvector` Database Over Dedicated Vector DBs

- **Context:** Need vector similarity, full-text keyword search, relational document tracking, and metadata filtering within a ~6 GB host RAM ceiling.
- **Decision:** Use one `pgvector/pgvector:pg16` container (`384 MB` cap) storing `documents` and `document_chunks` (`Vector(384)` + `GENERATED ALWAYS ... STORED` `tsvector`).
- **Alternatives Rejected:** Pinecone (paid SaaS, external embedding transmission, split-brain sync with Postgres), FAISS (in-memory library lacking ACID transactions, concurrent deletes, and SQL filtering).
- **Consequences:** Zero app-DB sync bugs and single-transaction cascade deletes; scales comfortably to ~100K chunks before dedicated vector clustering is needed.

### ADR-002: Local ONNX (`fastembed`) Over PyTorch `sentence-transformers`

- **Context:** CPU-only laptop (`5.94 GB` usable RAM) and `$0` budget.
- **Decision:** Use `fastembed` (`BAAI/bge-small-en-v1.5`, `384`-dim) with `threads=2` and `batch_size=16`.
- **Alternatives Rejected:** OpenAI Embeddings (paid, leaves local network), PyTorch + `sentence-transformers` (~2 GB+ image bloat).
- **Consequences:** `$0` embedding cost, private document indexing, `4x` smaller vectors than 1536-dim models. Upgrading embedding models later requires an Alembic migration and re-embedding stored chunk text.

### ADR-003: `HNSW` Over `IVFFlat` Vector Index

- **Decision:** Index `document_chunks.embedding` with `HNSW (vector_cosine_ops)`.
- **Rationale:** `IVFFlat` requires pre-existing rows for k-means training during migration; creating it on an empty table ruins recall. `HNSW` supports incremental inserts from an empty database with strong recall.

### ADR-004: Hybrid RRF + Selective Cross-Encoder Reranking

- **Context:** Dense vectors miss exact codes/dates (`01-08-23`, `SCBL0036078`), while strict Postgres `AND` `tsvector` drops matches on single synonym mismatches (`transactions` vs `Txn`).
- **Decision:** Implement `OR`-expanded date-aware keyword queries + `pgvector` fused via Reciprocal Rank Fusion (`k=60`). Default `ENABLE_RERANKER=false` on CPU (`448 ms` vs `9,803 ms` measured on `ms-marco-MiniLM-L-6-v2`), while keeping `use_reranker: true` available per request with blended `0.70*sigmoid(rerank) + 0.30*norm_rrf` and table-protection rules.

### ADR-005: Explicit Rejection of Scanned/Empty PDFs

- **Decision:** Reject zero-text or sub-threshold PDFs with `422 EMPTY_PDF_TEXT` rather than silently indexing 0 chunks.
- **Consequence:** Prevents silent retrieval failures; OCR (`Tesseract`/`PaddleOCR`) remains an explicit optional Stage 2 add-on.

### ADR-006: LangGraph Over Raw Loops & Custom Agent Frameworks

- **Decision:** Use LangGraph `StateGraph` with `SqliteSaver` and `interrupt()` on port `8001`, communicating with Project 1 strictly over HTTP (`RagEngineClient`).
- **Rationale:** Native checkpoint pause/resume for HITL, `max_steps` loop prevention, and clean multi-turn `thread_id` isolation without sharing Project 1's Postgres instance.

### ADR-007: OpenAI-Compatible Free-Tier LLM Adapter (`Groq` / `Gemini` / `Ollama`)

- **Context:** Local 7B LLMs cannot run inside `5.94 GB` RAM alongside Postgres/ONNX.
- **Decision:** Route `ChatOpenAI` via configurable `LLM_BASE_URL` and assign separate free-tier models (`gpt-oss-20b` for Agent, `gpt-oss-120b` for Eval Judge) to isolate Groq's per-model `8,000 TPM` quota.

### ADR-008: Deterministic Python Table Analytics Over LLM Arithmetic

- **Decision:** Parse retrieved Markdown tables in `table_analyzer.py` for row counting and column stats, while instructing the synthesizer to defer to explicit document-level `TOTAL` rows when cells are packed.

### ADR-009: Lightweight Single-Call Eval Judge + OTel/Phoenix Over Heavy Defaults

- **Decision:** Replace multi-prompt Ragas defaults (which exhaust free-tier TPM limits) with deterministic IR/agent evaluators + single-call Pydantic LLM judge + `opentelemetry-sdk` + single-container Arize Phoenix.

### ADR-010: Segmented Resource-Capped Docker Compose Over Kubernetes / Managed Cloud

- **Decision:** Cap all 5 containers at `2,176 MB` total across `edge_net`, `backend_net`, and `internal: true` `db_net`, rejecting EKS (`$73/mo` control plane) and 1 GB AWS `t3.micro` (OOM risk) at Stage 1.

```

```
