# CON-ADR-007 — Memory Architecture

**ADR ID:** CON-ADR-007  
**Title:** Tiered Scoped Memory Model with Explicit Write Policies and Hybrid Retrieval  
**Status:** Proposed  
**Date:** 2026-12-15  
**Revision:** 1.2 (Hardened per `TASK 003B`: non-atomic multi-surface deletion via durable `MemoryDeletionJob`)  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §6  

---

## Context
Conductor must provide short-term working memory, shared execution context, and persistent long-term memory (`FR-020`–`FR-028`), while enforcing `PDEC-004` ("explicit, auditable, scoped, user-controlled") and preventing prompt-injection poisoning (`SEC-003`).

## Decision Drivers
- Strict isolation across `agent`, `run`, `workflow`, `project`, and `workspace` scopes.
- Provenance, trust tiering, versioning, TTL, and user deletion (`SEC-009`).
- Avoid forcing a separate standalone vector database in V1 unless justified.

## Options Considered
1. **Option A: Unified Relational Metadata + Hybrid Lexical/Vector Retrieval (`pgvector` in V1 PostgreSQL; SQLite FTS/in-memory cosine fallback in local dev) behind `MemoryBackend` Protocol.**
2. **Option B: Dedicated External Vector Database (Qdrant / Milvus / Pinecone) Mandatory in V1.**
3. **Option C: Unstructured Key-Value / Flat JSON File Memory Only.**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Relational + `pgvector` behind Protocol** | Hard scope/trust metadata filters execute **atomically in SQL** alongside vector similarity; single backup/ACID transaction with provenance & audit; zero extra V1 service. | `pgvector` scales comfortably to millions of chunks rather than billions. |
| **B: Dedicated Vector DB** | Extreme billion-scale ANN throughput. | Extra cluster service, eventual-consistency lag on deletions/permissions, and split backups in V1. |
| **C: Flat KV / Files** | Trivial to build. | Poor semantic retrieval (`FR-027`) and weak provenance/concurrency control. |

## Recommendation
Adopt **Option A**: Implement the tiered memory architecture (`COMP-08`) over `MemoryBackend` using PostgreSQL (`FTS` + `pgvector`) in V1 server deployments and SQLite FTS/local vector fallback in local dev, enforcing explicit `MemoryWritePolicy` gates before long-term persistence.

## Consequences
- No raw agent output becomes long-term memory automatically unless configured (`post_verification` or `approval_gated`).
- Every retrieval enforces mandatory scope + `trust_tier` + `deleted_at IS NULL` filtering before ranking and caches retrieved `memory_ids` for deterministic replay (`PDEC-004`).
- **Durable Multi-Surface Deletion (`CON-ARCH-001` §6.2):** Deletion across all 7 surfaces is **not** falsely assumed atomic in a single transaction. Instead, immediate primary tombstoning blocks all reads atomically, while a durable `MemoryDeletionJob` tracks asynchronous surface completion (`primary`, `embeddings`, `indexes`, `caches`, `replay_snapshots`, `artifacts`, `backups` expiry tracking) with per-surface retries and `AuditEvent` logging.

## Risks
- Embedding model changes invalidating vector space across upgrades. *Mitigation:* Record `embedding_model_id` and `embedding_dim` on each `MemoryRecord` to support background re-indexing.

## Reversal or Migration Strategy
`MemoryBackend` Protocol isolates retrieval/indexing; V2 deployments exceeding `pgvector` scale can plug in Qdrant/Milvus while keeping relational provenance as the system of record.
