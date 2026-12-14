# CON-ADR-002 — Control Plane and Execution Plane Separation

**ADR ID:** CON-ADR-002  
**Title:** Decouple Stateless Control Plane API/UI from Asynchronous Execution Plane Workers  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §2.3  

---

## Context
Agent workflows execute long-running LLM loops, parallel tool calls, and multi-hour/multi-day human-in-the-loop pauses (`FR-037`, `NFR-002`). Meanwhile, the API, CLI, and Operational Console (`PDEC-002`) must remain fast, responsive, and restart-safe.

## Decision Drivers
- API restarts or console deploys must never terminate running workflows.
- Paused workflows awaiting human approval (`PDEC-003`) must consume zero active compute threads.
- Execution workers must scale independently from HTTP API servers (`NFR-003`).

## Options Considered
1. **Option A: Strict Control Plane / Execution Plane Separation via Durable State + Queue Boundary** *(Control Plane handles HTTP/SSE, auth, registry, approvals, and enqueues commands; Execution Plane workers claim tasks and commit checkpoints).*
2. **Option B: In-Request / Background-Task Execution Inside Web API Process** *(FastAPI `BackgroundTasks` running full agent workflows inside the API server process).*

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Separated Planes** | Crash-isolated; supports multi-day HITL pauses at zero compute cost; enables worker horizontal scaling and sandbox isolation. | Requires an async queue/command dispatch mechanism (mitigated via DB queue in `CON-ADR-006`). |
| **B: Coupled Web Process** | Slightly simpler initial setup. | API restarts kill workflows; long agent runs exhaust web worker pools; cannot isolate untrusted tools from API credentials. |

## Recommendation
Adopt **Option A (Strict Control Plane / Execution Plane Separation)** for all server deployments, while allowing the SDK `LocalRunner` to run an in-process worker loop for local single-run developer ergonomics.

## Consequences
- `POST /v1/runs` returns `202 Accepted` with `run_id` and `events_url` rather than blocking for workflow completion.
- Live UI/CLI updates flow via the `ExecutionEvent` log + SSE stream rather than in-memory callbacks.

## Risks
- Slight dispatch latency between API enqueue and worker claim (`CON-ARCH-001` §15). *Mitigation:* Benchmark and tune polling/notification wakeup in V1.

## Reversal or Migration Strategy
Both planes share the modular package contracts (`CON-ADR-001`); collapsing for embedded testing or splitting onto separate hosts is purely a deployment topology change.
