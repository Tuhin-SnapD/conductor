# CON-ADR-003 — Workflow Runtime Strategy

**ADR ID:** CON-ADR-003  
**Title:** Custom Conductor Orchestration State-Machine Engine Over External Workflow Engines  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §4, §14.1  

---

## Context
Conductor requires sequential and parallel DAG execution, bounded supervisor/planner cycles, dynamic runtime sub-tasking, durable step checkpointing, human approval-with-edits (`PDEC-003`), token/cost budget enforcement, and explicit replay (`PDEC-004`). A foundational architectural decision is whether to build a custom Conductor orchestration runtime or adopt an existing workflow engine.

## Decision Drivers
- Support `PDEC-001` (code-first Python SDK) and `PDEC-003` (approval-gated suspension & payload modification).
- Avoid heavy cluster infrastructure dependencies in local dev & V1 (`NFR-010`, `CON-ADR-013`).
- Avoid external framework lock-in in an Apache-2.0 public platform (`PDEC-005`).
- Preserve clean deterministic vs. cached replay semantics (`PDEC-004`).

## Options Considered
1. **Option A: Custom Conductor State-Machine Orchestration Engine (`COMP-04`)** backed by durable transactional checkpoints and an abstract task queue.
2. **Option B: Temporal** (self-hosted Temporal Server + Python worker SDK).
3. **Option C: LangGraph** as the core orchestration engine.
4. **Option D: Celery / Prefect** as the core workflow engine.

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Custom Conductor Engine** | Exact fit for dynamic planner sub-DAGs, scoped shared context, cost caps, HITL payload-hash edits, and zero extra cluster ops in MVP/V1; zero lock-in. | Must design, test, and maintain state-machine transitions, lease recovery, and barrier joins ourselves. |
| **B: Temporal** | Battle-tested durability and timers at massive scale. | High operational tax (Temporal Server + DB + visibility store) for local/V1; replay-determinism rules complicate dynamic agentic graph mutations. |
| **C: LangGraph** | Fast agent graph prototyping. | Tight lock-in to LangChain/LangGraph state semantics; lacks native multi-worker queue leasing, policy gateway, and decoupled control plane. |
| **D: Celery / Prefect** | Mature task execution. | Celery lacks native DAG/HITL state machines; Prefect optimizes data pipelines rather than low-latency multi-agent turns and approval gates. |

## Recommendation
Adopt **Option A (Custom Conductor Orchestration Engine)** encapsulated behind an internal `OrchestrationEngine` service boundary.

## Consequences
- Conductor owns its canonical workflow graph IR, checkpoint format, failure taxonomy, and replay semantics (`CON-ARCH-001` §4).
- Requires rigorous state-machine and crash-recovery integration tests before MVP exit.

## Risks
- Subtle concurrency bugs in parallel barrier joins or lease expiration recovery. *Mitigation:* Keep state transitions atomic in `COMP-10` with optimistic concurrency/row locking and exhaustive fault-injection tests.

## Reversal or Migration Strategy
Keeping workflow definitions in a canonical graph IR (`WorkflowVersion`) and isolating `COMP-04` behind `RunCommand` / `OrchestrationDriver` interfaces allows swapping in a Temporal-backed driver in V2+ if extreme scale justifies it.
