# Customer Onboarding, Product Walkthrough & Technical Handoff

**Audience:** Customer Engineering Teams, Product Stakeholders

---

## 1. Customer Onboarding Checklist (Day-1 Guide)

1. **Provision Environment:** Configure `.env` in `constrained-cloud-infra` with strong `POSTGRES_PASSWORD` and customer-approved LLM provider (`LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`—use local Ollama/vLLM if data cannot leave customer VPC).
2. **Boot Stack:** Run `.\scripts\deploy.ps1 -Tag v0.1.0` and verify `:8000/health/ready` and `:8001/health/ready` return `200 OK`.
3. **Dry-Run Audit Representative PDFs:** Before bulk uploading, test 3–5 customer PDFs with:
   `python -m rag_engine.ingestion.inspect_pdf sample_data\<doc>.pdf`
   Verify tables render cleanly in `sample_data/output/*_review.md` and `empty_pages` is `[]`.
4. **Index Initial Corpus:** Upload approved PDFs via `POST /api/v1/documents` with accurate `doc_type` (`regulation`, `insurance_policy`, `financial`, `legal`, `technical`) and `metadata_json`.
5. **Create Customer Golden Benchmark (15–30 Q&As):** Add real customer questions + verified page numbers + unanswerable traps into `ai-eval-observability/datasets/benchmark_v1.json`.
6. **Establish Baseline & Gate:** Run `benchmark_runner --judge` and pin the output JSON as the customer's baseline for `regression_gate.py`.

---

## 2. Product Walkthrough Script (5-Minute Technical Demo)

1. **Minute 1 — Architecture & Messy PDF Audit:** Show `inspect_pdf` output (`*_review.md`) demonstrating header/footer stripping, Markdown table conversion, and explicit rejection (`422 EMPTY_PDF_TEXT`) on a scanned PDF.
2. **Minute 2 — Hybrid Retrieval & Strict Citations (`:8000/docs`):** Upload a PDF via `POST /api/v1/documents` (re-upload once to prove SHA-256 `deduplicated: true`), then query `POST /api/v1/retrieve` showing `[1]` page citations and `sufficient_evidence: false` on an off-topic query.
3. **Minute 3 — Multi-Step LangGraph Agent & HITL (`:8001/docs`):**
   - Run a multi-step query combining PDF table extraction + live Frankfurter FX conversion.
   - Run a sensitive action (`"Send compliance alert..."`) showing `awaiting_approval` pause -> approve via `/api/v1/agent/approve` -> inspect `/api/v1/agent/threads/{id}`.
4. **Minute 4 — Evaluation & Regression Gate (`:8002/`):** Show the Evaluation Dashboard comparing Baseline v1 (`50%`) vs Experiment v4 (`100%` accuracy, `0%` hallucination), and show `regression_gate.py` flagging P95 latency (`34.6s > 30s`).
5. **Minute 5 — Constrained Infra & Resilience:** Show `docker-compose.yml` network isolation (`db_net internal: true`), memory caps (`2,176 MB`), and `deploy.ps1` / `rollback.ps1`.

---

## 3. Final Technical Handoff Checklist

| Deliverable                         | Repository                               | Verification Evidence                                      | Status         |
| :---------------------------------- | :--------------------------------------- | :--------------------------------------------------------- | :------------- |
| Ingestion & Hybrid Retrieval API    | `enterprise-rag-engine`                  | Unit + Postgres integration tests + real PDF tests         | **Verified**   |
| Stateful LangGraph Agent & HITL     | `enterprise-agent-orchestrator`          | Unit + HITL SQLite + outage tests + live Swagger           | **Verified**   |
| Real-World Eval, OTel & Dashboard   | `ai-eval-observability`                  | 8-case live baseline/experiment + Dashboard `:8002` + Gate | **Verified**   |
| Constrained Infra, CI & Scripts     | `constrained-cloud-infra`                | Policy-as-Code `pytest` + Compose validation               | **Verified**   |
| Governance, Threat Model & Runbooks | `enterprise-governance-pack`             | PRD, SAD/DFDs, ADRs, STRIDE, Privacy, Runbooks             | **Complete**   |
| Unified Gateway, Auth & Customer UI | `enterprise-ai-platform` (**Project 6**) | Pending Stage 2 Integration                                | **Next Phase** |

### Pre-Production Sign-Off Notes

- **Before exposing beyond `127.0.0.1`:** Complete **Project 6** (JWT authentication, RBAC, TLS reverse proxy) and resolve external LLM PII data-egress requirements (DPA, redaction, or local model hosting).
- **Known Active SLO Gap:** P95 latency (`34.6s`) currently exceeds the `30s` target under free-tier reasoning LLM quotas; switch to a lower-latency non-reasoning model when moving to production SLA.
