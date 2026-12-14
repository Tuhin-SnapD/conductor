# CON-ADR-001 — Overall Architecture Style

**ADR ID:** CON-ADR-001  
**Title:** Modular Monolith Core with Protocol-Separated Subsystems and Dual Local/Server Execution  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §2  

---

## Context
Conductor is a greenfield, public, Python-first Multi-Agent Orchestration & Execution Platform (`CON-RECON-001`, `CON-PRD-001`). It must support frictionless single-developer local execution (`UX-001`, `NFR-010`) while cleanly scaling into a multi-process self-hosted control plane + worker pool in V1 and horizontally scaled services in V2 (`NFR-003`).

## Decision Drivers
- Minimize operational complexity and setup friction in MVP/V1 (`CON-ADR-013`).
- Maintain strict domain boundaries (`COMP-01`–`COMP-12`) to prevent tangled agent/DB/UI spaghetti code (`NFR-007`, `NFR-009`).
- Support both local in-process SDK runs and distributed server/worker deployments using identical contracts.

## Options Considered
1. **Option A: Modular Monolith Codebase with Strict Subsystem Packages & Pluggable Runtime Modes** *(single repo/package layout with explicit internal boundaries between Control Plane, Orchestration, Memory, Tool Gateway, LLM Gateway, and Persistence; deployable as in-process local runner or separate API + Worker processes).*
2. **Option B: Distributed Microservices from Day 1** *(separate services/repos/containers for Agent Service, Memory Service, Tool Service, LLM Proxy, Approval Service, and API Gateway).*
3. **Option C: Pure Unstructured Python Library Only** *(in-memory Python callbacks with no server, queue, or durable control plane boundary).*

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Modular Monolith** | Zero distributed-RPC tax in MVP; single codebase for contributors; enforces internal Protocol boundaries; deploys as API + Worker processes without rewrites. | Requires discipline (import-boundary linting) so modules don't bypass interfaces. |
| **B: Microservices** | Independent service scaling and deploy cycles. | Extreme operational, debugging, network latency, and schema-sync overhead for a greenfield V1 team. |
| **C: Library Only** | Fastest initial prototype. | Fails `CON-PRD-001` requirements for durable HITL pause/resume, REST API, operational console, and multi-worker scaling. |

## Recommendation
Adopt **Option A (Modular Monolith with strict Protocol boundaries)**, deploying as a single local process in SDK `LocalRunner` mode and as separate API + Worker processes in V1 server deployments.

## Consequences
- All 12 subsystems (`COMP-01`–`COMP-12`) live as isolated Python packages communicating through typed domain contracts and Protocols.
- Any subsystem (e.g., `COMP-06` sandbox runner or `COMP-09` LLM proxy) can be extracted into a standalone service later if scaling demands it.

## Risks
- Accidental cross-module coupling bypassing repository/service interfaces. *Mitigation:* Enforce import boundary rules in CI (`ruff` / architecture tests).

## Reversal or Migration Strategy
Because subsystem interfaces are Protocol-defined and state lives in `COMP-10`, individual subsystems can be extracted behind HTTP/gRPC/queue adapters incrementally without rewriting orchestration semantics.
