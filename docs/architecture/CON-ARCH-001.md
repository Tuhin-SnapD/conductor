# CON-ARCH-001 — Conductor System Architecture Specification

**Document ID:** CON-ARCH-001  
**Status:** Proposed (Pending Owner & Architecture Review)  
**Date:** 2026-12-15  
**Governance:**  
- **Project Owner:** Tuhin (Final Approval Authority)  
- **Architecture Reviewer / Tech Lead:** ChatGPT  
- **Author:** Architecture Documentation Engineer  
**Authoritative Inputs:** `CON-PRD-001` (Approved), [CON-DEC-001](../decisions/CON-DEC-001.md) (Approved), `CON-RECON-001` (Environmental Evidence)  
**Related ADRs:** [CON-ADR-001](../adr/CON-ADR-001.md) through [CON-ADR-014](../adr/CON-ADR-014.md)

---

## 1. Document Purpose, Scope, and Status Conventions

This specification defines the logical and technical architecture for **Conductor**, a public, Apache-2.0-licensed, Python-first **Multi-Agent Orchestration and Execution Platform**.

- **Normative Requirements Source:** `CON-PRD-001` (`FR-001`–`FR-076`, `SEC-001`–`SEC-010`, `NFR-001`–`NFR-010`, `UX-001`–`UX-006`) and `CON-DEC-001` (`PDEC-001`–`PDEC-006`).
- **Environmental Baseline (`CON-RECON-001`):** Workspace currently resides at `C:\Users\tuhin\OneDrive\Desktop\Conductor` (empty, uninitialized Git) with approved relocation target `C:\dev\Conductor` (`PDEC-006`). Host environment has Python `3.12.10`, `uv 0.13.13`, `pip 26.2.1`, Node.js `v24.22.3`, and Docker Desktop binaries (`docker 29.9.3`, `docker-compose v5.7.1`), with host Docker daemon and Windows services unverified inside sandbox (`UNAVAILABLE`).
- **Governance Rule:** Every technology selection and structural decision in this document is **Proposed** until accepted by the Project Owner. No source code or infrastructure is created by this task.

### Stable Component Identifiers

| Component ID | Subsystem Name | Plane | Primary PRD Coverage |
| :--- | :--- | :--- | :--- |
| **COMP-01** | API Gateway & Control Plane Service | Control Plane | `FR-066`–`FR-069`, `SEC-006` |
| **COMP-02** | Python SDK & CLI Client | Control Plane / Authoring | `FR-066`, `FR-069`, `UX-001`–`UX-002` |
| **COMP-03** | Operational Web Console | Control Plane | `FR-070`–`FR-073`, `UX-005` |
| **COMP-04** | Workflow Orchestration Engine | Execution Plane (Core) | `FR-009`–`FR-016`, `FR-042`–`FR-049`, `FR-063`–`FR-065` |
| **COMP-05** | Agent Runtime & Delegation Coordinator | Execution Plane | `FR-001`–`FR-008`, `FR-017`–`FR-019` |
| **COMP-06** | Policy Gateway & Tool Runtime | Execution Plane (Security Boundary) | `FR-029`–`FR-036`, `SEC-002`–`SEC-004` |
| **COMP-07** | Human Supervision & Approval Engine | Control + Execution Bridge | `FR-037`–`FR-041`, `SEC-005`, `UX-004` |
| **COMP-08** | Memory & Context Service | Data / Execution Plane | `FR-020`–`FR-028`, `SEC-008`–`SEC-009` |
| **COMP-09** | LLM Gateway, Router & Cost Meter | Execution Plane (Egress Boundary) | `FR-050`–`FR-059`, `SEC-007` |
| **COMP-10** | Persistence, Event Log & Artifact Store | Data Plane | `FR-042`–`FR-045`, `NFR-002`, `NFR-003` |
| **COMP-11** | Observability & Telemetry Pipeline | Cross-Cutting | `FR-060`–`FR-062`, `NFR-008`, `SEC-008` |
| **COMP-12** | Identity, Secrets & Workspace Boundary | Cross-Cutting Security | `FR-074`–`FR-076`, `SEC-001`, `SEC-006` |

---

## 2. Domain A — Platform Architecture

### 2.1 Logical System Context (`DIAG-01`)

```mermaid
flowchart LR
    Dev["AI Engineer / Workflow Author (SDK & CLI)"] -->|"Define & submit workflows"| CP["Conductor Control Plane (API / Console / CLI)"]
    Sup["Human Supervisor / Operator"] -->|"Inspect traces, approve/edit/cancel"| CP
    Ext["External CI / Webhooks / Apps"] -->|"REST API & SSE Events"| CP

    CP <-->|"Run commands, approvals, trace queries"| EP["Conductor Execution Plane"]
    EP -->|"Provider-agnostic calls"| LLM["LLM Providers (Hosted APIs & Local Models)"]
    EP -->|"Policy-gated & sandboxed calls"| Tools["External APIs, Repos, Data Sources & Sandboxes"]
    EP <-->|"State, checkpoints, memory, traces"| Store["Persistence & Artifact Storage"]
    EP -->|"OTLP / Metrics / Logs"| Obs["External Observability Backends (Optional)"]
```

### 2.2 Core Subsystem Architecture (`DIAG-02`)

```mermaid
flowchart TB
    subgraph Clients["Authoring & Supervision Surfaces"]
        COMP02["COMP-02: Python SDK & CLI"]
        COMP03["COMP-03: Operational Web Console"]
    end

    subgraph ControlPlane["Control Plane"]
        COMP01["COMP-01: REST API & SSE Gateway"]
        COMP07["COMP-07: Approval & Intervention Service"]
        COMP12["COMP-12: Auth, Secrets & Workspace Boundary"]
    end

    subgraph ExecutionPlane["Execution Plane"]
        COMP04["COMP-04: Workflow Orchestration Engine"]
        COMP05["COMP-05: Agent Runtime & Delegation"]
        COMP06["COMP-06: Policy Gateway & Tool Runtime"]
        COMP09["COMP-09: LLM Gateway, Router & Cost Meter"]
    end

    subgraph DataAndObs["Data & Observability Plane"]
        COMP08["COMP-08: Memory & Context Service"]
        COMP10["COMP-10: Transactional DB, Event Log & Artifact Store"]
        COMP11["COMP-11: Observability & Telemetry Pipeline"]
    end

    COMP02 -->|"Local embedded or HTTP"| COMP01
    COMP03 -->|"HTTPS + SSE"| COMP01
    COMP01 --> COMP12
    COMP01 --> COMP07
    COMP01 -->|"Enqueue run / control command"| COMP04
    COMP04 <--> COMP05
    COMP05 --> COMP06
    COMP05 --> COMP09
    COMP05 <--> COMP08
    COMP06 <-->|"REQUIRE_APPROVAL gate"| COMP07
    COMP04 <--> COMP10
    COMP07 <--> COMP10
    COMP08 <--> COMP10
    COMP04 -.-> COMP11
    COMP05 -.-> COMP11
    COMP06 -.-> COMP11
    COMP09 -.-> COMP11
    COMP11 --> COMP10
```

### 2.3 Control Plane vs. Execution Plane Separation (`DIAG-03`)

Conductor enforces a strict architectural boundary between the **Control Plane** (API, workflow registry, approval inbox, trace query, run control) and the **Execution/Data Plane** (orchestration workers, agent turns, LLM calls, sandboxed tool execution) (`CON-ADR-002`):

```mermaid
flowchart LR
    subgraph CP["Control Plane (Stateless HTTP/SSE API)"]
        API["API & Auth Layer"]
        Reg["Workflow & Tool Catalog"]
        Appr["Approval Decision Endpoint"]
        Stream["SSE Event Streamer"]
    end

    subgraph QueueAndState["Durable Boundary (State + Outbox Queue)"]
        DB["Transactional State & Checkpoints"]
        Q["Task & Control Command Queue"]
        Ev["Append-Only Execution Event Log"]
    end

    subgraph EP["Execution Plane (Stateless / Pooled Workers)"]
        Orch["Orchestration Scheduler Loop"]
        Worker["Agent & Tool Worker Slots"]
        Sandbox["Isolated Tool Sandboxes"]
    end

    API -->|"Validate & persist Run (PENDING)"| DB
    API -->|"Publish RunRequested"| Q
    Appr -->|"Verify hash & commit ApprovalDecision"| DB
    Appr -->|"Publish ResumeRun"| Q
    Ev -->|"Tail cursor"| Stream

    Q -->|"Claim task with lease"| Orch
    Orch <-->|"Atomic checkpoint commit"| DB
    Orch -->|"Dispatch step"| Worker
    Worker -->|"High-risk tools"| Sandbox
    Orch -->|"Append events"| Ev
    Worker -->|"Append events"| Ev
```

**Why this separation matters:**
1. **Crash & Restart Independence:** Restarting the API server or web console never kills in-flight agent runs; restarting a worker never corrupts API availability (`NFR-002`).
2. **Long-Lived HITL Pauses:** A workflow waiting hours or days for human approval occupies **zero** active worker threads/processes—only a persisted checkpoint row (`FR-037`).
3. **Local Embedded Compatibility:** In MVP local SDK/CLI mode, the same logical interfaces run inside a single Python process with an in-process worker loop backed by the same persistence contracts, enabling frictionless local development without sacrificing V1 worker distribution (`CON-ADR-001`, `CON-ADR-013`).

### 2.4 Synchronous vs. Asynchronous Operations

| Operation Type | Mode | Rationale |
| :--- | :--- | :--- |
| Workflow registration, run submission (`POST /runs`), status/trace query, approval decision (`POST /approvals/{id}`) | **Synchronous HTTP** (fast request/response) | Clients need immediate validation, `run_id` acknowledgment, or deterministic decision persistence. |
| Workflow execution, multi-agent planning, parallel branches, LLM streaming, tool execution | **Asynchronous** (queue-driven / non-blocking) | Agent workflows span seconds to days and involve unpredictable external LLM/tool latency. |
| Live progress, token updates, approval notifications | **Asynchronous Server-Sent Events (SSE)** | Unidirectional, reconnectable cursor-based streaming over standard HTTP (`FR-068`). |
| Policy evaluation & schema validation | **Synchronous in-step gate** | Must block execution deterministically before any tool side effect occurs (`NFR-005`). |

### 2.5 Trust Boundaries

1. **TB-1 (Client -> Control Plane):** Untrusted network/user inputs; requires authentication, schema validation, payload size limits, and workspace scoping (`SEC-006`).
2. **TB-2 (Control Plane -> Execution Plane):** Workers execute only validated, pinned workflow versions and signed/hashed approval decisions (`FR-064`, `SEC-005`).
3. **TB-3 (Agent Reasoning <-> Tool Runtime):** LLM outputs (including tool arguments) are treated as **untrusted proposals**, never privileged commands. Every tool call crosses `COMP-06` (Schema Validator + Policy Gateway) before execution (`SEC-002`).
4. **TB-4 (External Data/Tools -> Agent Context & Memory):** Web pages, repo files, API payloads, and user tickets crossing into agent context are tagged `trust_tier=untrusted_external` and prevented from escalating policies or silently mutating authoritative memory (`SEC-003`, `PDEC-004`).
5. **TB-5 (Execution Plane -> Secret Store / LLM Providers):** Raw credentials live only in runtime secret providers (`COMP-12`), injected at the adapter edge (`COMP-06`, `COMP-09`), never placed in checkpoints, prompts, or traces (`SEC-001`).

### 2.6 Extensibility & Plugin Boundaries

Conductor defines formal Python Protocols / ABC extension points (`NFR-007`) without coupling core orchestration (`COMP-04`) to concrete vendor libraries:
- `LLMProviderAdapter`: Normalized completion, structured output, tool calling, streaming, and token usage extraction.
- `ToolAdapter`: Typed schema contract, risk metadata, idempotency support, and sandbox execution driver.
- `MemoryBackend`: Scoped read/write/search/delete operations for short-term and long-term memory.
- `StateStore` & `ArtifactStore`: Transactional state/checkpoint persistence and large-blob storage.
- `SecretProvider`: Environment, file, or vault secret lookup by reference key.
- `TelemetryExporter`: Span/event sink (internal DB + optional OpenTelemetry OTLP exporter).

### 2.7 Single-User Development vs. Multi-User Production Deployment

- **MVP / Local Dev (`ASSUMP-001`):** Single-operator local runtime via Python SDK/CLI or local API server; default `workspace_id="default"`; loopback binding (`127.0.0.1`); optional container dependencies.
- **V1 Self-Hosted Single-Team:** Dedicated API server + worker pool + durable relational DB + operational console; token/API-key auth required; workspace-scoped schema ready for multi-tenancy.
- **V2 Multi-User Production:** Multiple isolated workspaces, OIDC/SSO + RBAC (`Admin`, `Author`, `Approver`, `Viewer`), per-workspace secrets/quotas, horizontally scaled stateless API and worker pods (`CON-ADR-014`).

---

## 3. Domain B — Agent Runtime

### 3.1 Core Domain Entity Distinctions

| Concept | Definition | Cardinality & Lifetime |
| :--- | :--- | :--- |
| **Workflow** | Named, reusable orchestration blueprint defining graph topology, agent roles, default policies, and input/output contracts. | Long-lived catalog entity; has many `WorkflowVersions`. |
| **Workflow Version** | Immutable snapshot of a `Workflow` (graph definition, pinned agent specs, tool contract hashes, default autonomy policy). | Immutable once published; pinned per `WorkflowRun`. |
| **Workflow Run** | A single execution instance of a specific `WorkflowVersion` against concrete inputs, budgets, and workspace scope. | Created per invocation; transitions to terminal state. |
| **Agent Definition** | Reusable specification of a specialized actor: role, system instructions, model profile, permitted tool bindings, memory scopes, and guardrails. | Versioned configuration artifact referenced by workflows. |
| **Agent Instance** | A runtime instantiation of an `AgentDefinition` bound to a specific `WorkflowRun` (and optionally a `Task`), holding its live lifecycle state, turn counter, and local scratchpad. | Ephemeral to a `WorkflowRun` / `Task`; destroyed or archived on completion. |
| **Task** | A discrete unit of work inside a `WorkflowRun` (static graph node or dynamically delegated sub-task) assigned to an `AgentInstance` or deterministic tool step, with explicit inputs, sub-budget, and output schema. | Child of `WorkflowRun` (and optionally parent `Task`); supports DAG dependencies. |

### 3.2 Agent Lifecycle & States
`CREATED -> READY -> RUNNING -> (WAITING_TOOL | WAITING_APPROVAL | PAUSED) -> (COMPLETED | FAILED | CANCELLED | TERMINATED)`
- `WAITING_APPROVAL` and `PAUSED` suspend active compute and do **not** burn `active_execution_timeout_seconds`; separate `approval_expiry_seconds` governs wait duration (`FR-002`, `FR-037`).
- Every state transition is emitted as an execution event and persisted with timestamp and reason.

### 3.3 Isolation, Delegation, Communication & Limits
- **Execution Isolation (`CON-ADR-004`):**
  - *Tier 1 (Logical Async Isolation):* Pure LLM reasoning & read-only tools run in isolated async task contexts with independent context projections, correlation IDs, and cancellation tokens.
  - *Tier 2 (Subprocess / Worktree Isolation):* Local file/code tools run in dedicated working directories/subprocesses with resource limits (`timeout`, `cwd` jail).
  - *Tier 3 (Container Sandbox):* Arbitrary code execution or untrusted scripts execute in ephemeral, network-restricted containers.
- **Supervisor/Planner & Delegation (`FR-005`–`FR-012`):** Supervisors emit a structured `ExecutionPlan` prior to dispatching child `Task` records. Every delegated sub-task receives: (a) a carved sub-budget (`max_tokens`, `max_cost_usd`, `max_steps`), (b) `depth = parent.depth + 1` enforced against `max_delegation_depth`, and (c) the **intersection** (never union) of workflow and worker tool permissions (preventing privilege escalation).
- **Agent Communication (`FR-017`–`FR-019`):** Orchestration mediates typed `AgentMessage` envelopes (`message_id`, `sender_agent_id`, `recipient_agent_id`, `task_id`, `message_type`, `trust_tier`, `schema_version`, `payload_ref`). Peer-to-peer exchanges require explicit workflow edge authorization and obey `max_peer_turns`.
- **Shared Context & State Ownership (`FR-020`–`FR-023`):** Every context key/namespace declares an owner and write policy. Parallel sibling tasks write only to branch-scoped namespaces (`branch/{task_id}/*`); a deterministic join/reducer step merges branch outputs into run-scoped context after barrier completion, preventing silent last-writer-wins corruption.
- **Resource & Execution Limits (`FR-003`, `FR-058`):** Hard defaults apply at both workflow and agent levels: `max_steps_per_agent`, `max_delegation_depth`, `max_subtasks_per_run`, `max_parallel_branches`, `max_wall_seconds`, `max_tokens`, `max_cost_usd`.

---

## 4. Domain C — Workflow Orchestration

### 4.1 Workflow Representation & Lifecycle (`DIAG-04`)

Workflows are authored via the Python SDK (`PDEC-001`) as typed directed graphs supporting sequential edges, conditional routers, bounded cycles (e.g., review/retry loops), parallel fan-out/fan-in stages, and dynamic planner sub-graphs. Upon registration, the SDK compiles the definition into a canonical JSON-serializable graph IR stored in an immutable `WorkflowVersion` (`FR-063`).

```mermaid
stateDiagram-v2
    [*] --> PENDING: "Run submitted"
    PENDING --> RUNNING: "Worker claims run"
    RUNNING --> WAITING_APPROVAL: "Policy requires HITL gate"
    RUNNING --> PAUSED: "Operator pause"
    WAITING_APPROVAL --> RUNNING: "Approved or Edited"
    WAITING_APPROVAL --> CANCELLED: "Rejected (abort) or Expired"
    WAITING_APPROVAL --> RUNNING: "Rejected (route feedback)"
    PAUSED --> RUNNING: "Operator resume"
    PAUSED --> CANCELLED: "Operator cancel"
    RUNNING --> RECOVERING: "Transient failure / crash"
    RECOVERING --> RUNNING: "Retry or checkpoint resume"
    RECOVERING --> FAILED: "Retries exhausted / fatal"
    RUNNING --> CANCELLED: "Abort / budget cap"
    RUNNING --> COMPLETED: "Terminal node succeeded"
    FAILED --> RUNNING: "Explicit operator replay"
    COMPLETED --> [*]
    CANCELLED --> [*]
```

### 4.2 Agent Delegation & Communication Sequence (`DIAG-05`)

```mermaid
sequenceDiagram
    participant Orch as "Orchestration Engine"
    participant Sup as "Supervisor Agent"
    participant Ctx as "Shared Context"
    participant W1 as "Worker Agent A"
    participant W2 as "Worker Agent B"

    Orch->>Sup: "Execute root task (goal + budget)"
    Sup->>Orch: "Emit ExecutionPlan (2 parallel subtasks)"
    Orch->>Orch: "Validate depth, budget & checkpoint plan"
    par Parallel Branch Execution
        Orch->>W1: "Dispatch Task 1 (scoped context slice)"
        W1->>Ctx: "Write branch/task_1 result"
        W1-->>Orch: "TaskResult (COMPLETED)"
    and
        Orch->>W2: "Dispatch Task 2 (scoped context slice)"
        W2->>Ctx: "Write branch/task_2 result"
        W2-->>Orch: "TaskResult (COMPLETED)"
    end
    Orch->>Ctx: "Deterministic barrier merge -> run context"
    Orch->>Sup: "Deliver joined TaskResults"
    Sup-->>Orch: "Final synthesized output"
```

### 4.3 Checkpointing, Retries, Compensation, and Replay (`DIAG-07`)

```mermaid
flowchart TD
    Step["Execute Step / Node"] --> Outcome{"Step Outcome?"}
    Outcome -->|"Success"| Commit["Atomic Commit: Checkpoint + Context + Events"]
    Commit --> Next["Schedule Downstream Tasks"]

    Outcome -->|"Model Format / Schema Error"| Repair{"Repair Attempts Remaining?"}
    Repair -->|"Yes"| SelfRepair["Feed Validation Error to Agent"] --> Step
    Repair -->|"No"| DeadLetter["Mark FAILED + Diagnostic Bundle"]

    Outcome -->|"Transient Infra / 429 / 5xx"| RetryCheck{"Retryable & Budget OK?"}
    RetryCheck -->|"Yes"| Backoff["Exponential Backoff + Jitter"] --> Step
    RetryCheck -->|"No"| DeadLetter

    Outcome -->|"Policy Denial / Fatal Error"| DeadLetter

    DeadLetter --> Operator{"Operator Action?"}
    Operator -->|"Cached Replay"| ReplayCached["Restore Checkpoint + Reuse Recorded Outputs"]
    Operator -->|"Live Replay from Step K"| ReplayLive["Restore Checkpoint K + Re-run Downstream (HITL if side-effects)"]
    Operator -->|"Cancel"| Cancelled["Mark CANCELLED"]
```

**Critical Safety Rule on Retries & Replay:**
- **Never assume retries or replay are safe for external side effects.**
  - Only tools explicitly marked `idempotent=true` with a deterministic `idempotency_key = hash(run_id, task_id, step_attempt_group, canonical_args)` may be auto-retried after uncertain network timeouts (`FR-048`).
  - Non-idempotent external tools (`external_write`, `financial`, `destructive`) fail into `REQUIRES_INTERVENTION` / `FAILED` on post-dispatch uncertain errors rather than blindly double-executing.
  - **Replay Modes (`PDEC-004`):**
    1. `cached_replay` *(Default for debugging/audit)*: Reconstructs state from recorded tool/LLM outputs without invoking external APIs.
    2. `live_replay_from_checkpoint`: Re-runs from selected checkpoint `K`; if downstream steps cross `high`/`critical` side-effecting tools, `COMP-06` re-triggers HITL approval (`REQUIRE_APPROVAL`) unless explicitly waived by an operator policy.

### 4.4 Workflow Versioning & Compatibility (`FR-063`–`FR-065`)
- Every published workflow gets an immutable `version_id` (`semver` + `content_sha256`).
- In-flight and paused runs remain pinned to their launch `version_id`.
- Breaking schema changes in tool contracts or checkpoint formats increment `checkpoint_schema_version`; incompatible paused runs surface `MIGRATION_REQUIRED` rather than failing silently.

---

## 5. Domain D — LLM and Model Infrastructure

### 5.1 Provider Abstraction (`COMP-09`, `CON-ADR-008`)
`COMP-09` defines a uniform `LLMGateway` protocol decoupling agents from provider SDKs (`FR-050`–`FR-052`):
- **Supported Operations:** `generate()`, `generate_structured(schema)`, `invoke_with_tools(tools)`, `stream()`.
- **Normalized Envelope:** Returns `LLMResponse(content, tool_calls, structured_output, finish_reason, usage, provider, model, latency_ms, raw_request_id)`.
- **Local & Hosted Models:** Both cloud APIs and local OpenAI-compatible/Ollama/vLLM endpoints register as named `ModelProviderConfig` entries (`FR-051`), each tagged with `residency_zone` (`local`, `vpc`, `external_cloud`).

### 5.2 Capability Discovery, Routing, Rate Limits & Fallbacks
- **Logical Model Profiles (`FR-053`):** Agents reference capability profiles (e.g., `reasoning_strong`, `fast_json`, `private_local`) rather than hardcoding vendor strings.
- **Capability Registry:** Each configured model declares `context_window`, `max_output_tokens`, `supports_tool_calling`, `supports_strict_json`, `supports_streaming`, `privacy_tier`, and pricing rates.
- **Routing & Fallback Rules (`FR-054`):** Ordered fallback chains evaluate health/circuit-breaker status and per-provider rate-limit token buckets. **Hard privacy invariant:** A model tagged `local_only` or `no_external_egress` (`SEC-007`) can **never** fall back to an external cloud provider.
- **Structured Outputs & Tool Calling Normalization:** When a model lacks native JSON-schema enforcement, `COMP-09` applies schema-guided prompting + deterministic parser validation + bounded repair retries (`FR-047`).

### 5.3 Token Accounting & Cost Attribution (`FR-056`–`FR-059`)
- Every LLM call emits a `UsageRecord` (`prompt_tokens`, `completion_tokens`, `cached_tokens`, `reasoning_tokens`, `estimated_cost_usd`, `pricing_version`, `is_estimated`).
- If a streamed response aborts mid-flight without vendor usage metadata, token counts are estimated using tokenizer heuristics and flagged `is_estimated=true`.
- Budget enforcement uses pre-flight remaining-budget checks + atomic reservation/deduction in `COMP-10` so parallel branches cannot overspend `max_cost_usd` (`FR-058`).

---

## 6. Domain E — Memory and Context Architecture

### 6.1 Explicit Scope Boundaries (`DIAG-08`)

```mermaid
flowchart LR
    Ext["External Tool Output / User Input"] -->|"Trust tag + PII/Secret scrub"| RunCtx["Run-Scoped Context (Ephemeral/Run)"]
    Agent["Agent Turn"] <-->|"Read/Write own slice"| AgentCtx["Agent-Scoped Working Context"]
    AgentCtx <-->|"Role-filtered projection"| RunCtx
    RunCtx -->|"Explicit session link"| WfCtx["Workflow / Session Short-Term Memory"]
    RunCtx -->|"Write Policy Gate (Verified / Approved)"| LTM["Long-Term Persistent Memory (Project / Workspace)"]
    LTM -->|"Scoped filtered retrieval + budget cap"| Agent
    User["User / Operator"] -->|"Inspect, edit, expire, delete"| LTM
```

| Tier | Scope Owner | Lifetime | Mutability & Access |
| :--- | :--- | :--- | :--- |
| **Agent-Scoped Context** | Single `AgentInstance` | Duration of task/turn | Private scratchpad & message history; compacted when approaching context limit (`FR-024`). |
| **Run-Scoped Context** | `WorkflowRun` | Run lifetime (+ retention) | Role-based read/write projections; branch-isolated parallel writes; artifact-by-reference (`FR-020`–`FR-023`). |
| **Workflow/Session Context** | Multi-run session / `Workflow` | Configurable session TTL | Carries explicit continuity state across linked runs (`FR-024`). |
| **Project-Scoped Memory** | `Project` | Persistent until TTL/delete | Shared domain facts, codebase summaries, validated playbooks within a project (`FR-025`). |
| **Workspace-Scoped Memory** | `Workspace` | Persistent until TTL/delete | Cross-project organizational preferences and approved policies; strictly isolated per workspace (`FR-025`, `FR-076`). |
| **Long-Term Memory (LTM)** | `Project` / `Workspace` / `Agent` | Persistent + provenance | Combines structured facts, episodic summaries, and semantic embeddings (`CON-ADR-007`). |

### 6.2 Governance, Retrieval, Provenance & Replay Rules (`PDEC-004`)
1. **No Automatic Promotion of Raw Agent Output:** By default, agent outputs do **not** enter LTM. Promotion requires a configured `MemoryWritePolicy`: `manual_only`, `post_verification` (passed critic/deterministic check), or `approval_gated` (`FR-028`).
2. **Provenance & Trust Tiering:** Every LTM record stores `memory_id`, `scope_type`, `scope_id`, `source_run_id`, `source_task_id`, `source_agent_id`, `trust_tier` (`system_verified`, `human_authored`, `agent_verified`, `untrusted_external`), `version`, `created_at`, and `expires_at` (`FR-026`).
3. **Hybrid Retrieval & Ranking (`FR-027`):** Queries apply **mandatory hard metadata filters first** (`workspace_id`, `project_id`, allowed `trust_tier`), followed by hybrid keyword + semantic similarity ranking and strict `max_retrieval_tokens` truncation.
4. **User Control & Deletion (`SEC-009`):** Users can list, inspect provenance, supersede (soft-version), or hard-delete any LTM entry via SDK, API, or Console.
5. **Replay Interaction:** During `cached_replay`, memory reads return the exact `memory_ids` and snapshots recorded in the original step trace so memory mutations made later do not silently alter historical replay (`PDEC-004`).

---

## 7. Domain F — Tools and Integrations

### 7.1 Tool Invocation & Security Pipeline (`DIAG-09`)

```mermaid
flowchart LR
    Agent["Agent Proposes Tool Call"] --> Reg["Schema Lookup & Arg Validation (COMP-06)"]
    Reg -->|"Invalid Args"| Err["Return Structured Validation Error to Agent"]
    Reg -->|"Valid"| Pol["Policy Gateway Evaluation"]
    Pol -->|"DENY"| Deny["Log PolicyViolation + Return Denial"]
    Pol -->|"REQUIRE_APPROVAL"| HITL["Suspend Run -> COMP-07 Approval Queue"]
    HITL -->|"Approved + Hash Verified"| Exec["Inject Secrets & Execute in Sandbox"]
    Pol -->|"ALLOW"| Exec
    Exec -->|"Timeout / Error"| Retry["Idempotency & Failure Classifier"]
    Exec -->|"Success"| Sanitize["Redact Secrets + Truncate / Offload Artifact"]
    Sanitize --> Audit["Emit Immutable Audit & Trace Event"]
    Audit --> Agent
```

### 7.2 Tool Contract & Side-Effect Management
- **Registration & Discovery (`FR-029`):** Tools register with `tool_id`, `version`, `description`, `input_json_schema`, `output_json_schema`, `risk_tier` (`low`, `medium`, `high`, `critical`), `side_effect_class` (`read_only`, `local_write`, `external_write`, `destructive`, `financial`), `idempotent` (`bool`), and `timeout_seconds`. Agents discover only the subset of tools bound to their `AgentDefinition` and permitted by active policy.
- **Permission Scopes (`FR-033`–`FR-035`):** Policies enforce parameter predicates before execution: path allowlists resolved via canonical realpath (blocking `..` and symlink traversal), HTTP domain/method allowlists (blocking private/metadata IPs to mitigate SSRF), SQL read-only/row-limit checks.
- **External Side-Effect Management (`FR-048`):**
  - Every `external_write` / `financial` tool invocation receives a runtime-generated `idempotency_key` passed to the tool adapter.
  - Adapters supporting dry-run/preview (`prepare`) generate human-readable diffs for HITL review prior to `commit` (`Scenario 1`, `Scenario 5`).
- **Authentication & Sandboxing (`SEC-001`, `SEC-004`):** Tool adapters fetch credentials from `COMP-12` at invocation time; untrusted code/shell tools execute in isolated subprocesses or ephemeral containers with no access to host credential stores or control-plane DBs (`CON-ADR-004`, `CON-ADR-009`).
- **Auditability:** Every attempt—allowed, denied, approved, or failed—writes an `AuditEvent` and trace span containing redacted args, policy rule matched, actor/agent ID, duration, and status.

---

## 8. Domain G — Human Supervision and Governance (`DIAG-06`)

Conductor's default execution posture is **Approval-Gated (`Level 2`)** per `PDEC-003`.

```mermaid
sequenceDiagram
    participant Orch as "Orchestration Engine"
    participant Pol as "Policy Gateway"
    participant Appr as "Approval Service (COMP-07)"
    participant Sup as "Human Supervisor"
    participant Tool as "Tool Runtime"

    Orch->>Pol: "Evaluate tool_call(args)"
    Pol-->>Orch: "REQUIRE_APPROVAL (risk=high)"
    Orch->>Appr: "Create ApprovalRequest(payload_hash, diff, ttl)"
    Orch->>Orch: "Checkpoint & transition Run -> WAITING_APPROVAL"
    Appr-->>Sup: "Notify via SSE / Console / CLI"
    Sup->>Appr: "Submit decision (approve | edit | reject | cancel)"
    Appr->>Appr: "Verify single-use token & payload_hash"
    alt Approved (or Approved with Validated Edits)
        Appr->>Orch: "Enqueue ResumeRun(approval_grant)"
        Orch->>Tool: "Execute tool with verified payload + idempotency_key"
        Tool-->>Orch: "ToolResult"
    else Rejected with Feedback
        Appr->>Orch: "Enqueue ResumeRun(rejection_feedback)"
        Orch->>Orch: "Route feedback to agent / replan"
    else Cancelled or Expired
        Appr->>Orch: "Transition Run -> CANCELLED"
    end
```

### 8.1 Governance Mechanics
- **Internal vs. Consequential External Actions:**
  - *Internal / Reversible (`ALLOW` under Level 2):* LLM reasoning, memory reads, read-only repo/data queries, isolated workspace temp drafts.
  - *Consequential / External (`REQUIRE_APPROVAL` by default):* Outbound emails/messages, PR pushes, ticket/CRM writes, financial transactions, production config/infra mutations, destructive deletes, LTM authoritative writes (when policy-gated).
- **Approval States:** `PENDING -> (APPROVED | APPROVED_EDITED | REJECTED | EXPIRED | CANCELLED)`. Single-use enforcement prevents replay of old approvals (`SEC-005`).
- **Modification Validation:** When a human uses `approve_with_edits`, edited parameters are re-validated against the tool's `input_json_schema` and static deny rules (preventing accidental invalid payloads), re-hashed, and audited with both original and edited hashes (`FR-039`, `FR-041`).
- **Emergency Cancellation & Live Intervention (`FR-040`):** `POST /v1/runs/{id}/cancel` sets an authoritative cancellation flag in `COMP-10`, emits a `CancelRequested` control signal, aborts pending queue claims, cooperatively cancels active async/sandbox tasks, and blocks any pending approvals from executing.
- **Permission Escalation:** Agents cannot self-escalate autonomy tiers or request permanent policy relaxation; only an authorized human operator can grant a one-off `ApprovalRequest` or explicitly configure a Level 3 allowlist policy.

---

## 9. Domain H — Persistence and Data Architecture

### 9.1 Conceptual Entity Relationship Model (`DIAG-11`)

```mermaid
erDiagram
    USER ||--o{ WORKSPACE_MEMBER : "belongs to"
    WORKSPACE ||--o{ WORKSPACE_MEMBER : "has"
    WORKSPACE ||--o{ PROJECT : "contains"
    WORKSPACE ||--o{ MODEL_PROVIDER_CONFIG : "configures"
    WORKSPACE ||--o{ MEMORY_RECORD : "scopes"
    WORKSPACE ||--o{ AUDIT_EVENT : "records"

    PROJECT ||--o{ AGENT_DEFINITION : "owns"
    PROJECT ||--o{ WORKFLOW : "owns"
    PROJECT ||--o{ TOOL : "registers"
    PROJECT ||--o{ TOOL_PERMISSION : "enforces"

    WORKFLOW ||--o{ WORKFLOW_VERSION : "publishes"
    WORKFLOW_VERSION ||--o{ WORKFLOW_RUN : "instantiates"

    WORKFLOW_RUN ||--o{ TASK : "executes"
    WORKFLOW_RUN ||--o{ AGENT_INSTANCE : "spawns"
    WORKFLOW_RUN ||--o{ CHECKPOINT : "saves"
    WORKFLOW_RUN ||--o{ EXECUTION_EVENT : "emits"
    WORKFLOW_RUN ||--o{ APPROVAL_REQUEST : "pauses for"
    WORKFLOW_RUN ||--o{ USAGE_COST_RECORD : "accrues"

    TASK ||--o{ TASK : "decomposes into"
    TASK ||--o{ AGENT_MESSAGE : "exchanges"
    AGENT_DEFINITION ||--o{ AGENT_INSTANCE : "instantiates"
    TOOL ||--o{ TOOL_PERMISSION : "governed by"
```

### 9.2 Entity Ownership, Lifecycle, Retention & Isolation Matrix

| Entity | Owner / Scope | Lifecycle & Mutability | Retention & Isolation |
| :--- | :--- | :--- | :--- |
| **User** | System / Identity (`COMP-12`) | Active -> Disabled (V1 single local admin; V2 multi-user). | Never cross-leaked; passwords/tokens hashed. |
| **Workspace** | Tenant Root (`COMP-12`) | Active -> Archived. | Hard isolation key (`workspace_id`) on all top-level tables (`FR-076`). |
| **Project** | `Workspace` | Active -> Archived. | Logical grouping of workflows, agents, tools, and project memory. |
| **AgentDefinition** | `Project` | Versioned config (Active -> Retired). | Workspace/project isolated; zero embedded secrets (`SEC-001`). |
| **AgentInstance** | `WorkflowRun` | Ephemeral lifecycle per run/task (`CREATED` -> terminal). | Retained with run trace until run retention TTL expires. |
| **Workflow** | `Project` | Catalog entity (Active -> Archived). | Scoped by `project_id` / `workspace_id`. |
| **WorkflowVersion** | `Workflow` | **Immutable** once published (`semver` + `content_sha256`). | Retained as long as any referenced `WorkflowRun` or audit record exists (`FR-064`). |
| **WorkflowRun** | `Project` / `WorkflowVersion` | State machine (`PENDING` -> terminal). | Configurable run retention TTL; purges checkpoints/artifacts on delete (`SEC-009`). |
| **Task** | `WorkflowRun` (self-parented DAG) | `PENDING -> RUNNING -> (WAITING_APPROVAL | COMPLETED | FAILED | CANCELLED)`. | Inherits run retention and `workspace_id`. |
| **Checkpoint** | `WorkflowRun` | Append-only per step boundary; references large blobs in Artifact Store. | Retained for resume/replay; subject to run TTL & size pruning policies. |
| **ExecutionEvent** | `WorkflowRun` | **Append-only** ordered sequence (`seq_no` per run) for SSE & replay. | Immutable operational log; configurable archival/TTL. |
| **AgentMessage** | `WorkflowRun` / `Task` | Append-only typed envelope with `trust_tier`. | Scoped to run; redacted per telemetry policy (`FR-062`). |
| **MemoryRecord** | `Workspace` / `Project` / `Agent` / `Workflow` | Versioned (`active` / `superseded` / `deleted`), provenance-tagged, optional `expires_at`. | Hard namespace filter enforced on every read; user-deletable (`PDEC-004`, `SEC-009`). |
| **Tool** | `Project` / `Global Builtin` | Versioned contract (`input_schema`, `risk_tier`, `side_effect_class`). | Read-only contract metadata; handler code lives in runtime registry. |
| **ToolPermission** | `Project` / `Workspace` | Declarative policy rules (`ALLOW` / `DENY` / `REQUIRE_APPROVAL`). | Evaluated synchronously before tool dispatch; changes audited. |
| **ApprovalRequest** | `WorkflowRun` / `Task` | `PENDING -> (APPROVED | APPROVED_EDITED | REJECTED | EXPIRED | CANCELLED)`. | Single-use; binds `payload_sha256`; preserved for audit (`SEC-005`). |
| **ModelProviderConfig** | `Workspace` | Provider endpoint, capability metadata, `residency_zone`, **secret reference** (no plaintext key). | Workspace-isolated; pricing version tracked. |
| **UsageCostRecord** | `WorkflowRun` / `Task` | Append-only ledger per LLM/priced tool call. | Retained for cost attribution & billing/budget audits (`FR-056`–`FR-059`). |
| **AuditEvent** | `Workspace` | **Immutable append-only** security & governance log (approvals, policy denials, memory deletes, cancellations). | Longest retention tier; tamper-evident checksums recommended for V2. |

---

## 10. Domain I — API and SDK Architecture

### 10.1 API-First Design & Conventions (`CON-ADR-011`)
- **Base Path & Versioning:** URI-path major versioning (`/v1/...`). Additive non-breaking fields permitted within `v1`; breaking contract changes bump major version (`/v2`).
- **Authentication:** Bearer API keys or session tokens (`Authorization: Bearer <token>`) required on all remote endpoints (`SEC-006`).
- **Idempotency:** `POST /v1/runs` and `POST /v1/approvals/{approval_id}/decision` require or honor `Idempotency-Key` header to prevent duplicate run triggers or double approvals on client retries.
- **Pagination & Filtering:** Cursor-based pagination (`cursor`, `limit`, `next_cursor`) and explicit filters (`status`, `workflow_id`, `created_after`, `created_before`).
- **Error Contract (RFC 9457 Problem Details):**
  ```json
  {
    "type": "https://conductor.dev/errors/policy-denied",
    "title": "Tool Execution Denied by Policy",
    "status": 403,
    "detail": "Tool 'shell_exec' is not permitted in workspace policy 'default-safe'.",
    "instance": "/v1/runs/run_01JFK9/tasks/tsk_02",
    "error_code": "POLICY_DENIED",
    "trace_id": "trc_9a8b7c6d"
  }
  ```

### 10.2 Core Resource Model & Endpoints

| Resource / Action | Endpoint | Semantics |
| :--- | :--- | :--- |
| Register / List Workflows | `POST /v1/workflows`, `GET /v1/workflows` | Catalog management & version publishing. |
| Submit Run | `POST /v1/runs` | Validates inputs & budget, persists `PENDING` run, enqueues execution (`202 Accepted`). |
| Inspect Run / Tasks / Trace | `GET /v1/runs/{run_id}`, `GET /v1/runs/{run_id}/trace`, `GET /v1/runs/{run_id}/cost` | Returns run state, DAG tasks, correlated spans, and cost rollup. |
| Stream Live Events | `GET /v1/runs/{run_id}/events` (`text/event-stream`) | SSE stream with `Last-Event-ID` cursor replay from `ExecutionEvent` log. |
| Run Control | `POST /v1/runs/{run_id}/pause`, `/resume`, `/cancel`, `/replay` | Operator intervention (`FR-040`, `FR-049`). |
| Approval Management | `GET /v1/approvals?status=PENDING`, `POST /v1/approvals/{id}/decision` | Lists pending HITL gates; submits `approve`, `approve_with_edits`, `reject`, or `cancel`. |
| Memory Governance | `GET /v1/memory`, `DELETE /v1/memory/{memory_id}` | Inspect provenance-tagged memory & enforce user deletion (`PDEC-004`). |

### 10.3 Representative API Payloads (Specification Examples)

**Submit Workflow Run (`POST /v1/runs`):**
```json
{
  "workflow_id": "wf_issue_to_patch",
  "workflow_version": "1.2.0",
  "autonomy_level": "approval_gated",
  "inputs": { "issue_id": "GH-412", "repo": "org/conductor" },
  "budget": { "max_cost_usd": 2.50, "max_tokens": 150000, "max_wall_seconds": 900 },
  "tags": { "trigger": "cli" }
}
```
Response (`202 Accepted`):
```json
{
  "run_id": "run_01JFK9X8Z2",
  "workflow_version_id": "wfv_01JFK1A2B3",
  "status": "PENDING",
  "trace_id": "trc_7c8d9e0f1a2b",
  "events_url": "/v1/runs/run_01JFK9X8Z2/events",
  "created_at": "2026-12-15T01:00:00Z"
}
```

**Submit Approval Decision (`POST /v1/approvals/apr_01JFK9Z9/decision`):**
```json
{
  "decision": "approve_with_edits",
  "expected_payload_sha256": "e3b0c44298fc1c149afbf4c8996fb924",
  "edited_arguments": { "recipient": "customer@example.com", "body": "Updated approved message." },
  "rationale": "Clarified SLA timeline before sending."
}
```

### 10.4 Python SDK Responsibilities (`COMP-02`, `PDEC-001`)
- Typed decorators/builders for `@tool`, `AgentDefinition`, and `Workflow` composition (sequential, parallel fan-out, conditional edges, supervisor delegation).
- Dual execution mode: `LocalRunner` (in-process async runtime using local persistence for fast iteration/testing) and `ConductorClient` (HTTP/SSE client targeting a running Control Plane server), sharing identical workflow/tool contracts.
- Built-in deterministic test harness (`MockLLMProvider`, `MockToolAdapter`) so workflow authors can unit-test multi-agent graphs without live LLM spend (`NFR-009`).

---

## 11. Domain J — Observability (`COMP-11`, `CON-ADR-012`)

### 11.1 Unified Telemetry Hierarchy & Async Correlation
Every workflow run generates a single root `trace_id` (`128-bit` W3C Trace Context compatible) propagated across every boundary:
- **Hierarchy:** `WorkflowRun (root span)` -> `Stage / Task` -> `AgentTurn` -> `[LLMCall | ToolInvocation | MemoryOperation | PolicyEvaluation | ApprovalWait]`.
- **Parallel & Async Propagation:** Every enqueued worker job and `AgentMessage` carries `(trace_id, parent_span_id, causation_id, run_id, task_id)`. When workers resume after an async queue delay or multi-hour HITL pause, child spans link back to `parent_span_id`, preserving a single causal waterfall even across process restarts and distributed workers.

### 11.2 Failure Classification Taxonomy
All errors normalize into explicit classes driving retry, alerting, and KPI reporting (`FR-046`, `NFR-008`):
- `TRANSIENT_INFRA` (network timeout, 5xx) -> Retryable per backoff policy.
- `RATE_LIMIT` (429 / quota throttle) -> Retryable with `Retry-After` / jitter + circuit breaker.
- `MODEL_FORMAT_ERROR` (invalid JSON / tool schema mismatch) -> Bounded self-repair retry.
- `TOOL_EXECUTION_ERROR` (non-zero exit / domain error) -> Policy/retry dependent; never auto-retry non-idempotent external writes.
- `POLICY_DENIED` -> Non-retryable; immediate audit event.
- `BUDGET_EXCEEDED` -> Non-retryable halt/pause.
- `APPROVAL_REJECTED` / `APPROVAL_EXPIRED` -> Governance halt or feedback reroute.
- `SYSTEM_INTERNAL_ERROR` -> Dead-letter / operator triage.

### 11.3 Logs, Events, Metrics & Redaction
- **Structured JSON Logs:** Correlated with `trace_id`, `run_id`, `task_id`, `agent_id`.
- **Payload Capture Tiers (`FR-062`):** `metadata_only`, `redacted_full` *(default)*, `debug_full` (explicit opt-in).
- **Redaction Pipeline:** Regex/entropy secret scrubbers + configured PII masks run *before* persisting trace payloads or exporting OTLP spans (`SEC-008`).

---

## 12. Domain K — Security and Multi-Tenancy

1. **Tenant & Workspace Isolation (`CON-ADR-014`):** All primary entities carry `workspace_id`. In V1 (single-operator/single-team self-hosted), `workspace_id` scopes queries and memory namespaces logically. In V2, every API endpoint enforces authenticated workspace membership + RBAC (`Admin`, `Author`, `Approver`, `Viewer`) and separation of duties (authors cannot self-approve critical gates if configured).
2. **Secrets Management (`SEC-001`):** Workflows store only logical `secret_ref` names (e.g., `env:OPENAI_API_KEY` or `vault:crm/token`). Secret resolution occurs solely inside `COMP-12` at adapter invocation time.
3. **Prompt Injection & Untrusted Outputs (`SEC-003`):**
   - Tool outputs and retrieved external text enter LLM prompts wrapped in untrusted data delimiters (`trust_tier=untrusted_external`).
   - System instructions and tool schemas occupy privileged message roles.
   - Policy Gateway enforcement is **100% deterministic code outside the LLM**, so injected text cannot disable policies, alter `autonomy_level`, or forge approval records.
4. **Abuse & Denial-of-Wallet Prevention:** Strict API rate limits, max concurrent runs per workspace, mandatory `max_tokens`/`max_cost_usd`/`max_steps`/`max_depth` defaults, and tool output truncation caps.
5. **Sensitive Memory Handling (`SEC-008`, `SEC-009`):** PII/secret filters scan memory candidates prior to persistence; data tagged `restricted` prevents routing to external cloud LLMs (`SEC-007`).

---

## 13. Domain L — Deployment and Operations (`CON-ADR-013`)

### 13.1 Deployment Topologies (`DIAG-10`)

```mermaid
flowchart TB
    subgraph LocalDev["Mode 1: Local Developer Mode (MVP)"]
        SDK["Python SDK / CLI (.venv via uv)"] --> InProc["In-Process API + Async Worker"]
        InProc --> LocalDB["Embedded Relational DB + Local Artifact Dir"]
        InProc --> LocalLLM["Hosted or Local LLM Endpoints"]
    end

    subgraph V1Prod["Mode 2: V1 Single-Node / Compose Self-Hosted"]
        UI["Web Operational Console"] --> API1["Conductor API Server (COMP-01)"]
        API1 <--> PG["Transactional Relational DB + Event Log (COMP-10)"]
        API1 <--> Q1["Job Queue / Broker"]
        WPool["Conductor Worker Pool (1..N Processes)"] <--> PG
        WPool <--> Q1
        WPool --> SBox["Sandboxed Tool Runners"]
        WPool --> Art["Object / Volume Artifact Store"]
    end

    subgraph V2Prod["Mode 3: V2 Horizontally Scaled Multi-Tenant"]
        LB["HTTPS Ingress / Load Balancer"] --> APIN["Stateless API Replicas (N)"]
        APIN <--> PGHA["Managed HA DB + Vector/Search Index"]
        APIN <--> BrokerHA["HA Queue / Event Bus"]
        WN["Autoscaled Worker Replicas + Container Sandboxes"] <--> PGHA
        WN <--> BrokerHA
    end
```

### 13.2 Operational Practices
- **Local Dev (`CON-RECON-001` aligned):** Python `3.12+` inside isolated `.venv` managed by `uv` (`PDEC-006`: outside OneDrive at `C:\dev\Conductor`), zero mandatory Docker requirement for pure SDK/unit-test development, and an optional Docker Compose profile for full DB/API/Worker/Console parity.
- **Worker Lifecycle & Backpressure:** Workers register heartbeats, claim tasks with visibility leases (`lease_expires_at`), renew heartbeats during long LLM/tool steps, and respect `max_concurrent_tasks`; unrenewed leases automatically expire for crash recovery.
- **Health Checks:** `/health/live` (process alive) and `/health/ready` (DB, queue, and storage reachable).
- **Backups & Recovery:** Point-in-time relational DB backups + artifact store snapshots; immutable event/audit logs retained per compliance policy.
- **Kubernetes Necessity:** **Kubernetes is explicitly NOT mandatory for MVP or V1** (`CON-ADR-013`). Docker Compose (or systemd/containerized single-host) meets all V1 single-team requirements with far lower operational overhead; stateless API + worker separation keeps Conductor Kubernetes-ready for V2 scale.

---

## 14. Technology Evaluation (Proposed Alternatives — Not Approved)

All technology recommendations below are **Proposed** for Project Owner and Tech Lead review. Where licenses are noted, Apache-2.0 compatibility (`PDEC-005`) is prioritized.

### 14.1 Critical Evaluation: Custom Orchestration Runtime vs. Existing Workflow Engine (`CON-ADR-003`)

| Dimension | Option A: Custom Conductor Engine on Durable DB + Queue *(Recommended Proposal)* | Option B: Temporal (Self-Hosted Server + Python SDK) | Option C: LangGraph (as Core Runtime) | Option D: Celery / Prefect Task Queue Alone |
| :--- | :--- | :--- | :--- | :--- |
| **Operational Complexity** | **Low-Medium:** Standard Python + relational DB (+ optional queue); zero extra cluster services in local MVP. | **High:** Requires running Temporal Server, DB, Elasticsearch/visibility, and learning Temporal determinism rules. | **Low:** Python library, easy local start. | **Medium:** Celery lacks native state-machine/HITL DAGs; Prefect adds heavy server concepts tailored to ETL. |
| **Agentic & HITL Fit** | **Very High:** First-class support for dynamic planner DAGs, scoped shared context, policy-gated tool suspension, payload-hash approvals, and budget caps. | **High for durability**, but deterministic replay constraints clash with dynamic LLM/agent edits unless heavily wrapped. | **Medium-High for graph loops**, weak on enterprise multi-worker job leasing, policy gateway, and decoupled control-plane queues. | **Low-Medium:** Built for batch functions, not conversational multi-agent context or approval-with-edits. |
| **Lock-In & Extensibility** | **Zero vendor/framework lock-in;** full ownership of execution semantics, trace schema, and Apache-2.0 codebase. | Moderate architectural lock-in to Temporal activity/workflow replay model. | High framework lock-in to LangChain/LangGraph state & checkpoint conventions. | Moderate lock-in to Celery/Prefect primitives. |
| **Recommendation** | **Proposed Primary Choice:** Implement Conductor's own lightweight, clean state-machine orchestration core (`COMP-04`) backed by durable DB checkpoints + transactional queue (`CON-ADR-005`, `CON-ADR-006`). | Revisit in V2+ only if extreme multi-million workflow durability outgrows DB-backed workers (abstract behind `OrchestrationDriver` boundary). | Do **not** adopt as core engine (may optionally support importing/wrapping LangGraph agents as a tool/node adapter). | Do **not** adopt as core orchestration engine. |

### 14.2 Full Stack Technology Matrix (11 Evaluated Areas)

| Area | Credible Alternatives Evaluated | Key Trade-Offs | Proposed Recommendation *(Unapproved)* | Lock-In & Migration Impact |
| :--- | :--- | :--- | :--- | :--- |
| **1. Backend / API Framework** | **FastAPI** vs. **Litestar** vs. **Django Ninja** | FastAPI has massive ecosystem, OpenAPI, Pydantic v2 native, SSE support; Litestar offers strong DI/performance but smaller community; Django Ninja brings ORM baggage not needed here. | **FastAPI + Pydantic v2** (MIT) | Low lock-in if domain services stay framework-agnostic (`COMP-01` thin layer). |
| **2. Workflow Runtime** | **Custom Conductor Engine** vs. **Temporal** vs. **LangGraph** | See §14.1 above. Custom engine avoids Temporal ops tax in MVP/V1 and avoids LangGraph framework lock-in. | **Custom Conductor Engine** (`CON-ADR-003`) | Full ownership; clean interfaces allow swapping queue/store drivers later. |
| **3. Database & Persistence** | **PostgreSQL (SQLAlchemy 2 + Alembic)** vs. **SQLite-only** vs. **MongoDB** | Relational ACID guarantees are ideal for atomic checkpoints + state transitions + cost ledgers. SQLite enables zero-infra local dev/tests (`NFR-010`) but lacks multi-worker write concurrency. | **PostgreSQL** (V1 prod) + **SQLite** (local dev/test profile via SQLAlchemy 2 abstraction) (`CON-ADR-005`) | Low lock-in via repository pattern & standard SQL; avoid vendor-specific JSON triggers where possible. |
| **4. Vector / Semantic Retrieval** | **pgvector (inside PostgreSQL)** vs. **Qdrant** vs. **sqlite-vec / hybrid FTS** | Dedicated vector DBs (Qdrant) scale to billions of vectors but add another service to operate; `pgvector` keeps transactional metadata + vectors ACID-consistent in one DB for V1. | **Hybrid Lexical + `pgvector`** behind `MemoryBackend` protocol (SQLite FTS/in-memory fallback for local dev) (`CON-ADR-007`) | Low lock-in via `MemoryBackend` interface; easy to swap Qdrant/Milvus in V2. |
| **5. Queue & Event Infra** | **PostgreSQL Transactional Outbox / `SKIP LOCKED` Queue** vs. **Redis Streams / ARQ** vs. **NATS / RabbitMQ** | DB-backed queue gives transactional atomicity (checkpoint + enqueue in 1 ACID commit) and zero extra infra in MVP/V1; Redis Streams adds sub-ms dispatch & pub/sub at scale. | **DB-backed Queue + Outbox** for MVP/V1, behind `TaskQueue`/`EventBus` interface; **Redis Streams** optional V1+/V2 scale adapter (`CON-ADR-006`) | Minimal lock-in because workers consume an abstract `QueueAdapter` protocol. |
| **6. Cache** | **In-Process LRU/TTL Cache** vs. **Redis** | MVP/V1 single-node needs minimal caching (pricing table, workflow defs); Redis only needed when multi-replica API/workers share ephemeral rate-limit counters. | **In-process cache (MVP)**; **Redis** optional when scaling multi-replica (`CON-ADR-006`, `CON-ADR-013`) | Negligible lock-in behind cache interface. |
| **7. LLM Abstraction** | **Internal `LLMGateway` + LiteLLM Adapter** vs. **Pure Custom Provider SDKs** vs. **LangChain** | LiteLLM supports 100+ hosted/local providers rapidly but adds heavy transitive deps/maintenance quirks; custom thin adapters (`httpx`/official SDKs) give full control over streaming & token accounting. | **Conductor-owned `LLMGateway` Protocol** with thin first-party adapters (OpenAI-compatible, Anthropic, Gemini, Ollama) + optional LiteLLM plugin (`CON-ADR-008`) | Zero lock-in; core never imports vendor SDK types. |
| **8. Frontend (Operational Console)** | **React + TypeScript (Vite)** vs. **Next.js** vs. **HTMX/Jinja** | React+Vite SPA builds cleanly into static assets served alongside FastAPI (no separate Node SSR server needed in V1 Compose), great for DAG/trace trees (`CON-RECON-001` has Node 24/pnpm). | **React + TypeScript + Vite** consuming `/v1` REST + SSE (`CON-ADR-011`, `CON-ADR-013`) | Clean API decoupling; UI is replaceable without touching backend. |
| **9. Authentication** | **API Keys + Signed Bearer Tokens (V1) -> OIDC/OAuth2 + RBAC (V2)** vs. **Full Keycloak/Auth0 in V1** | Full enterprise IdP in V1 adds heavy operational friction for single-team self-hosters; token auth with `IdentityContext` middleware transitions cleanly to OIDC in V2. | **Scoped API Keys / Local Token Auth (V1)** -> **OIDC + RBAC (V2)** (`CON-ADR-014`) | Low lock-in via `AuthProvider` middleware boundary. |
| **10. Observability** | **OpenTelemetry SDK (OTLP) + Internal Trace Tables** vs. **Vendor SaaS (LangSmith/Langfuse-only)** | Relying solely on external SaaS violates self-hosted/privacy guarantees (`SEC-007`); OTel + internal DB trace storage ensures built-in UI works offline while supporting Grafana/Jaeger/OTLP export. | **Internal Correlated Trace Store + OpenTelemetry OTLP Export** (`CON-ADR-012`) | Zero vendor lock-in; industry-standard OTel spans. |
| **11. Deployment** | **Local `uv` Process + Docker Compose** vs. **Kubernetes / Helm** | Kubernetes is premature operational complexity for V1 (`CON-RECON-001` shows single Windows/WSL dev host); Docker Compose delivers reproducible multi-container parity cleanly. | **Local `uv` (MVP) + Docker Compose (V1)**; stateless containers remain **K8s-ready for V2** (`CON-ADR-013`) | Low lock-in; standard OCI containers + env-based config. |

---

## 15. Architecture Quality Attributes Analysis

| Attribute | Architectural Mechanism | Target / Benchmark Plan |
| :--- | :--- | :--- |
| **Reliability** | Explicit state machines, classified failure taxonomy, bounded backoff retries, circuit breakers on LLM providers, lease-based worker recovery. | `TBD` — Benchmark crash-free workflow completion under simulated 10% transient LLM/tool fault injection (`NFR-001`). |
| **Durability** | Atomic DB transactions committing step state + checkpoint + outbox event together; durable `WAITING_APPROVAL` persistence. | `0` lost committed checkpoints on simulated mid-run worker `SIGKILL` (`NFR-002`). |
| **Scalability** | Stateless API replicas + stateless worker pools claiming leased tasks; branch-isolated parallel context preventing lock contention. | `TBD` — Benchmark concurrent runs (10, 50, 200) and parallel fan-out throughput (`NFR-003`). |
| **Performance** | Async non-blocking I/O for LLM/HTTP calls, artifact-by-reference avoiding multi-MB checkpoint serialization on every step. | `TBD` — Benchmark p95 orchestration dispatch overhead (target: negligible vs. LLM latency, e.g., <50ms p95 local benchmark) (`NFR-004`). |
| **Security** | Deny-by-default `COMP-06` Policy Gateway, canonical path/SSRF validation, cryptographic approval payload hashing, sandboxed code execution, runtime secret injection. | `100%` policy mediation coverage; security test suite covering traversal, SSRF, injection, and approval tampering (`NFR-005`). |
| **Privacy** | `residency_zone` routing guardrails (`local_only` never falls back to cloud), automated pre-persistence PII/secret scrubbing, hard delete APIs. | `0` leaked credentials or disallowed cloud egress in privacy test suite (`NFR-006`). |
| **Extensibility** | Protocol-driven plugin interfaces for LLM providers, tools, memory backends, storage, and telemetry exporters. | Adding a new LLM adapter or tool requires zero changes to `COMP-04` (`NFR-007`). |
| **Observability** | Correlated `trace_id`/`span_id` across async queues and parallel branches, hierarchical cost rollups, SSE live streaming, OTLP export. | `100%` of runs/LLM/tool/HITL events trace-correlated (`NFR-008`). |
| **Maintainability** | Modular monolith package boundaries (`COMP-01`–`COMP-12`), strict mypy/ruff typing, deterministic `MockLLMProvider` test suite. | Automated CI gate enforcing typing, linting, and offline unit/integration suites (`NFR-009`). |
| **Developer Experience** | `uv` isolated `.venv`, zero-Docker local SDK mode, clear RFC 9457 error diagnostics, Windows/non-OneDrive setup docs. | `TBD` — Time-to-first-local-workflow quickstart usability test (`NFR-010`, `UX-006`). |
| **Operational Complexity** | Single-command local SDK + minimal V1 Docker Compose (API + Worker + Console + PostgreSQL); no mandatory K8s/Kafka/Temporal in V1. | `<= 4` core runtime containers in V1 Compose topology (`CON-ADR-013`). |
| **Cost Efficiency** | Role-based context slicing, artifact references, capability-tiered model routing, hard per-run/per-task `max_cost_usd` caps. | Pre-flight budget enforcement prevents runaway loop overspend (`FR-058`). |

---

## 16. PRD-to-Architecture Traceability Matrix

| PRD Requirement ID(s) | Requirement Summary | Architecture Component(s) | Governing ADR(s) |
| :--- | :--- | :--- | :--- |
| `FR-001`–`FR-004` | Agent definitions, lifecycle states, guardrails, termination | `COMP-05`, `COMP-04`, `COMP-10` | `CON-ADR-001`, `CON-ADR-004` |
| `FR-005`–`FR-008` | Supervisor/planner roles, structured plans, replanning caps | `COMP-05`, `COMP-04` | `CON-ADR-003` |
| `FR-009`–`FR-012` | Dynamic task decomposition, sub-budgets, fan-out caps | `COMP-04`, `COMP-05`, `COMP-09` | `CON-ADR-003`, `CON-ADR-006` |
| `FR-013`–`FR-016` | Sequential, conditional, parallel execution & async workers | `COMP-04`, `COMP-10` | `CON-ADR-002`, `CON-ADR-003`, `CON-ADR-006` |
| `FR-017`–`FR-019` | Typed agent-to-agent messages, schema validation, trust tags | `COMP-05`, `COMP-08`, `COMP-11` | `CON-ADR-003`, `CON-ADR-009` |
| `FR-020`–`FR-023` | Scoped shared context, branch merge, artifact references | `COMP-08`, `COMP-10` | `CON-ADR-005`, `CON-ADR-007` |
| `FR-024`–`FR-028` | Short-term & persistent long-term memory, provenance, write policies | `COMP-08`, `COMP-10`, `COMP-07` | `CON-ADR-007`, `CON-ADR-005` |
| `FR-029`–`FR-032` | Tool registry, schema validation, risk tiers, mediated runtime | `COMP-06` | `CON-ADR-009`, `CON-ADR-004` |
| `FR-033`–`FR-036` | Deny-by-default permissions, arg constraints, secret injection | `COMP-06`, `COMP-12` | `CON-ADR-009` |
| `FR-037`–`FR-041` | Durable HITL pause/resume, edits, interventions, audit log | `COMP-07`, `COMP-04`, `COMP-10` | `CON-ADR-010`, `CON-ADR-005` |
| `FR-042`–`FR-045` | Atomic checkpoints, crash resume, versioned snapshots | `COMP-04`, `COMP-10` | `CON-ADR-003`, `CON-ADR-005` |
| `FR-046`–`FR-049` | Retries/backoff, schema self-repair, idempotency, replay/DLQ | `COMP-04`, `COMP-06`, `COMP-10` | `CON-ADR-003`, `CON-ADR-006`, `CON-ADR-009` |
| `FR-050`–`FR-052` | Provider-agnostic LLM interface, normalized responses | `COMP-09` | `CON-ADR-008` |
| `FR-053`–`FR-055` | Capability-based model routing, privacy-safe fallbacks | `COMP-09`, `COMP-12` | `CON-ADR-008` |
| `FR-056`–`FR-059` | Token/cost metering, rollups, pricing catalog, hard budget caps | `COMP-09`, `COMP-10`, `COMP-04` | `CON-ADR-008`, `CON-ADR-005` |
| `FR-060`–`FR-062` | Hierarchical trace IDs, structured telemetry, redaction tiers | `COMP-11`, `COMP-10` | `CON-ADR-012` |
| `FR-063`–`FR-065` | Immutable workflow versioning, run pinning, version comparison | `COMP-04`, `COMP-10`, `COMP-01` | `CON-ADR-003`, `CON-ADR-005` |
| `FR-066`–`FR-069` | Python SDK, REST API, SSE streaming, CLI | `COMP-01`, `COMP-02` | `CON-ADR-011`, `CON-ADR-002` |
| `FR-070`–`FR-073` | Operational Web Console (runs, trace DAG, approvals; V2 builder) | `COMP-03`, `COMP-01` | `CON-ADR-011`, `CON-ADR-002` |
| `FR-074`–`FR-076` | V1 workspace scope hooks; V2 multi-workspace isolation & RBAC | `COMP-12`, `COMP-01`, `COMP-10` | `CON-ADR-014` |
| `SEC-001`–`SEC-010` | Secret isolation, deny-by-default, injection defense, sandboxing, approval hash, egress, redaction, deletion | `COMP-06`, `COMP-07`, `COMP-08`, `COMP-09`, `COMP-11`, `COMP-12` | `CON-ADR-004`, `CON-ADR-009`, `CON-ADR-010`, `CON-ADR-014` |
| `NFR-001`–`NFR-010` | Reliability, durability, scale, perf, security, privacy, extensibility, obs, maintainability, DX | All (`COMP-01`–`COMP-12`) | `CON-ADR-001`–`CON-ADR-013` |
| `UX-001`–`UX-006` | SDK/CLI ergonomics, error diagnostics, HITL UX, console, Windows non-OneDrive DX | `COMP-02`, `COMP-03`, `COMP-07`, `COMP-01` | `CON-ADR-010`, `CON-ADR-011`, `CON-ADR-013` |

*(Unmapped PRD Requirements: None — all `FR-001`–`FR-076`, `SEC-001`–`SEC-010`, `NFR-001`–`NFR-010`, and `UX-001`–`UX-006` map to explicit components and ADRs.)*
