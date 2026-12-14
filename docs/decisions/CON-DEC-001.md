# CON-DEC-001 — Approved Product Decision Record

**Document ID:** CON-DEC-001  
**Status:** Accepted (Product Baseline)  
**Date:** 2026-12-15  
**Authority:** Tuhin (Project Owner)  
**Inputs:** `CON-RECON-001`, `CON-PRD-001`  
**Related Specifications:** [CON-ARCH-001](../architecture/CON-ARCH-001.md), [CON-ARCH-001-REVIEW](../architecture/CON-ARCH-001-REVIEW.md)

---

## 1. Purpose

This document records the approved product baseline decisions made by the Project Owner (Tuhin) following review of `CON-PRD-001 — Conductor Product Requirements Document`. It serves as the binding product decision bridge between `CON-PRD-001` and the architecture specification (`CON-ARCH-001` and `CON-ADR-001` through `CON-ADR-014`).

---

## 2. Approved Product Decisions

| Decision ID | Topic | Approved Direction | PRD Reference | Architectural Impact |
| :--- | :--- | :--- | :--- | :--- |
| **PDEC-001** | **Authoring Paradigm** | **Code-first with API/SDK-first support.** Workflows, agents, tools, and policies are authored primarily in typed Python via the Conductor SDK and exposed cleanly via REST APIs; declarative serialization (JSON/YAML) may act as an interchange/snapshot format rather than the primary authoring language. | `CON-PRD-001` §16.2 #2, `FR-066`–`FR-069`, `UX-001` | Requires an ergonomic Python SDK with typed contracts, deterministic graph/step registration, and programmatic workflow submission over REST API (`CON-ADR-011`). |
| **PDEC-002** | **V1 Control Plane UI Scope** | **Operational console before visual drag-and-drop authoring.** V1 focuses on operational observability and governance (run list, trace/timeline inspection, cost breakdown, HITL approval inbox, pause/cancel controls). Interactive drag-and-drop workflow authoring remains deferred to V2. | `CON-PRD-001` §5.2 #19, §15, §16.2 #3, `FR-070`–`FR-073`, `UX-005` | Control plane UI is strictly a thin presentation client consuming the REST API and SSE event stream; zero orchestration state resides in the UI (`CON-ADR-002`, `CON-ADR-011`). |
| **PDEC-003** | **Default Autonomy Model** | **Approval-gated execution (`Level 2`) by default.** Agents may execute read-only (`low`) and explicitly scoped local sandbox (`medium`) actions within budgets, but consequential external, destructive, financial, or IAM mutations pause for human-in-the-loop approval unless explicitly overridden by a bounded policy. | `CON-PRD-001` §10.1–10.2, §16.2 #4, `FR-033`–`FR-041`, `SEC-002`, `SEC-005` | Policy Gateway must sit deterministically in front of every tool invocation (`DENY`, `ALLOW`, `REQUIRE_APPROVAL`), and the runtime must support durable suspension at approval gates (`CON-ADR-009`, `CON-ADR-010`). |
| **PDEC-004** | **Replay & Memory Governance** | **Explicit, auditable, scoped, user-controlled.** Neither replay nor long-term memory persistence happens silently or promiscuously. Replay modes (cached vs. live re-execution) must be explicitly selected and audited; long-term memory writes require explicit scopes, provenance, trust tiers, retention/deletion controls, and write-policy enforcement. | `CON-PRD-001` §7, §8, §16.2, `FR-024`–`FR-028`, `FR-049`, `SEC-008`, `SEC-009` | Requires separate run/short-term/long-term memory tiers, trust-level tagging against prompt injection, user-initiated deletion/redaction, and explicit replay mode contracts (`CON-ADR-005`, `CON-ADR-007`). |
| **PDEC-005** | **Open-Source License** | **Apache License 2.0.** Conductor is a public open-source project licensed under Apache-2.0. | `CON-PRD-001` §16.2 #6, `CON-RECON-001` | Requires dependency license compatibility verification (avoiding incompatible copyleft runtime dependencies in core packages), `LICENSE` + `NOTICE` files at repo bootstrap, and contributor IP clarity. |
| **PDEC-006** | **Workspace Location** | **Relocate outside OneDrive; target `C:\dev\Conductor`.** *(Approved direction; relocation may not yet be executed—do not move files automatically.)* | `CON-PRD-001` §16.1 #2, §16.2 #5, `CON-RECON-001` §8, `UX-006` | Eliminates OneDrive file-locking and sync churn for `.git`, `.venv`, SQLite/local test artifacts, and `node_modules`. Documentation/tooling must assume isolated local paths outside cloud-synced folders. |

---

## 3. Baseline Assumptions & Deferred Product Questions

### 3.1 Baseline Assumptions Carried Forward (From `CON-PRD-001`)
- **`ASSUMP-001` — V1 Tenancy Model:** V1 targets single-operator or single-team self-hosted deployment (`workspace_id` / `owner_id` scoping included in data models as forward compatibility), while full multi-user RBAC, SSO, and multi-tenant isolation ship in V2 (`CON-PRD-001` §5.1, `FR-076`). *Note: Re-flagged in `CON-ARCH-001-REVIEW.md` for explicit confirmation if V1 requires multi-user auth.*
- **`ASSUMP-002` — Python 3.12+ Primary Runtime:** Core orchestration, SDK, and backend services target Python `3.12+` using isolated project virtual environments (`uv`), consistent with `CON-RECON-001` (`Python 3.12.10`, `uv 0.13.13`).

### 3.2 Product Clarifications Still Tracked for Architecture Review
While the six core decisions above unlock architecture design, the following edge-case nuances remain open for owner/reviewer confirmation in `CON-ARCH-001-REVIEW.md`:
1. **V1 Auth Baseline:** In V1 single-team self-hosted mode, is single-API-key / local-admin authentication sufficient, or does V1 require multi-user login accounts even before full V2 workspace RBAC?
2. **V1 Operational Console Delivery Gate:** Confirm whether the V1 operational console (`PDEC-002`) is **Must have** for V1 GA or **Should/Could have** behind the REST API + CLI.
3. **Default Replay Mode for Side-Effecting Tools:** Confirm that default checkpoint replay uses recorded tool outputs (`cached_replay`) and forbids automatic re-execution of `external_write` / `financial` / `destructive` tools unless explicitly overridden.
4. **Workspace Relocation Execution:** Confirm when the repository will be moved from `C:\Users\tuhin\OneDrive\Desktop\Conductor` to `C:\dev\Conductor` prior to Git initialization and bootstrap.

---

## 4. Governance Rule

All architectural proposals in `CON-ARCH-001.md` and `CON-ADR-001.md`–`CON-ADR-014.md` are **Proposed** and trace back to `CON-PRD-001` and `PDEC-001`–`PDEC-006`. No code or infrastructure implementation may begin until `CON-ARCH-001` and its ADRs are reviewed and approved by the Project Owner.
