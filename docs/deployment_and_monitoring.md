# Deployment, API Reference & Monitoring Guide

**Audience:** Platform Engineers, DevOps, Integrators

---

## 1. Deployment Guide (Constrained Stack)

### Prerequisites

- Docker Engine / Docker Desktop running
- Sibling repositories cloned side-by-side:
  `enterprise-rag-engine`, `enterprise-agent-orchestrator`, `ai-eval-observability`, `constrained-cloud-infra`

### Initial & Routine Deployment

```powershell
cd C:\Users\Devleena\Desktop\Projects\FDE\constrained-cloud-infra
Copy-Item .env.example .env   # First time only: populate POSTGRES_PASSWORD & LLM_API_KEY
.\scripts\deploy.ps1 -Tag v0.1.0
```

`deploy.ps1` runs Policy-as-Code `pytest` checks, validates Compose YAML, preserves `.last_good_tag`, builds/starts all 5 services, and verifies `/health/ready` (`:8000`, `:8001`) and `/health/live` (`:8002`) before printing `docker stats --no-stream`.

### Rollback Procedure

```powershell
.\scripts\rollback.ps1
# Or explicit tag:
.\scripts\rollback.ps1 -Tag v0.1.0
```

**Database Migration Rule:** Always author Alembic migrations using expand-and-contract (additive columns nullable or defaulted first) so rolling back an application container image never breaks queries against the database.

---

## 2. Monitoring & Alerting Guide

| Interface                    | URL                                         | What to Watch                                                                                                                                      |
| :--------------------------- | :------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Project 1 Readiness**      | `http://127.0.0.1:8000/health/ready`        | Postgres TCP + `pgvector` extension installed (`200` vs `503`).                                                                                    |
| **Project 2 Readiness**      | `http://127.0.0.1:8001/health/ready`        | Upstream `rag_engine` reachability + valid `LLM_API_KEY` (`200` vs `503`).                                                                         |
| **Evaluation Dashboard**     | `http://127.0.0.1:8002/`                    | Latest `Workflow Success`, `Recall@K`, `MRR`, `Hallucination Rate`, `P95 Latency`, Experiment History.                                             |
| **Prometheus UI & Alerts**   | `http://127.0.0.1:9090/targets` & `/alerts` | Confirm `ai_eval_dashboard` target is `UP`; watch `EvalDashboardDown`, `HighP95LatencySLO` (`>30s`), `HallucinationRateThresholdBreached` (`>5%`). |
| **Arize Phoenix (Optional)** | `http://127.0.0.1:6006/`                    | Waterfall OTel traces when `OTEL_EXPORTER_OTLP_ENDPOINT` is enabled.                                                                               |
| **Container RAM/CPU**        | `docker stats --no-stream`                  | Ensure `infra_rag_api` stays comfortably below `1024M` cap.                                                                                        |

---

## 3. Live API Documentation Reference

Each backend service auto-generates an OpenAPI 3.1 specification and interactive Swagger UI:

- **Ingestion & Retrieval Engine (P1):** `http://127.0.0.1:8000/docs` (`http://127.0.0.1:8000/openapi.json`)
- **Agent Orchestration Service (P2):** `http://127.0.0.1:8001/docs` (`http://127.0.0.1:8001/openapi.json`)
- **Eval & Prometheus Service (P3):** `http://127.0.0.1:8002/docs` & `/metrics`

All domain errors conform to the canonical envelope:
`{"error": {"code": "...", "message": "...", "request_id": "req_...", "details": {}}}`.
