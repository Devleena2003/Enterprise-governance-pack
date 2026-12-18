# Operational Runbooks, Troubleshooting & Incident Response

**Audience:** SREs, On-Call Engineers, Customer Support Engineering

---

## 1. Incident Severity & Response Procedure

| Severity             | Trigger Condition                                                                                                   | Target Ack        | Immediate Action                                                                     |
| :------------------- | :------------------------------------------------------------------------------------------------------------------ | :---------------- | :----------------------------------------------------------------------------------- |
| **SEV-1 (Critical)** | Both `:8000` & `:8001` down, database unreachable (`503`), or `HallucinationRateThresholdBreached` (`> 5%`) firing. | `15 min`          | Contain via `rollback.ps1` or disable external traffic; inspect `X-Request-ID` logs. |
| **SEV-2 (Degraded)** | `agent_api` degraded (`503` on `/health/ready`), Groq `429` rate limits, or `HighP95LatencySLO` (`> 30s`).          | `30 min`          | Switch fallback LLM model in `.env` or scale down concurrent uploads.                |
| **SEV-3 (Minor)**    | Single malformed PDF rejected (`422`), or `eval_dashboard` (`:8002`) unreachable.                                   | Next business day | Audit PDF via `inspect_pdf`; restart `eval_dashboard`.                               |

### Standard Incident Triage Flow

1. **Capture `X-Request-ID`:** Every response header and JSON error returns `X-Request-ID` (e.g., `req_43d220bd0a30`). Search both `agent_api` and `rag_api` logs for that exact ID:
   ```powershell
   docker compose logs --since 30m agent_api rag_api | Select-String "req_43d220bd0a30"
   ```
2. **Check Readiness Probes:**
   ```powershell
   curl.exe -i http://127.0.0.1:8000/health/ready
   curl.exe -i http://127.0.0.1:8001/health/ready
   ```
3. **Contain First, Debug Second:** If an incident started right after a new deployment, immediately roll back using `.\scripts\rollback.ps1` inside `constrained-cloud-infra`.
4. **Post-Incident:** Record root cause, affected metric, and regression test case inside `ai-eval-observability/docs/failure_analysis.md`.

---

## 2. Failure Scenarios & Operational Runbooks

### Runbook A: `rag_api` Exited With Code `137` (OOMKilled)

- **Symptom:** `docker ps -a` shows `Exited (137)`; `:8001/health/ready` returns `503 {"rag_engine": "unreachable"}`.
- **Root Cause:** `rag_api` exceeded its `1024M` RAM cap (common if `ENABLE_RERANKER=true` is enabled during large PDF ingestion/reranking).
- **Resolution:**
  1. Check container logs: `docker compose logs --tail=50 rag_api`.
  2. Verify `.env` / Compose has `ENABLE_RERANKER=false`, `EMBEDDING_THREADS=2`, `EMBEDDING_BATCH_SIZE=16`, and `MAX_UPLOAD_SIZE_MB=20`.
  3. Restart cleanly: `docker compose up -d rag_api`.
  4. Verify `docker stats --no-stream` shows `rag_api` well below `1024M` before resuming uploads.

### Runbook B: `rag_api /health/ready` Returns `503` (`database_unreachable` or `pgvector missing`)

- **Symptom:** `:8000/health/ready` returns `503`.
- **Resolution:**
  1. Check Postgres container health: `docker compose ps rag_postgres`.
  2. If Postgres restarted without `vector` extension:
     `docker exec -it infra_rag_postgres psql -U rag_user -d rag_db -c "CREATE EXTENSION IF NOT EXISTS vector;"`
  3. If schema tables are missing on a fresh volume, run `alembic upgrade head` inside `rag_api`.

### Runbook C: `agent_api` `ReadTimeout` Against Project 1 (or Stale Port Conflict)

- **Symptom:** `/api/v1/agent/run` returns `status="failed"` with `ReadTimeout` or `:8000` ignores new `.env` settings.
- **Resolution:**
  1. On Windows local dev, confirm you did not click inside a `uvicorn` terminal (QuickEdit mode freezes Python—press `Enter`).
  2. Check for duplicate listeners on `:8000`: `netstat -ano | findstr :8000` and stop stale PIDs or conflicting containers.
  3. Use `http://127.0.0.1:8000` (local dev) or `http://rag_api:8000` (Compose) instead of `localhost` to avoid IPv6 `::1` delays.

### Runbook D: Groq `429 rate_limit_exceeded` (TPM Limit Reached)

- **Symptom:** Logs show `Error code: 429` (`rate_limit_exceeded`), and `trace` shows `planner` status `"fallback"`.
- **Resolution:**
  1. Separate Agent and Eval Judge models across different Groq TPM buckets (e.g., `openai/gpt-oss-20b` in Project 2, `openai/gpt-oss-120b` in Project 3 with `JUDGE_PACE_SECONDS=4.0`).
  2. Alternatively, switch `.env` to **Google Gemini Free Tier** (`LLM_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/`) or local **Ollama** (`http://localhost:11434/v1`) and restart `agent_api`.

### Runbook E: Customer Reports Missing Data or `422 EMPTY_PDF_TEXT`

- **Symptom:** PDF upload fails with `422 EMPTY_PDF_TEXT` or queries miss table values.
- **Resolution:**
  1. Run dry-run audit: `python -m rag_engine.ingestion.inspect_pdf sample_data\<file>.pdf`.
  2. Inspect `empty_pages` and `tables_detected` in `sample_data/output/<file>_review.md`.
  3. If scanned/image-only, inform customer OCR pre-processing is required prior to ingestion.

### Runbook F: HITL `/approve` Returns `409 APPROVAL_NOT_PENDING` or `404 THREAD_NOT_FOUND`

- **Symptom:** Operator cannot resume a paused thread.
- **Resolution:**
  1. Inspect thread state via `GET /api/v1/agent/threads/{thread_id}`.
  2. Verify `approval_status == "pending"` (`409` means it was already approved/rejected or wasn't a sensitive action; `404` means `thread_id` does not exist or `agent_checkpoints.db` volume was wiped).
