# CON-ADR-006 — Event and Queue Architecture

**ADR ID:** CON-ADR-006  
**Title:** Transactional DB-Backed Task Queue & Outbox for MVP/V1 with Pluggable Broker Adapter  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §2.3, §13, §14.2  

---

## Context
Conductor requires asynchronous task dispatch across worker slots, parallel branch execution, lease-based crash recovery, and live SSE event streaming (`FR-014`, `FR-016`, `FR-068`). Adding Redis, RabbitMQ, or Kafka as mandatory Day-1 infrastructure conflicts with `CON-RECON-001` (no standalone Redis/brokers installed locally) and V1 operational simplicity.

## Decision Drivers
- Eliminate dual-write bugs between checkpoint commits and task queue publishing.
- Minimize required runtime services for MVP and V1 self-hosted deployments (`NFR-010`).
- Support seamless migration to dedicated brokers (Redis Streams / NATS) at high throughput (`NFR-003`).

## Options Considered
1. **Option A: Transactional DB-Backed Task Queue (`SKIP LOCKED` / leased rows) + Append-Only `ExecutionEvent` Log behind `TaskQueue` & `EventBus` Protocols** *(with optional Redis Streams adapter in V1+/V2)*.
2. **Option B: Mandatory Redis + ARQ / Celery Broker from MVP.**
3. **Option C: Kafka / NATS JetStream from V1.**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: DB-Backed Queue + Outbox** | **Atomic** checkpoint + enqueue in one transaction (zero lost tasks); zero extra broker service in MVP/V1; easy lease visibility & DLQ queries. | Polling/NOTIFY latency slightly higher than in-memory broker; saturates DB above thousands of tasks/sec. |
| **B: Mandatory Redis** | Fast sub-ms push/pop and pub/sub. | Dual-write risk (checkpoint committed, Redis publish fails) unless paired with outbox anyway; extra service for every local user. |
| **C: Kafka / NATS** | High-throughput event streaming. | Heavy operational complexity unjustified for V1 LLM-bound workloads (where LLM calls take seconds, not microseconds). |

## Recommendation
Adopt **Option A**: DB-backed leased task queue + transactional `ExecutionEvent` table for MVP/V1 (using PostgreSQL `LISTEN/NOTIFY` + fallback poll in prod, async in-memory signal + SQLite in local mode), cleanly abstracted behind `TaskQueue` and `EventStream` interfaces.

## Consequences
- Every state change and spawned child task commits atomically with zero phantom or orphaned jobs.
- SSE streams tail `ExecutionEvent` rows by monotonic `seq_no` with trivial `Last-Event-ID` resume.

## Risks
- DB polling load if worker count grows very large in V2. *Mitigation:* Use `LISTEN/NOTIFY` wakeup in PostgreSQL and swap in a Redis Streams / NATS `TaskQueue` adapter when throughput benchmarks justify it.

## Reversal or Migration Strategy
Because `COMP-04` and workers interact solely through `TaskQueue` and `EventStream` Protocols, enabling Redis Streams for high-frequency dispatch requires only an adapter configuration change.
