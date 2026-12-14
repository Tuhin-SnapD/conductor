# CON-ADR-008 — LLM Provider Abstraction

**ADR ID:** CON-ADR-008  
**Title:** Conductor-Owned LLMGateway Protocol with Thin First-Party Adapters and Optional LiteLLM Plugin  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §5, §14.2  

---

## Context
Conductor requires provider abstraction (`FR-050`–`FR-052`), capability-based model routing with privacy-safe fallbacks (`FR-053`–`FR-055`, `SEC-007`), accurate token/cost accounting (`FR-056`–`FR-059`), and support for both hosted cloud APIs and local models.

## Decision Drivers
- Zero vendor or third-party wrapper lock-in in core orchestration (`PDEC-005`).
- Exact control over streaming, token metadata extraction, timeouts, and `residency_zone` privacy constraints.
- Minimal transitive dependency bloat and supply-chain exposure in core (`SEC-010`).

## Options Considered
1. **Option A: Internal `LLMGateway` Protocol with Thin First-Party Adapters (OpenAI-compatible/Ollama/vLLM, Anthropic, Gemini) + Optional LiteLLM Adapter Plugin.**
2. **Option B: LiteLLM Directly Coupled as Core LLM Dependency.**
3. **Option C: LangChain `BaseChatModel` Abstractions.**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Owned Protocol + Thin Adapters (+ Optional LiteLLM)** | Full control over normalized response, pricing catalog, streaming fallback token estimation, and `no_external_egress` enforcement; tiny core dependency footprint. | Must maintain 3–4 thin adapters directly (mitigated because OpenAI-compatible covers most local & hosted endpoints). |
| **B: LiteLLM Coupled Directly** | Instant 100+ provider coverage. | Heavy transitive dependency tree, fast-moving upstream behavioral quirks, and less deterministic control over error taxonomy/streaming telemetry. |
| **C: LangChain Wrappers** | Broad community integrations. | Pulls in large framework abstractions and conflicts with Conductor's clean domain contracts. |

## Recommendation
Adopt **Option A**: Own the `LLMGateway` Protocol, capability registry, router, and cost meter inside `COMP-09`, shipping lean first-party adapters for major providers + OpenAI-compatible local servers, with LiteLLM supported purely as an optional community/plugin adapter.

## Consequences
- Core orchestration never imports vendor SDK types.
- Pricing updates live in a versioned, user-overridable pricing catalog (`FR-059`).

## Risks
- Provider API schema changes requiring adapter updates. *Mitigation:* Isolate each adapter behind contract tests and allow rapid optional fallback via the LiteLLM plugin.

## Reversal or Migration Strategy
Because every provider is hidden behind `LLMProviderAdapter`, adding or replacing an underlying client library affects only a single adapter module.
