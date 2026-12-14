# CON-ADR-011 — API and SDK Design

**ADR ID:** CON-ADR-011  
**Title:** Code-First Python SDK (`LocalRunner` + HTTP Client) and Versioned REST API (`/v1`) with SSE Event Streaming  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §10, §14.2  

---

## Context
Per `PDEC-001` and `PDEC-002`, Conductor is **code-first and API/SDK-first**, with an operational console consuming the same API surface. The API must support asynchronous run submission, trace inspection, HITL approval handling, live event streaming, and clean error contracts (`FR-066`–`FR-072`).

## Decision Drivers
- Consistent contracts between local SDK execution and remote API execution (`UX-001`, `UX-002`).
- Low-friction streaming of run/token/approval events without fragile custom socket protocols (`FR-068`).
- Strong OpenAPI schema generation and Pydantic v2 validation for Python `3.12+` (`CON-RECON-001`).

## Options Considered
1. **Option A: FastAPI + Pydantic v2 Versioned REST API (`/v1`) + Server-Sent Events (SSE) + Dual-Mode Python SDK (`LocalRunner` / `ConductorClient`) + React/TS Operational Console.**
2. **Option B: gRPC-Primary Control Plane API + Separate REST Transcoder.**
3. **Option C: WebSockets-Only Control & Event Protocol (No Standard REST/SSE).**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: FastAPI REST + SSE + Python SDK** | Universal HTTP/JSON ergonomics, automatic OpenAPI docs, native `Last-Event-ID` SSE reconnection, zero extra proxy/transcoder setup, rapid TS client generation for Console. | SSE is server-to-client only (client actions use standard idempotent `POST` calls, which is actually cleaner for approvals/control). |
| **B: gRPC-Primary** | Strong binary contracts. | Poor browser/curl ergonomics; requires Envoy/gRPC-Web proxy for Console; overkill for V1 control-plane traffic. |
| **C: WebSockets-Only** | Bidirectional single socket. | Harder HTTP caching, auth headers, proxy traversal, and idempotent REST semantics (`POST /approvals/{id}/decision`). |

## Recommendation
Adopt **Option A**: FastAPI `/v1` REST API with RFC 9457 error responses, SSE (`text/event-stream`) backed by `ExecutionEvent` cursor IDs, a typed Python SDK (`LocalRunner` + `ConductorClient`) sharing canonical Pydantic schemas, and a decoupled React + TypeScript Operational Console.

## Consequences
- Every operational console capability (`PDEC-002`) is automatically available via REST API and CLI (`FR-069`).
- Idempotency keys protect `POST /v1/runs` and `POST /v1/approvals/{id}/decision`.

## Risks
- SDK/Server schema drift if models are duplicated. *Mitigation:* Share a single `conductor-core` / schema module for request/response models and generate OpenAPI TypeScript types for the Console.

## Reversal or Migration Strategy
FastAPI routing layers remain thin adapters over application service handlers in `COMP-01`; exposing an additional gRPC or GraphQL gateway later requires zero domain changes.
