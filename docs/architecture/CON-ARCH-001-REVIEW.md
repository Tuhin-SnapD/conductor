# CON-ARCH-001-REVIEW — Architecture Questions, Risks, and Approval Checklist

**Document ID:** CON-ARCH-001-REVIEW  
**Status:** Open for Architecture Review  
**Date:** 2026-12-15  
**Revision:** 1.2 (Updated per `TASK 003B`)  
**Reviewers:** ChatGPT (Technical Lead / Architecture Reviewer) & Tuhin (Project Owner)  
**Target Specifications:** [CON-DEC-001](../decisions/CON-DEC-001.md), [CON-ARCH-001](CON-ARCH-001.md), [CON-ADR-001](../adr/CON-ADR-001.md)–[CON-ADR-015](../adr/CON-ADR-015.md)

---

## Revision History

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-15 | Initial review questions, risk register, and ADR-001–014 approval checklist. |
| 1.1 | 2026-12-15 | Added runtime spike gate (`CON-ADR-003`), `CON-ADR-015`, `ARCH-INV-001`–`009` safety gates, and resolved initial JCS/SHA-256 & retention items. |
| 1.2 | 2026-12-15 | Updated per `TASK 003B`: added formal Architecture Review Finding Register (`REV-001`–`REV-010`), verified actual workspace/Git repository status, added `ARCH-Q-010`, and updated approval checklist for v1.2 specifications. |

---

## 1. Purpose

This document tracks architecture review findings, verified repository/environmental state, unresolved owner/reviewer decisions, risks, and the formal approval checklist required before authorizing the runtime technical spike or any implementation.

---

## 2. Verified Workspace & Repository Status (`TASK 003B` §2.I)

Directly inspected via local workspace & Git/GitHub CLI checks on 2026-12-15:
- **Current Repository Root:** `C:/Users/tuhin/OneDrive/Desktop/Conductor` *(note: approved relocation to `C:\dev\Conductor` per `PDEC-006` has NOT yet been executed on host)*.
- **Git Initialization Status:** Initialized (`HEAD` on `main`, initial commit `2da84b4`).
- **Configured Remotes:** `origin` -> `git@github.com:Tuhin-SnapD/conductor.git` (fetch & push).
- **Git Identity Availability:** Configured (`Tuhin-SnapD` / `67930437+Tuhin-SnapD@users.noreply.github.com`).
- **Authentication / Push Availability:** Verified (`gh auth status` active for `Tuhin-SnapD` with `repo` scope over SSH; `git ls-remote origin HEAD` succeeded).
- **Resolution of Historical Discrepancy:** `CON-RECON-001` accurately recorded an uninitialized empty directory prior to architecture authoring; Git and the `origin` remote were subsequently created per explicit user command before `CON-ARCH-002`/`TASK 003B`.

---

## 3. Architecture Review Finding Register (`TASK 003B`)

| Finding ID | Topic | Severity | Resolution Status | Source Sections | Summary of Resolution |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **REV-001** | **LLM Budget Double-Billing on In-Flight Crash** | Critical | `RESOLVED_IN_REV_1_2` | `CON-ARCH-001` §5.3 | Added `LLMReservation` (`BEFORE_SEND -> IN_FLIGHT -> UNCERTAIN_IN_FLIGHT -> RECONCILED | CONSERVATIVE_CHARGED`), retaining conservative cost charges on uncertain crashes instead of blindly releasing to `$0`. |
| **REV-002** | **Fencing Authority Across Custom & Temporal** | Critical | `RESOLVED_IN_REV_1_2` | `CON-ADR-003`, `CON-ADR-015`, `CON-ARCH-001` §4.4 | Unified DB-enforced monotonic `Task.fence_token` acquired inside both Custom claims and Temporal Activities; stale threads fail `WHERE fence_token = :ft` before external dispatch/commit. |
| **REV-003** | **External Operation Crash Windows (Case 1 & 2)** | High | `RESOLVED_IN_REV_1_2` | `CON-ARCH-001` §4.5, `CON-ADR-015` | Documented Case 1 (`DISPATCHED`, never sent) & Case 2 (sent, crash before persist), probe/idempotency rules, operator reconciliation, and safety-vs-liveness trade-off. |
| **REV-004** | **Runtime Matrix Gates, Hypotheses & Spike Criteria** | High | `RESOLVED_IN_REV_1_2` | `CON-ADR-003` v1.2, `CON-ARCH-001` §14.1 | Added 5 mandatory Pass/Fail gates (`GATE-1`–`5`), justified every weighted score as evidence vs. hypothesis, removed unsupported elimination/statistical claims, and defined `SPK-01`–`SPK-10`. |
| **REV-005** | **Durable Multi-Surface Memory Deletion** | High | `RESOLVED_IN_REV_1_2` | `CON-ARCH-001` §6.2, `CON-ADR-007` v1.2 | Replaced single-txn implication with immediate primary tombstone + durable `MemoryDeletionJob` tracking all 7 surfaces (`COMPLETED_PENDING_BACKUP_EXPIRY`). |
| **REV-006** | **State-Machine Unification & Duplicate §4.4** | Medium-High | `RESOLVED_IN_REV_1_2` | `CON-ARCH-001` §3.2, §4.1, §4.1.1, §4.9, §9.2 | Fixed duplicate §4.4 heading (`§4.9`), added authoritative transition tables for all 6 lifecycles, clarified forked live replay vs. read-only cached replay, and resolved `COMPENSATION_FAILED`. |
| **REV-007** | **V1 API & CLI Reconciliation Independence** | Medium-High | `RESOLVED_IN_REV_1_2` | `CON-ARCH-001` §10.2, §10.3 | Added `/v1/reconciliations/...` endpoints and `conductor reconcile list|inspect|resolve` CLI commands with optimistic `expected_op_status` & `Idempotency-Key`. |
| **REV-008** | **Queue/Outbox Role Split & Edit Binding & Isolation** | Medium | `RESOLVED_IN_REV_1_2` | `CON-ADR-006` v1.2, `CON-ADR-010` v1.2, `CON-ADR-014` v1.2, `CON-ARCH-001` §4.6, §8.1, §12 | Distinguished `TaskQueue`, `OutboxEvent`, `OutboxDispatcher`, and external brokers; clarified new grant/nonce for `approve_with_edits`; enforced `workspace_id` in `COMP-10` interfaces. |
| **REV-009** | **V1 Operational Console Priority Alignment** | Low-Medium | `OPEN_PENDING_DECISION` | `CON-PRD-001` §5.2, `CON-DEC-001` `PDEC-002` | Tracked as Proposed V1 `Should have` (`COMP-03`); awaiting owner sign-off in `ARCH-Q-001`. |
| **REV-010** | **Repository Status Verification** | Info | `RESOLVED_IN_REV_1_2` | `CON-ARCH-001` §1, `CON-ARCH-001-REVIEW` §2 | Verified actual Git state on `main` + `origin` (`Tuhin-SnapD/conductor`) without mutating branches/remotes. |

---

## 4. Unresolved Questions & Decisions Requiring Owner / Reviewer Input

| Question ID | Topic | Options / Impact | Decision Needed By |
| :--- | :--- | :--- | :--- |
| **ARCH-Q-001** | **V1 Operational Console Release Gate** | Promote read-only Operational Console (`COMP-03`) to V1 `Must have` vs. keep `Should have` behind CLI + REST API. | Tuhin / ChatGPT |
| **ARCH-Q-002** | **Tier 3 Sandbox Runtime on Windows Dev Hosts** | Confirm whether Docker Desktop / WSL2 is active locally for Tier 3 container sandboxes, or if MVP allows Tier 1/2 only with Tier 3 fail-closed when Docker is unavailable. | Tuhin |
| **ARCH-Q-003** | **Runtime Strategy Spike Authorization (`CON-ADR-003` v1.2)** | Separately authorize (or defer) the bounded non-production 5-day technical spike (`SPK-01`–`SPK-10`) comparing Prototype A (Custom DB+Outbox+Fencing) vs. Prototype B (Temporal Hybrid). | Tuhin / ChatGPT |
| **ARCH-Q-004** | **LLM First-Party Adapters vs. LiteLLM Core** | Confirm thin first-party adapters (`OpenAI-compatible`, `Anthropic`, `Gemini`, `Ollama`) + optional LiteLLM plugin vs. LiteLLM-first. | ChatGPT / Tuhin |
| **ARCH-Q-005** | **SQLite Local Profile & CI Postgres Matrix** | Confirm restricting SQLite WAL strictly to single-process `LocalRunner` dev/tests while mandating PostgreSQL CI integration tests for all `COMP-04`/`COMP-10` PRs. | ChatGPT |
| **ARCH-Q-006** | **V1 Secret Provider & API Key Rotation Defaults** | Confirm V1 secret provider scope (`env` + external non-repo config file) and `allow_self_approval` / rotation grace defaults. | Tuhin / ChatGPT |
| **ARCH-Q-007** | **Artifact Storage Abstraction in V1** | Confirm local filesystem `ArtifactStore` (`ARTIFACT_DIR`) for MVP/V1 single-node Compose, deferring S3/MinIO to V1+/V2. | ChatGPT / Tuhin |
| **ARCH-Q-008** | **`ReplayPolicyOverride` Authority in V1** | Confirm whether `ReplayPolicyOverride` is **disabled in V1 single-operator mode** (live replay over side effects always prompts HITL) or enabled with explicit single-operator confirmation + audit. | Tuhin / ChatGPT |
| **ARCH-Q-009** | **Privacy Hard-Purge vs. Audit Replay (`SEC-009`)** | Confirm `purge_mode=erasure` redacting historical `MemoryReadSnapshot`s and marking runs `REPLAY_UNAVAILABLE_REDACTED`. | Tuhin / ChatGPT |
| **ARCH-Q-010** | **Conservative Charge Heuristic for `UNCERTAIN_IN_FLIGHT` LLM Calls** | Confirm default conservative charge formula when provider usage lookup is unavailable (e.g., `input_token_cost + 100% of reserved_max_output_cost` vs. `50%` of max output cap). | ChatGPT / Tuhin |

---

## 5. Key Architectural & Operational Risks

| Risk ID | Description | Severity | Mitigation Proposed |
| :--- | :--- | :---: | :--- |
| **RISK-001** | **Custom Orchestration Complexity (`CON-ADR-003`):** Parallel barriers, lease fencing, and cancellation races. | High | Validate via `SPK-01`–`SPK-10` before locking runtime; enforce `ARCH-INV-001`–`004`. |
| **RISK-002** | **SQLite vs. PostgreSQL Parity (`CON-ADR-005`, `CON-ADR-007`):** SQLite lacks `SKIP LOCKED` and `pgvector`. | Medium-High | Strict single-process boundary for SQLite; mandatory Postgres CI suite. |
| **RISK-003** | **External Side-Effect Uncertainty (`CON-ADR-015`):** Case 1/Case 2 crashes on non-idempotent APIs. | High | Pre-dispatch `DISPATCHED`, `reconcile()` probes, `REQUIRES_RECONCILIATION` via API/CLI/Console. |
| **RISK-004** | **LLM Double-Billing on `IN_FLIGHT` Crash (`CON-ARCH-001` §5.3):** Provider bills crashed call before response persisted. | Medium-High | `BEFORE_SEND`/`IN_FLIGHT` `LLMReservation` + `CONSERVATIVE_CHARGED` retention before retry. |
| **RISK-005** | **OneDrive & Global Python Contamination (`CON-RECON-001`):** Local clone still at `OneDrive\Desktop\Conductor`; global Python polluted. | High | Relocate to `C:\dev\Conductor` (`PDEC-006`) before bootstrap; enforce `uv` `.venv` + `python`. |
| **RISK-006** | **Indirect Prompt Injection & Partial Deletion (`SEC-003`, `SEC-009`):** Untrusted inputs or partial external index failure. | High | Trust-tier tagging, deterministic `COMP-06` Policy Gateway, `MemoryDeletionJob` retries. |
| **RISK-007** | **Unverified Host Docker Daemon (`CON-RECON-001`):** Host Docker Engine inaccessible in sandbox. | Medium | Verify `docker info` / `docker compose version` directly on host before spike/Compose setup. |

---

## 6. Formal Approval Checklist

**Governance Rule:** Neither the 5-day technical spike nor production implementation may begin without explicit Project Owner approval.

### A. Architecture Baseline, Safety Invariants & Pre-Implementation Gates
- [ ] Approve [CON-DEC-001.md](../decisions/CON-DEC-001.md) (Product Baseline & Assumptions).
- [ ] Approve [CON-ARCH-001.md](CON-ARCH-001.md) v1.2 subsystem boundaries, unified 6-entity state machines (§4.1.1), `LLMReservation` (§5.3), `MemoryDeletionJob` (§6.2), and API/CLI reconciliation (§10.2).
- [ ] Approve safety invariants (`ARCH-INV-001`–`ARCH-INV-009`, `INV-REPLAY-01`–`04`).
- [ ] Resolve `ARCH-Q-001` through `ARCH-Q-010`.
- [ ] Authorize (separately) the bounded 5-day technical spike (`SPK-01`–`SPK-10`, `ARCH-Q-003`).
- [ ] Execute host relocation to `C:\dev\Conductor` (`PDEC-006`) and verify host Docker Engine availability outside sandbox.

### B. Architecture Decision Records (`Proposed` -> `Accepted` / `Rejected`)
- [ ] `CON-ADR-001` — Modular Monolith Core with Protocol-Separated Subsystems
- [ ] `CON-ADR-002` — Control Plane and Execution Plane Separation
- [ ] `CON-ADR-003` v1.2 — Workflow Runtime Strategy *(Approve Spike Gate; Defer Kernel Selection until Spike Evidence)*
- [ ] `CON-ADR-004` — Risk-Tiered Three-Level Agent Execution Isolation
- [ ] `CON-ADR-005` v1.1 — ACID Relational Persistence (PostgreSQL Prod / SQLite Single-Process Dev) + Artifact Store
- [ ] `CON-ADR-006` v1.2 — Transactional `TaskQueue` + `OutboxEvent` + `OutboxDispatcher` (Pluggable Broker)
- [ ] `CON-ADR-007` v1.2 — Tiered Scoped Memory Model & Durable 7-Surface `MemoryDeletionJob`
- [ ] `CON-ADR-008` — Conductor-Owned `LLMGateway` Protocol & Thin Adapters
- [ ] `CON-ADR-009` — Centralized Deny-by-Default Tool Policy Gateway
- [ ] `CON-ADR-010` v1.2 — Durable HITL Suspension with 9-Field JCS Hashing & Edited-Payload Grants
- [ ] `CON-ADR-011` — Code-First Python SDK + FastAPI `/v1` REST + SSE + React Operational Console
- [ ] `CON-ADR-012` — Correlated Internal Trace Store + OpenTelemetry OTLP Export
- [ ] `CON-ADR-013` — Progressive Deployment (`uv` Local -> Docker Compose -> K8s-Ready)
- [ ] `CON-ADR-014` v1.2 — Workspace-Scoped V1 Schema, API Key Hardening & V2 Multi-Tenancy
- [ ] `CON-ADR-015` v1.1 — External Side-Effect Execution, Unified DB Fencing & Reconciliation Protocol
