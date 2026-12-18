# Enterprise Governance & Customer Handoff Package (Project 5)

Comprehensive technical, security, and operational documentation preparing the four-service Enterprise AI Platform for customer engineering handoff and production integration.

## Document Index

| Document                                                                                  | Primary Audience         | Contents                                                                                 |
| :---------------------------------------------------------------------------------------- | :----------------------- | :--------------------------------------------------------------------------------------- |
| [`01_PRD.md`](docs/01_PRD.md)                                                             | Product & Stakeholders   | Problem statement, personas, functional requirements, measured SLOs, non-goals           |
| [`02_SYSTEM_ARCHITECTURE_AND_DATA_FLOW.md`](docs/02_SYSTEM_ARCHITECTURE_AND_DATA_FLOW.md) | Architects & Engineers   | Service topology, API contracts, 4 detailed Data Flow Diagrams (DFDs)                    |
| [`03_ADRS.md`](docs/03_ADRS.md)                                                           | Technical Leads          | `ADR-001` through `ADR-010` covering storage, ONNX, LangGraph, eval, and infra choices   |
| [`04_SECURITY_AND_THREAT_MODEL.md`](docs/04_SECURITY_AND_THREAT_MODEL.md)                 | AppSec & Security        | Security controls + STRIDE & AI prompt-injection threat model                            |
| [`05_PRIVACY_AND_LIMITATIONS.md`](docs/05_PRIVACY_AND_LIMITATIONS.md)                     | Compliance & Engineering | Data egress classification matrix, observed limitations, cost/perf trade-offs            |
| [`06_RUNBOOKS_AND_INCIDENT_RESPONSE.md`](docs/06_RUNBOOKS_AND_INCIDENT_RESPONSE.md)       | SRE & On-Call            | SEV levels, `X-Request-ID` triage, 6 concrete failure runbooks (`Exit 137`, `429`, etc.) |
| [`07_DEPLOYMENT_AND_MONITORING_GUIDE.md`](docs/07_DEPLOYMENT_AND_MONITORING_GUIDE.md)     | DevOps & Integrators     | Deploy/rollback workflow, Prometheus alerts, OpenAPI links                               |
| [`08_CUSTOMER_ONBOARDING_AND_HANDOFF.md`](docs/08_CUSTOMER_ONBOARDING_AND_HANDOFF.md)     | Customer Success & Leads | Day-1 onboarding steps, 5-min walkthrough script, final handoff sign-off                 |

## Related Platform Repositories

1. `enterprise-rag-engine` (Project 1 — Ingestion & Hybrid Retrieval)
2. `enterprise-agent-orchestrator` (Project 2 — LangGraph Agent & HITL)
3. `ai-eval-observability` (Project 3 — Real-World Eval, OTel & Dashboard)
4. `constrained-cloud-infra` (Project 4 — Resource-Capped Infra, CI/CD & Monitoring)
5. `enterprise-ai-platform` (Project 6 — Unified Gateway, Auth & Next.js Customer UI)
