# CON-ADR-015 — External Side-Effect Execution, Lease Fencing, and Reconciliation Protocol

**ADR ID:** CON-ADR-015  
**Title:** Pre-Dispatch Operation Journaling, Authoritative DB Lease Fencing, and Reconciliation for External Side Effects  
**Status:** Proposed  
**Date:** 2026-12-15  
**Revision:** 1.1 (Hardened per `TASK 003B`)  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §4.4, §4.5, §7, [CON-ADR-003](CON-ADR-003.md)  

---

## Revision History

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-15 | Initial `ExternalOperation` pre-dispatch protocol and worker fencing ADR. |
| 1.1 | 2026-12-15 | Hardened per `TASK 003B`: documented Case 1 & Case 2 crash windows, explicit safety-vs-liveness trade-off, unified Conductor DB `fence_token` across Custom and Temporal prototypes, and API/CLI-first reconciliation independence. |

---

## Context

In distributed agent runtimes, two fundamental failure modes threaten external side effects (`external_write`, `financial`, `destructive`, `local_write`):
1. **Crash Windows Around Network Dispatch:** A worker may crash after committing `DISPATCHED` but before sending the network packet (**Case 1**), or after the external provider executes the request (email sent / payment captured) and before Conductor persists the result (**Case 2**).
2. **Stale Worker / Stale Temporal Activity Execution:** Whether using a custom DB queue or Temporal Activities (`CON-ADR-003`), a worker/activity experiencing a timeout, GC stall, or network partition may continue executing after a replacement attempt has started. Temporal's internal activity attempt management does **not** automatically protect Conductor's database or prevent stale external dispatches.

## Decision Drivers
- Guarantee **exactly-once internal state transitions** via ACID transactions and monotonic fencing tokens (`ARCH-INV-001`–`004`).
- Prevent blind duplicate re-execution of non-idempotent external operations (`FR-048`, `ARCH-INV-005`).
- Explicitly reject false claims of universal exactly-once external side effects without downstream provider idempotency guarantees.
- Ensure reconciliation works cleanly via REST API and CLI without depending on the V1 Operational Console (`COMP-03`).

## Options Considered
1. **Option A: Durable `ExternalOperation` Lifecycle (`PREPARED -> APPROVED -> DISPATCHED -> SUCCEEDED | FAILED | OUTCOME_UNKNOWN -> REQUIRES_RECONCILIATION | CANCELLED`) + Authoritative Conductor DB `fence_token` + API/CLI Reconciliation.**
2. **Option B: Best-Effort Tool Execution with Automatic Retry on Timeout/Crash.**
3. **Option C: Distributed 2PC / XA Across External Third-Party APIs.**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Pre-Dispatch `ExternalOperation` + DB Fencing + Reconciliation** | Eliminates silent double-dispatch on post-send crash; blocks stale workers/Temporal activities before DB or network commit; separates internal state durability from external provider semantics. | Trades automatic liveness for safety on non-idempotent post-dispatch crashes (requires probe or API/CLI reconciliation); adds pre-dispatch DB write. |
| **B: Automatic Retry Everything** | High liveness on pre-send crashes. | Unacceptable duplicate emails, duplicate tickets, and double charges on Case 2 crashes. |
| **C: Distributed 2PC** | Theoretical atomicity. | Infeasible across external HTTP/SaaS/SMTP providers lacking XA/2PC support. |

## Recommendation
Adopt **Option A**:
1. **Unified Fencing Authority (`CON-ADR-003`):** Every task attempt (whether claimed from `TaskQueue` or started as a Temporal Activity) acquires a database-incremented `Task.fence_token` before running. Every `ExternalOperation` mutation, checkpoint commit, and budget settlement verifies `WHERE task_id = :id AND fence_token = :ft`.
2. **Pre-Dispatch Journaling & Deterministic Idempotency Key:** `ExternalOperation` transitions to `DISPATCHED` (storing `idempotency_key = SHA-256(workspace_id | run_id | task_id | op_id | tool_version | canonical_args_sha256)`, `fence_token`, and `dispatched_at`) **before** any outbound network call.
3. **Crash Window Resolution (Case 1 & Case 2):**
   - Because Conductor cannot distinguish **Case 1** (`DISPATCHED` committed, packet never sent) from **Case 2** (external call succeeded, crash before result persisted) solely from local DB state, both enter `DISPATCHED -> OUTCOME_UNKNOWN`.
   - Automated `reconcile()` probes resolve confirmed providers (`NOT_FOUND` -> retry eligible via new attempt or idempotency key; `CONFIRMED` -> `SUCCEEDED` without re-dispatch).
   - Tools with `supports_provider_idempotency_key=true` and `idempotent=true` may safely retry with the identical `idempotency_key`.
   - Uncertain non-idempotent operations without probe confirmation enter `REQUIRES_RECONCILIATION` for API/CLI/Console operator verification (`confirm_succeeded` advances workflow without re-dispatching; `confirm_failed` / `authorize_retry_new_op` proceeds safely).
4. **Safety vs. Liveness Trade-Off:** Pre-dispatch journaling explicitly prioritizes **safety against duplicate external side effects** over automatic liveness in rare mid-dispatch crashes on non-idempotent tools.

## Consequences
- `WorkflowRun`, `Task`, `AgentInstance`, and `ExternalOperation` share aligned `REQUIRES_RECONCILIATION` and `CANCELLING` semantics (`CON-ARCH-001` §4.1).
- Reconciliation is first-class in REST API (`/v1/reconciliations/...`) and CLI (`conductor reconcile ...`).

## Risks
- False-positive `REQUIRES_RECONCILIATION` pauses on Case 1 pre-send crashes for tools lacking read-back probes. *Mitigation:* Minimize code between the `DISPATCHED` commit and socket send, and encourage `reconcile()` probes / provider idempotency keys on adapters.

## Reversal or Migration Strategy
`ExternalOperation` and `fence_token` invariants sit in `COMP-06` and `COMP-10` and apply identically under both Custom and Temporal Hybrid runtimes (`CON-ADR-003`).
