# CON-ARCH-001-REVIEW — Architecture Questions, Risks, and Approval Checklist

**Document ID:** CON-ARCH-001-REVIEW  
**Status:** Open for Architecture Review  
**Date:** 2026-12-15  
**Reviewers:** ChatGPT (Technical Lead / Architecture Reviewer) & Tuhin (Project Owner)  
**Target Specifications:** [CON-DEC-001](../decisions/CON-DEC-001.md), [CON-ARCH-001](CON-ARCH-001.md), [CON-ADR-001](../adr/CON-ADR-001.md)–[CON-ADR-014](../adr/CON-ADR-014.md)

---

## 1. Purpose

This document consolidates open architectural questions, source-specification consistency checks, key technical/environmental risks, and the formal approval checklist required before transitioning Conductor from architecture to implementation planning and repository bootstrap.

---

## 2. Source Specification Consistency & Tension Check

No hard contradictions prevent architectural review, but **three specification tensions** require explicit owner/reviewer confirmation:

1. **V1 Operational Console Priority (`CON-PRD-001` §5.2 vs. `CON-DEC-001` `PDEC-002`):**
   - `CON-PRD-001` §5.2 listed Capability 19 (Visual workflow management) as **`Could have`** in V1.
   - `CON-DEC-001` (`PDEC-002`) established **"Operational console before visual drag-and-drop authoring"** for V1.
   - *Action Required:* Confirm whether the V1 Operational Console (run list, trace/timeline view, cost rollup, HITL approval inbox) is promoted to **Must have** or **Should have** in V1 GA, while keeping drag-and-drop authoring in V2.
2. **V1 Authentication & Multi-User Boundary (`CON-PRD-001` `ASSUMP-001` vs. `SEC-006`):**
   - Capability 20 (Multi-user and multi-workspace support) is **`Won't have in v1`**, yet `SEC-006` requires authenticated API endpoints and `FR-041` requires `actor_id` in approval audit logs.
   - *Proposed Resolution (`CON-ADR-014`):* V1 includes a minimal `IdentityContext` (scoped bearer API keys / local operator identity + `default` workspace) without full multi-user RBAC/OIDC until V2.
3. **Workspace Relocation Execution (`CON-RECON-001` & `PDEC-006`):**
   - `PDEC-006` approves relocating the workspace outside OneDrive to `C:\dev\Conductor`, but at inspection time `C:\dev\Conductor` did not yet exist (`False`) and the active workspace remains `C:\Users\tuhin\OneDrive\Desktop\Conductor`.
   - *Action Required:* Execute the directory move (`C:\Users\tuhin\OneDrive\Desktop\Conductor` -> `C:\dev\Conductor`) on the host **before** `git init`, `.venv` creation, or code scaffolding.

---

## 3. Unresolved Architectural Questions Requiring Resolution

| Question ID | Topic | Options / Impact | Owner / Reviewer Decision Needed |
| :--- | :--- | :--- | :--- |
| **ARCH-Q-001** | **V1 Operational Console Release Gate** | Promote read-only Operational Console (`COMP-03`) to V1 `Must have` vs. keep `Should/Could have` behind CLI + REST API. | Tuhin / ChatGPT |
| **ARCH-Q-002** | **Tier 3 Sandbox Runtime on Windows Dev Hosts** | `CON-RECON-001` could not verify Docker Engine daemon health inside the sandbox (`permission denied` on named pipe). Confirm whether Docker Desktop / WSL2 will be active for Tier 3 container sandboxes locally, or if MVP uses Tier 1/2 only with Tier 3 optional/fail-closed. | Tuhin |
| **ARCH-Q-003** | **Default Replay Semantics for Non-Idempotent Tools** | `CON-ARCH-001` §4.3 proposes `cached_replay` as default and mandatory HITL re-approval if `live_replay_from_checkpoint` crosses `high`/`critical` side-effect tools. Confirm no silent live re-execution of external writes is ever permitted. | Tuhin / ChatGPT |
| **ARCH-Q-004** | **LLM First-Party Adapters vs. LiteLLM Core** | `CON-ADR-008` recommends thin first-party adapters (OpenAI-compatible, Anthropic, Gemini, Ollama) with LiteLLM as an optional plugin. Confirm whether first-party adapter maintenance cost is acceptable vs. making LiteLLM the primary adapter. | ChatGPT / Tuhin |
| **ARCH-Q-005** | **SQLite Local Profile Parity Scope** | `CON-ADR-005` proposes PostgreSQL for V1 prod and SQLite WAL for zero-infra local dev/tests. Confirm whether `pgvector` semantic memory tests run against Dockerized PostgreSQL in CI while local SQLite uses lexical FTS + in-memory cosine fallback. | ChatGPT |
| **ARCH-Q-006** | **V1 Auth Token & Secret Provider Baseline** | Confirm V1 secret provider scope (`env` + local encrypted/dotenv-excluded config file) and API key auth format before implementing `COMP-12`. | Tuhin / ChatGPT |
| **ARCH-Q-007** | **Artifact Storage Abstraction in V1** | Confirm local filesystem artifact store (`ARTIFACT_DIR`) for MVP/V1 single-node Compose, deferring S3/MinIO object store adapter to V1+/V2. | ChatGPT / Tuhin |

---

## 4. Key Architectural & Operational Risks

| Risk ID | Description | Severity | Mitigation Proposed |
| :--- | :--- | :--- | :--- |
| **RISK-001** | **Custom Orchestration State-Machine Complexity (`CON-ADR-003`):** Race conditions in parallel fan-out/fan-in barrier joins, lease expirations, or pause/cancel races. | High | Atomic DB transitions (`COMP-10`), explicit state-machine invariants, deterministic barrier reducer, fault-injection test suite. |
| **RISK-002** | **SQLite vs. PostgreSQL Concurrency Divergence (`CON-ADR-005`, `CON-ADR-006`):** Code passing on SQLite could deadlock or behave differently under PostgreSQL `FOR UPDATE SKIP LOCKED`. | Medium-High | Restrict SQLite profile to local single-process/test mode; mandate PostgreSQL integration CI matrix for all PRs touching `COMP-10`/`COMP-04`. |
| **RISK-003** | **Indirect Prompt Injection via Tools & Memory (`SEC-003`, `PDEC-004`):** Untrusted web/repo/ticket data hijacking agent tool calls or poisoning long-term memory. | High | Trust-tier tagging, deterministic `COMP-06` Policy Gateway outside LLM space, `MemoryWritePolicy` gates (`post_verification` / `approval_gated`). |
| **RISK-004** | **OneDrive & Global Python Contamination (`CON-RECON-001`):** Developing in OneDrive locks `.git`/`.venv`/SQLite files; global Python 3.12 contains ~70 packages (`codemind`, `reconai`, etc.). | High | Relocate to `C:\dev\Conductor` (`PDEC-006`) before bootstrap; strictly mandate `uv` `.venv` isolation and `python` (never Windows Store `python3` alias). |
| **RISK-005** | **Denial-of-Wallet via Dynamic Loops/Fan-Out (`FR-011`, `FR-058`):** Unbounded supervisor replanning or parallel fan-out racing past budget caps. | Medium-High | Mandatory defaults for `max_steps`, `max_depth`, `max_subtasks`, `max_parallel_branches`, and atomic pre-flight budget reservation in `COMP-09`/`COMP-10`. |
| **RISK-006** | **Unverified Host Docker Daemon (`CON-RECON-001`):** Docker Desktop daemon connectivity and `docker compose` CLI plugin failed inside sandbox permissions. | Medium | Verify `docker info` and `docker compose version` directly on host shell outside sandbox prior to V1 Compose / Tier 3 sandbox setup. |

---

## 5. Formal Approval Checklist

**Governance Rule:** Implementation remains **BLOCKED** until all items below are reviewed and signed off by ChatGPT (Architecture Reviewer) and Tuhin (Project Owner).

### A. System Architecture & Governance
- [ ] Approve `CON-DEC-001` (Product Baseline & Assumptions).
- [ ] Approve `CON-ARCH-001` subsystem boundaries (`COMP-01`–`COMP-12`), Control/Execution plane split, and conceptual data model (`DIAG-01`–`DIAG-11`).
- [ ] Resolve `ARCH-Q-001` through `ARCH-Q-007` above.
- [ ] Confirm host workspace relocation to `C:\dev\Conductor` (`PDEC-006`) and host Docker verification prior to bootstrap.

### B. Architecture Decision Records (`Proposed` -> `Accepted` / `Rejected`)
- [ ] `CON-ADR-001` — Modular Monolith Core with Protocol-Separated Subsystems
- [ ] `CON-ADR-002` — Control Plane and Execution Plane Separation
- [ ] `CON-ADR-003` — Custom Conductor Orchestration Runtime Strategy
- [ ] `CON-ADR-004` — Risk-Tiered Three-Level Agent Execution Isolation
- [ ] `CON-ADR-005` — ACID Relational Persistence (PostgreSQL Prod / SQLite Dev) + Artifact Store
- [ ] `CON-ADR-006` — Transactional DB-Backed Task Queue & Outbox (Pluggable Broker)
- [ ] `CON-ADR-007` — Tiered Scoped Memory Model & Hybrid Retrieval (`pgvector`)
- [ ] `CON-ADR-008` — Conductor-Owned `LLMGateway` Protocol & Thin Adapters
- [ ] `CON-ADR-009` — Centralized Deny-by-Default Tool Policy Gateway
- [ ] `CON-ADR-010` — Durable HITL Suspension with Payload Hashing & Single-Use Grants
- [ ] `CON-ADR-011` — Code-First Python SDK + FastAPI `/v1` REST + SSE + React Console
- [ ] `CON-ADR-012` — Correlated Internal Trace Store + OpenTelemetry OTLP Export
- [ ] `CON-ADR-013` — Progressive Deployment (`uv` Local -> Docker Compose -> K8s-Ready)
- [ ] `CON-ADR-014` — Workspace-Scoped V1 Schema Enabling Non-Breaking V2 Multi-Tenancy
