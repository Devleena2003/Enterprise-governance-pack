# Data Privacy Matrix, Known Limitations & Cost-Performance Trade-Offs

**Audience:** Compliance/Privacy Officers, Customer Engineering Leads

---

## 1. Data Privacy & Egress Classification Matrix

| Data Asset                                      | Where Stored                                                     | Leaves Local Host?                                                  | Retention & Deletion                                                          | Enterprise Production Requirement                                                                                     |
| :---------------------------------------------- | :--------------------------------------------------------------- | :------------------------------------------------------------------ | :---------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| **Uploaded Raw PDFs**                           | Parsed in RAM; not persisted as raw files in Postgres.           | **No** (unless operator stores files in `sample_data/`).            | Discarded after HTTP upload completes.                                        | Encrypt temp/object storage if async S3 ingestion is added.                                                           |
| **Extracted Chunks & `384`-dim Vectors**        | `rag_postgres` (`document_chunks` table, `infra_pgdata` volume). | **No** (`fastembed` ONNX runs locally).                             | Removed atomically via `DELETE /api/v1/documents/{id}` (`ON DELETE CASCADE`). | Enable encryption at rest (EBS/RDS KMS) + tenant-scoped filtering (`Project 6`).                                      |
| **User Queries & Retrieved Excerpts (`top_k`)** | `agent_checkpoints.db` (`messages`) & JSON logs.                 | **Yes — sent over HTTPS to Groq/Gemini** when using cloud LLM APIs. | Persisted per `thread_id` in SQLite until cleared.                            | Use zero-retention enterprise LLM endpoints, PII masking before LLM calls, or local Ollama/vLLM for confidential PII. |
| **Evaluation Reports (`eval_*.json`)**          | `ai-eval-observability/reports/`                                 | **Yes (snippets sent to LLM Judge in `--judge` mode).**             | Local files; gitignored by default.                                           | Use synthetic/anonymized or approved benchmark datasets in CI.                                                        |

---

## 2. Known System Limitations (Observed & Documented)

1. **Scanned / Image-Only PDFs (and Hybrid Cover+Scan PDFs):**
   - Pure image PDFs fail cleanly (`422 EMPTY_PDF_TEXT`). However, hybrid PDFs with a digital cover title and scanned certificate pages (observed on `document_2.pdf`) pass `min_extracted_chars=30` while missing scanned pages.
   - _Mitigation:_ Audit new document templates with `python -m rag_engine.ingestion.inspect_pdf` before bulk onboarding; add OCR (`Tesseract`/`PaddleOCR`) for scanned workflows.
2. **Borderless-Row Tables Without `TOTAL` Rows:**
   - PyMuPDF `find_tables()` can pack multi-line borderless transactions into a single cell (observed on Standard Chartered PDF). When an explicit `TOTAL` row exists, the synthesizer reads it accurately (`fin_real_03` passed); if a 20+ page table has **no** `TOTAL` row, top-K retrieval (`top_k=5`) cannot aggregate every page.
   - _Scaling Path:_ Add a DuckDB/SQL table extraction store at ingestion time.
3. **Threshold Sensitivity Without Reranking (`MIN_VECTOR_SCORE=0.64`):**
   - With `ENABLE_RERANKER=false` for CPU latency (`448 ms` vs `9.8s`), `0.64` cleanly blocked unrelated Mars/Miami queries (`~0.56`) while keeping real financial pages (`0.66–0.79`). Heavily paraphrased valid queries scoring `0.60–0.63` may still be refused without a stronger reranker.
4. **End-to-End P95 Latency (`34,596 ms` vs `30,000 ms` SLO):**
   - Measured `eval_20261128_145930` achieved `100%` accuracy (`8/8`) and `0%` hallucination, but P95 latency breached `30s` due to `gpt-oss-20b` reasoning tokens and Groq free-tier pacing.
5. **Single-Host & Single-Tenant Stage 1 Scope:**
   - No Multi-AZ database failover or per-user auth until Stage 2 cloud migration / Project 6.

---

## 3. Cost vs. Performance Trade-Off Matrix

| Configuration Knob | Stage 1 Choice (`$0/mo`)                | Performance / Quality Impact                                                                 | Production Upgrade Option                                                                      |
| :----------------- | :-------------------------------------- | :------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------- |
| **LLM Provider**   | Groq Free Tier (`gpt-oss-20b` / `120b`) | `$0/mo`, `0 MB` local RAM; `P95 = 34.6s`, `8,000 TPM` cap.                                   | Dedicated non-reasoning fast model or metered API (`~$0.10–$1/1M` tokens) drops P95 to `< 4s`. |
| **Reranker**       | `ENABLE_RERANKER=false` default         | Saves `~9–20s` CPU latency and avoids table false vetoes; relies on `MIN_VECTOR_SCORE=0.64`. | Enable `BAAI/bge-reranker-base` on GPU or `t3.medium`+ for prose-heavy legal/policy corpora.   |
| **Hosting**        | Local Docker Compose (`2,176 MB` cap)   | `$0/mo`; single-node availability only.                                                      | AWS `t3.medium` (`~$33/mo`) or Managed ECS + RDS (`~$107+/mo`) for HA.                         |
