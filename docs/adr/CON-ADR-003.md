# CON-ADR-003 — Workflow Runtime Strategy

**ADR ID:** CON-ADR-003  
**Title:** Workflow Runtime Strategy: Custom Engine vs. Temporal vs. LangGraph vs. Hybrid Architecture  
**Status:** Proposed (Pending Owner-Authorized Technical Spike & Final Selection)  
**Date:** 2026-12-15  
**Revision:** 1.2 (Hardened per `TASK 003B`)  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §4, §14.1, [CON-ADR-015](CON-ADR-015.md)  

---

## Revision History

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-15 | Initial proposed recommendation for Custom Conductor State-Machine Engine. |
| 1.1 | 2026-12-15 | Added Hybrid option, 15-dimension evaluation, weighted matrix, license vs. lock-in analysis, and spike proposal. |
| 1.2 | 2026-12-15 | Hardened per `TASK 003B`: added mandatory Pass/Fail gates (including Apache-2.0 gate), justified each weighted score (evidence vs. engineering hypothesis), removed unsupported elimination/statistical-closeness claims, unified Conductor DB fencing authority across Custom and Temporal prototypes, and specified measurable spike exit criteria. |

---

## Context

Conductor requires durable workflow execution, crash recovery, dynamic supervisor/planner sub-DAG mutation, long-lived human-in-the-loop (HITL) suspension with JCS payload-hash-bound edits (`PDEC-003`), parallel fan-out/fan-in, worker leasing, explicit replay governance (`PDEC-004`), atomic budget reservation, and zero-friction local Python SDK development (`PDEC-001`, `NFR-010`).

---

## Decision Drivers & Mandatory Gates

### Mandatory Pass/Fail Gates (`GATE-1` through `GATE-5`)
Any candidate runtime **must** satisfy all mandatory gates (either natively or via bounded Conductor domain layers without architectural contradiction) to advance to production adoption:

| Gate ID | Mandatory Capability | Pass / Fail Criterion |
| :--- | :--- | :--- |
| **GATE-1** | **Apache-2.0 License Compatibility (`PDEC-005`)** | Core runtime dependencies must use Apache-2.0-compatible OSS licenses (e.g., Apache-2.0, MIT, BSD) with zero copyleft contamination. |
| **GATE-2** | **Authoritative Fencing & Side-Effect Safety (`FR-048`, `CON-ADR-015`)** | Runtime must support Conductor's database-enforced monotonic `fence_token` and `ExternalOperation` pre-dispatch state machine so stale workers/activities cannot commit stale state or double-dispatch non-idempotent tools. |
| **GATE-3** | **Approval Suspension & Cryptographic Edits (`PDEC-003`, `FR-037`–`FR-039`)** | Suspended workflows must hold zero active compute while waiting, bind decisions to 9-field RFC 8785 JCS SHA-256 hashes, and re-validate edited arguments before resuming. |
| **GATE-4** | **Atomic Pre-Dispatch Budget Control (`FR-058`, `ARCH-INV-009`)** | Concurrent parallel steps must enforce atomic `reserved_cost_usd` + `spent_cost_usd` caps before invoking external LLM providers. |
| **GATE-5** | **Explicit Audit Replay Separation (`PDEC-004`)** | User-triggered `cached_replay` must execute without calling external tools/LLMs, and `live_replay_from_checkpoint` must re-authorize consequential side effects. |

### Desirable Capabilities (`D`)
- **D-1:** Zero-cluster local Python `3.12+` (`uv`) developer experience (`NFR-010`).
- **D-2:** Minimal V1 self-hosted operational footprint (`CON-ADR-013`).
- **D-3:** Low architectural lock-in to third-party frameworks.
- **D-4:** Sustainable long-term testing and maintenance burden.

---

## Options Considered

1. **Option 1: Custom Conductor Orchestration Engine (`COMP-04`)**  
   Conductor implements its own state-machine scheduler, DAG/task engine, monotonic `fence_token` worker leasing, and transactional DB outbox/checkpoint store behind an internal `ExecutionKernel` Protocol.
2. **Option 2: Temporal Pure (Self-Hosted Temporal Server + Temporal Python SDK)**  
   Workflows are authored/compiled directly as Temporal `@workflow.defn` code; LLM calls and tools run as Temporal Activities; approvals arrive via Temporal Signals/Updates.
3. **Option 3: LangGraph with Durable Execution Layer**  
   LangGraph manages agent state graphs and cyclic loops backed by its PostgreSQL/SQLite checkpointer and worker/server runtime.
4. **Option 4: Hybrid Architecture (Temporal Durable Execution Kernel + Conductor Domain Plane)**  
   Conductor owns the Python SDK, canonical graph IR, Policy Gateway (`COMP-06`), `ExternalOperation` & Budget Ledger (`COMP-10`), Approval/JCS Store (`COMP-07`), Memory (`COMP-08`), and LLM Gateway (`COMP-09`). Temporal executes a generic deterministic *DAG-interpreter Workflow* handling timers, retries, and Activity scheduling, while Conductor enforces database `fence_token` ownership inside every Activity (`§Fencing Authority`).

---

## Fencing Authority Across Both Viable Prototypes (Custom vs. Temporal Hybrid)

**Critical Invariant:** Temporal's internal activity attempt tracking and heartbeat timeouts govern *when Temporal schedules a replacement Activity*, **not** atomic consistency inside Conductor's PostgreSQL database. A stalled Temporal Activity (e.g., blocked in synchronous I/O or unaware of cancellation) can still attempt database writes or outbound tool calls after Temporal times it out.

Therefore, **both Option 1 (Custom) and Option 4 (Hybrid)** use one unified, database-authoritative Conductor fencing mechanism:

| Layer | Option 1 (Custom Engine) | Option 4 (Hybrid Temporal Kernel) |
| :--- | :--- | :--- |
| **Runtime Dispatch Ownership** | Conductor `TaskQueue` claims row via `FOR UPDATE SKIP LOCKED` with `lease_expires_at`. | Temporal Server schedules Activity (`activity_id`, `attempt`) onto worker task queue. |
| **Authoritative Conductor Ownership** | Same atomic claim increments `Task.fence_token = fence_token + 1` in `COMP-10`. | First DB call inside the Temporal Activity (`acquire_fencing_token(task_id, temporal_attempt_id)`) atomically increments `Task.fence_token = fence_token + 1` in `COMP-10` and binds `active_attempt_id`. |
| **Stale Worker / Activity Rejection** | Every `ExternalOperation`, `Checkpoint`, `LLMReservation`, and `TaskResult` commit asserts `WHERE task_id = :id AND fence_token = :ft`. | Identical SQL guard `WHERE task_id = :id AND fence_token = :ft` rejects any lingering Temporal Activity from a timed-out attempt (`StaleFenceTokenError`) **before** any external dispatch or checkpoint write. |
| **Pre-Dispatch External Guard** | `ExternalOperation` transitions to `DISPATCHED` with `fence_token` *before* network send. | Same: Activity transitions `ExternalOperation` to `DISPATCHED` with `fence_token` *before* network send. |

---

## Detailed 15-Dimension Evaluation

| Dimension | Option 1: Custom Engine | Option 2: Temporal Pure | Option 3: LangGraph (Durable) | Option 4: Hybrid (Temporal Kernel + Conductor Plane) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Durable Execution Guarantees** | Achievable via ACID checkpoints + outbox (`CON-ADR-005`/`006`), but durability correctness rests on Conductor's own implementation. | High: event-sourced workflow history and durable timers are Temporal's core design. | Moderate: superstep checkpoints persist graph state, but OSS checkpointer lacks multi-worker outbox and lease recovery. | High in server mode via Temporal history; `LocalRunner` mode must preserve behavioral parity. |
| **2. Crash Recovery** | Must implement lease expiry, `fence_token` increments, outbox relay, and `ExternalOperation` recovery explicitly. | High for workflow state; still requires Conductor's `ExternalOperation` protocol for external tool crash windows (`CON-ADR-015`). | Weak-Moderate: resumes supersteps, but multi-worker task claiming and crash-window tool protection must be built externally. | High for workflow recovery; Conductor enforces `ExternalOperation` + `fence_token` on DB/tool boundaries. |
| **3. Dynamic Graph Mutation** | Native: planner/supervisor sub-tasks are rows in `Task` DAG with explicit depth and budget bounds. | Constrained: deterministic workflow replay forbids arbitrary unlogged mutations; requires a generic Activity-driven interpreter pattern. | High for cyclic Python state graphs (`Send` / conditional edges). | Good via deterministic DAG-interpreter Workflow interpreting Activity-generated plan rows. |
| **4. Human Approval Suspension** | Native: `WAITING_APPROVAL` persists in DB at zero worker compute. | Native: `workflow.wait_condition()` + Signals/Updates persist across months at zero worker compute. | Supported (`interrupt()`), though approval inbox indexing, TTL expiry, and audit must be built in Conductor. | Native: Temporal waits on Signal/Update while `COMP-07` owns `ApprovalRequest` state & TTL. |
| **5. Approval-with-Edits** | Native: `COMP-07`/`COMP-06` re-validate edited args, re-hash JCS, and resume cleanly. | Supported via Temporal Update handler validating payload, though business logic still lives in Conductor. | Weak: `update_state` lacks cryptographic payload-hash binding and schema/policy re-gating natively. | Native: `COMP-07` validates & hashes edits before sending verified grant Signal to Temporal. |
| **6. Parallel Execution** | Must implement & verify barrier joins (`wait_all`, `fail_fast`, `allow_partial`) and branch namespaces carefully. | Native `asyncio.gather` over concurrent Activities with deterministic cancellation scopes. | Good inside single superstep via state reducers; weaker distributed cross-worker branch isolation. | High: Temporal schedules parallel Activities while Conductor isolates branch context namespaces. |
| **7. Worker Leasing** | Must be built & proven (`lease_expires_at`, heartbeats, `fence_token`). | Built-in Temporal Task Queues + sticky cache + activity heartbeats (paired with Conductor DB `fence_token`). | Absent in OSS core checkpointer; requires external broker/lease layer. | Built-in Temporal leasing + Conductor DB `fence_token` authority. |
| **8. Replay Semantics** | Unified model for `PDEC-004` (`cached_replay` vs. `live_replay_from_checkpoint`). | Dual-replay friction: Temporal's mandatory internal history replay differs conceptually from Conductor's user-facing audit/live replay. | Time-travel state inspection exists, but lacks native side-effect blocking during live replay. | Moderate complexity: Temporal handles crash recovery internally while Conductor owns `PDEC-004` replay APIs. |
| **9. External Side-Effect Safety** | Full control via `COMP-06` `ExternalOperation` pre-dispatch protocol. | Temporal deduplicates *Activity scheduling*, not post-send worker crashes; still needs `ExternalOperation`. | Lacks pre-dispatch `OUTCOME_UNKNOWN -> REQUIRES_RECONCILIATION` lifecycle natively. | Full control via `COMP-06` `ExternalOperation` inside Temporal Activities. |
| **10. Budget Enforcement** | Native atomic `reserved_cost_usd` reservation in `COMP-10`. | Concurrent Activities require external atomic DB ledger (`COMP-10`) because Temporal workflow state cannot lock external DB rows synchronously. | Absent natively; must build external atomic ledger. | Native atomic `COMP-10` reservation executed inside pre-LLM Activity gate. |
| **11. Local Development** | Zero external cluster deps (`uv` + SQLite WAL). | Requires Temporal CLI dev server (`temporal server start-dev`) or Docker Compose. | Zero external deps with `SqliteSaver`. | Good if using `temporal server start-dev` or `LocalRunner`, but `LocalRunner` risks parity drift unless tested against Temporal. |
| **12. Operational Complexity** | Low-Medium: 1 DB + API + Workers. | High: Temporal Server + DB + visibility store + namespace ops. | Low embedded; Medium-High once adding custom distributed worker queues. | High in V1 server mode (Temporal Server + Postgres); requires evaluating ops burden vs. custom engine risk. |
| **13. Testing Burden** | High on runtime invariants (barriers, fencing, outbox, crash recovery). | Medium: Temporal test environment helps, though determinism constraints add test discipline. | Medium for graph logic; High for missing distributed worker guarantees. | High if supporting dual drivers (`LocalRunner` + Temporal); Medium if Temporal dev server is used in integration tests. |
| **14. Dependency, Licensing & Lock-In** | **License:** Core Apache-2.0 (no runtime engine dep). **API Coupling:** None. **Arch Lock-In:** None. | **License:** Temporal Server & SDK are **MIT** (Apache-2.0 compatible). **API Coupling:** High in `@workflow.defn`. **Arch Lock-In:** High. | **License:** LangGraph OSS is **MIT** (Apache-2.0 compatible; LangGraph Platform server is commercial). **API Coupling:** Very high (`StateGraph`/LangChain types). **Arch Lock-In:** High. | **License:** MIT (Temporal) + Apache-2.0 (Conductor) — compatible. **API Coupling:** Bounded to `ExecutionKernel` driver. **Arch Lock-In:** Medium. |
| **15. Long-Term Maintenance Cost** | Conductor team owns orchestration engine correctness permanently. | Temporal upgrades & workflow versioning (`workflow.patched`) add ongoing discipline. | Coupled to rapid upstream LangGraph/LangChain churn. | Must maintain Temporal interpreter integration + Conductor domain plane. |

---

## Gate Assessment & Weighted Decision Matrix

### Mandatory Gate Check

| Option | GATE-1 (Apache-2.0) | GATE-2 (Fencing & Side Effects) | GATE-3 (HITL & JCS Edits) | GATE-4 (Atomic Budget) | GATE-5 (Replay Purity) | Gate Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1. Custom Engine** | PASS | PASS *(if built & verified)* | PASS | PASS | PASS | **Candidate — Proceed to Matrix & Spike** |
| **2. Temporal Pure** | PASS (MIT) | CONDITIONAL *(requires Conductor DB fencing + `ExternalOperation`)* | CONDITIONAL *(requires `COMP-07`)* | CONDITIONAL *(requires `COMP-10`)* | CONDITIONAL *(dual replay model)* | **Superseded by Hybrid (Opt 4)** |
| **3. LangGraph (Durable)** | PASS (MIT OSS) | FAIL natively *(lacks multi-worker lease fencing; requires rebuilding queue/fencing externally)* | FAIL natively *(no JCS binding)* | FAIL natively | FAIL natively | **Does Not Satisfy Gates Natively** *(usable only as optional node adapter, not core engine)* |
| **4. Hybrid (Temporal + Conductor)** | PASS (MIT) | PASS *(Conductor DB `fence_token` + `ExternalOperation`)* | PASS | PASS | PASS *(with strict boundary)* | **Candidate — Proceed to Matrix & Spike** |

### Weighted Comparison (`1`–`5` scale; all scores are **Engineering Hypotheses** pending spike verification)

| Criterion | Class | Weight | Opt 1: Custom Engine | Opt 2: Temporal Pure | Opt 3: LangGraph | Opt 4: Hybrid | Score Justification (Evidence vs. Hypothesis) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Durable execution & crash recovery | M | 18% | 3.5 (0.63) | 5.0 (0.90) | 3.0 (0.54) | 4.8 (0.86) | *Evidence:* Temporal has proven history durability; *Hypothesis:* Custom DB+outbox can match V1 needs if fault-tested. |
| Side-effect safety, HITL & edits | M | 18% | 4.8 (0.86) | 3.8 (0.68) | 2.5 (0.45) | 4.8 (0.86) | *Evidence:* Both Opt 1 & Opt 4 rely on Conductor `COMP-06`/`COMP-07` for JCS & `ExternalOperation`; Opt 2/3 lack native support. |
| Dynamic planning, barriers & budget | M | 15% | 4.4 (0.66) | 3.8 (0.57) | 3.5 (0.53) | 4.3 (0.65) | *Hypothesis:* Custom `Task` DAG + `COMP-10` budget reservation fits dynamic plans cleanly; Opt 4 needs interpreter pattern. |
| Worker leasing & concurrency safety | M | 12% | 3.5 (0.42) | 5.0 (0.60) | 2.0 (0.24) | 4.8 (0.58) | *Evidence:* Temporal queues are battle-tested; Custom `SKIP LOCKED` + `fence_token` requires spike proof. |
| Replay semantics (`PDEC-004`) | M | 10% | 4.8 (0.48) | 3.5 (0.35) | 3.0 (0.30) | 3.8 (0.38) | *Hypothesis:* Single unified checkpoint/event store avoids Opt 2/4 dual-replay confusion. |
| Local DX & V1 ops simplicity | D | 12% | 4.8 (0.58) | 2.2 (0.26) | 4.2 (0.50) | 2.8 (0.34) | *Evidence (`CON-RECON-001`):* Host has Python/`uv` ready and unverified Docker daemon; Custom needs 0 extra cluster services locally. |
| Architectural independence | D | 8% | 5.0 (0.40) | 2.5 (0.20) | 1.8 (0.14) | 3.5 (0.28) | *Evidence:* Opt 1 has zero external runtime coupling; Opt 4 isolates coupling to `ExecutionKernel`. |
| Testing & maintenance sustainability | D | 7% | 3.0 (0.21) | 3.5 (0.25) | 3.0 (0.21) | 2.8 (0.20) | *Hypothesis:* Opt 1 carries engine maintenance risk; Opt 4 carries dual-driver parity & Temporal upgrade risk. |
| **Weighted Total (Max 5.00)** | — | **100%** | **4.24** | **3.81** | **2.91** | **4.15** | *Note: Scores reflect weighted architectural hypotheses, not empirical benchmarks.* |

---

## Recommendation & Measurable 5-Day Technical Spike Plan

**Decision Status:** **Unsettled pending empirical spike.** Do not commit V1 to Option 1 or Option 4 without fault-injection evidence.

Upon separate Project Owner authorization, execute a **non-production 5-day technical spike** evaluating **Prototype A (Option 1: Custom PostgreSQL `SKIP LOCKED` + Outbox + `fence_token`)** and **Prototype B (Option 4: Temporal Python SDK Interpreter + Conductor DB `fence_token`)** against the following mandatory acceptance criteria:

| # | Test Scenario | Expected Outcome & Evidence to Collect | Acceptance Threshold |
| :-: | :--- | :--- | :--- |
| **SPK-01** | **Crash Recovery (LLM & DB)** | Kill worker (`SIGKILL`) mid-LLM call and mid-checkpoint; measure lease recovery and continuation. Logs + DB row trace. | `0` lost committed checkpoints; `0` stuck tasks after `lease_ttl` (`<= 30s`). |
| **SPK-02** | **Duplicate External Dispatch Prevention** | Simulate `DISPATCHED` commit followed by `SIGKILL` before result commit (`Case 2`); verify `OUTCOME_UNKNOWN -> REQUIRES_RECONCILIATION`. | `0` duplicate invocations of non-idempotent mock external endpoint across 20 fault runs. |
| **SPK-03** | **Fencing-Token Correctness** | Pause Worker 1 (`SIGSTOP`), let Worker 2 claim (`fence_token+1`), resume Worker 1 (`SIGCONT`) attempting DB write + tool dispatch. | `100%` of stale Worker 1 commits rejected (`StaleFenceTokenError`); `0` stale dispatches. |
| **SPK-04** | **Parallel Barrier Correctness** | Execute 5-way parallel fan-out under `wait_all`, `fail_fast`, and `allow_partial` with injected branch crashes. | `0` lost/corrupted branch merges; `fail_fast` cancels siblings cleanly in all runs. |
| **SPK-05** | **Concurrent Budget Reservation** | Launch 8 parallel branches competing for `$0.50` remaining budget (`$0.10`/call). | Total `spent + reserved <= $0.50` across 100% of trials; `0` budget overruns. |
| **SPK-06** | **Cancellation Races** | Send `cancel` concurrently with barrier join, `DISPATCHED` external op, and `approve` call. | Deterministic `CANCELLING -> CANCELLED` or `REQUIRES_RECONCILIATION`; `0` orphan running branches. |
| **SPK-07** | **Approval Suspension & Edits** | Pause run at `WAITING_APPROVAL`, restart worker/server, submit `approve_with_edits` + duplicate click test. | Resumes edited payload once; duplicate submit returns `409 Conflict`; tampered hash rejected `400/409`. |
| **SPK-08** | **Cached Replay Purity** | Run `cached_replay` on completed run with all network/LLM mocks armed to fail on call. | `0` outbound LLM or tool calls; reconstructed output matches original checkpoint trace. |
| **SPK-09** | **Local Windows DX (`CON-RECON-001`)** | Fresh setup on Windows (`uv` `.venv`, Python `3.12`) measuring setup steps, startup time, and Docker dependency impact. | Reproducible local run documented in `< 10 min` setup; startup latency & failure modes logged. |
| **SPK-10** | **Operational Footprint & LOC** | Compare service count, RAM/CPU footprint, failure modes, and spike implementation complexity/LOC. | Written comparison report + prototype artifacts submitted to ChatGPT & Tuhin. |

### Objective Spike Decision Rules
- **Select Option 1 (Custom Engine)** if Prototype A passes `SPK-01`–`SPK-08` with `0` safety violations, clean maintainable code, and superior `SPK-09`/`SPK-10` local/V1 simplicity.
- **Select Option 4 (Hybrid Temporal Kernel)** if Prototype A exhibits unresolved barrier/lease/outbox complexity or failure-mode fragility during `SPK-01`–`SPK-06` AND Prototype B passes `SPK-01`–`SPK-10` cleanly with acceptable Windows/Compose developer ergonomics.
- **Escalate to Owner** if neither prototype satisfies all mandatory gates within 5 days.

---

## Consequences, Risks & Reversal Strategy

- `CON-ADR-003` remains **`Proposed`** until spike deliverables are reviewed by ChatGPT and approved by Tuhin.
- All execution safety invariants (`CON-ADR-015`, `ARCH-INV-001`–`009`) apply **regardless** of which runtime wins the spike.
- Isolating `COMP-04` behind `ExecutionKernel` preserves migration capability between DB state-machine scheduling and Temporal workflow execution without rewriting SDK, API, Policy, Approval, Memory, or LLM layers.
