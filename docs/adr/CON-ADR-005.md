# CON-ADR-005 — Persistence Strategy

**ADR ID:** CON-ADR-005  
**Title:** ACID Relational Store + Append-Only Event Log + Blob Artifact Store (PostgreSQL Prod / SQLite Local Dev Profile)  
**Status:** Proposed  
**Date:** 2026-12-15  
**Revision:** 1.1 (Hardened per `CON-ARCH-002`: strict SQLite single-process boundary & retention split)  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §9, §14.2  

---

## Context
Conductor persists relational catalog entities, atomic workflow checkpoints, ordered execution events, cost ledgers, immutable audit trails, and large artifacts (diffs, datasets, long tool outputs) (`FR-023`, `FR-042`, `NFR-002`). Meanwhile, `CON-RECON-001` shows the local Windows host has no standalone PostgreSQL installed on `PATH` and Docker daemon access was unverified in sandbox.

## Decision Drivers
- Transactional ACID consistency across run state updates, checkpoint writes, and task enqueueing (`NFR-002`).
- Zero-friction local developer startup and fast CI testing (`NFR-010`).
- Separation of multi-MB artifacts from hot transactional state rows.

## Options Considered
1. **Option A: SQLAlchemy 2 + Alembic Relational Core (PostgreSQL for V1 Server; SQLite Dev/Test Profile) + Local/S3-Compatible Artifact Store.**
2. **Option B: PostgreSQL Only (Mandatory for all local dev & unit tests).**
3. **Option C: Document / NoSQL Store (MongoDB) + Separate Relational Ledger.**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: PostgreSQL (Prod) + SQLite (Local Dev) + Artifact Store** | ACID checkpoints + transactional outbox; SQLite enables instant zero-infra `pytest` and local SDK runs; large blobs offloaded cleanly. | Must avoid Postgres-only SQL dialects in core queries (or test dual-profile CI matrix) so SQLite and Postgres behave identically. |
| **B: PostgreSQL Only** | Single dialect to maintain (`SKIP LOCKED`, `pgvector`, JSONB). | Blocks zero-Docker local onboarding (`CON-RECON-001`) and slows lightweight unit tests. |
| **C: Document Store** | Flexible JSON state. | Weak multi-entity transactional guarantees for approval locks, budgets, and relational RBAC/audit. |

## Recommendation
Adopt **Option A**: PostgreSQL as the primary V1 production store, SQLite (WAL mode) as an officially supported single-process local dev/test profile via SQLAlchemy 2 repositories, plus a pluggable `ArtifactStore` (local filesystem in MVP/V1, S3-compatible object storage optional in V1+/V2).

## Consequences
- Core persistence uses repository interfaces in `COMP-10` with Alembic schema migrations.
- `WorkflowRun` checkpoints store lightweight state + artifact URIs rather than raw multi-MB tool payloads.

## Risks
- Behavioral divergence between SQLite locking and PostgreSQL `FOR UPDATE SKIP LOCKED`. *Mitigation:* Run integration tests against both SQLite (fast CI) and containerized PostgreSQL (PR/release CI).

## Reversal or Migration Strategy
Because `COMP-10` hides ORM models behind repository interfaces, migrating between storage engines or splitting the Event Log into a dedicated store in V2 requires no orchestration logic changes.
