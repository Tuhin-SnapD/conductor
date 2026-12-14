# CON-ADR-012 — Observability Architecture

**ADR ID:** CON-ADR-012  
**Title:** Correlated Internal Trace Store + OpenTelemetry OTLP Export with Mandatory Pre-Persistence Redaction  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §11, §14.2  

---

## Context
Conductor must trace every workflow run, agent turn, LLM call, tool execution, memory operation, and HITL decision across async workers and parallel branches (`FR-060`–`FR-062`, `NFR-008`), power the V1 Operational Console (`PDEC-002`) offline/self-hosted, and prevent secret leakage (`SEC-001`, `SEC-008`).

## Decision Drivers
- Built-in trace inspection must work out-of-the-box without requiring Jaeger, Grafana, or external SaaS (`NFR-010`, `SEC-007`).
- Enterprise operators should still be able to export spans/metrics to existing observability stacks (`FR-062`).
- Trace propagation must survive async queue hops, parallel fan-out, and multi-day HITL pauses.

## Options Considered
1. **Option A: Dual-Sink Telemetry (`COMP-11`): Structured Internal Trace/Event Tables (for CLI/API/Console) + Standard OpenTelemetry SDK (`OTLP` Export Optional) + Pre-Sink Redaction Filter.**
2. **Option B: External OTLP / SaaS Backend Only (Jaeger / Langfuse / Datadog Required).**
3. **Option C: Plain Structured Log Files Only.**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Internal Store + Optional OTLP** | Zero external dependencies for local/V1 console; survives offline/air-gapped deployments; seamless integration with existing enterprise OTel collectors. | Must manage trace retention/payload size caps in internal DB (`FR-062`, `SEC-009`). |
| **B: External OTLP/SaaS Only** | Offloads trace query storage. | Breaks standalone Operational Console and violates zero-external-egress/self-contained MVP goals. |
| **C: Log Files Only** | Zero schema effort. | Fails `FR-060`–`FR-061` hierarchical span correlation, cost attribution, and API/UI trace trees. |

## Recommendation
Adopt **Option A**: Persist correlated `ExecutionEvent` + span/cost records in `COMP-10` (with configurable payload capture tiers: `metadata_only`, `redacted_full`, `debug_full`) and emit OpenTelemetry-compatible spans via an optional OTLP exporter.

## Consequences
- All async job envelopes and `AgentMessage` headers propagate W3C-compatible `(trace_id, parent_span_id, causation_id)`.
- Secret/PII redaction executes synchronously inside `COMP-11` before persistence or OTLP export.

## Risks
- Large LLM prompts or tool outputs causing DB storage bloat. *Mitigation:* Default payload cap in trace rows, storing oversized payloads in `ArtifactStore` by reference (`FR-023`).

## Reversal or Migration Strategy
Telemetry sinks implement a `TelemetryExporter` interface; high-volume V2 clusters can route verbose spans solely to ClickHouse/Tempo via OTLP while keeping compact summary events in the transactional DB.
