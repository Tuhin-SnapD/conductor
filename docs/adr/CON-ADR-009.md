# CON-ADR-009 — Tool Execution Security

**ADR ID:** CON-ADR-009  
**Title:** Mandatory Deny-by-Default Policy Gateway with Parameter Constraints and Boundary Secret Injection  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §7, §12  

---

## Context
Tool invocation is the primary security boundary in multi-agent systems (`FR-029`–`FR-036`, `SEC-001`–`SEC-004`). Prompt injection in retrieved web pages, repos, or tickets can cause an agent to emit malicious tool arguments (e.g., path traversal, SSRF, data exfiltration, or destructive commands).

## Decision Drivers
- Enforce `NFR-005` (`100%` of tool calls mediated with zero bypass paths).
- Enforce `PDEC-003` (approval-gated default for consequential external/destructive actions).
- Prevent secrets from ever entering LLM context or execution traces (`SEC-001`).

## Options Considered
1. **Option A: Centralized Deterministic Policy Gateway (`COMP-06`) + Schema Validation + Parameter Predicates + Boundary Secret Injection + Untrusted Data Tagging.**
2. **Option B: Per-Tool Ad-Hoc Permission Checks Inside Individual Tool Functions.**
3. **Option C: LLM-Based "Guardrail Agent" Reviewing Tool Calls.**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Deterministic Policy Gateway** | Single non-bypassable enforcement point; uniform audit logging; supports canonical path/domain/SQL constraints and `ALLOW`/`DENY`/`REQUIRE_APPROVAL` outcomes. | Policy schema and predicate evaluators must be thoughtfully designed and tested. |
| **B: Per-Tool Ad-Hoc Checks** | Fast to write per tool. | Fragile, duplicated security logic; easy for plugin authors to forget checks, violating `NFR-005`. |
| **C: LLM Guardrail Alone** | Flexible semantic judgment. | Probabilistic and itself vulnerable to prompt injection; unacceptable as primary security boundary. |

## Recommendation
Adopt **Option A (Centralized Deterministic Policy Gateway)** as a mandatory synchronous gate inside `COMP-06`.

## Consequences
- Direct tool execution bypassing `COMP-06` is prohibited by architecture and lint rules.
- Tools never receive raw workspace secrets inside agent-visible arguments; `COMP-06` resolves `secret_ref` via `COMP-12` at execution time.

## Risks
- Overly restrictive default policies causing friction in local dev workflows. *Mitigation:* Provide clean, explicit `workspace` policy presets (`strict_supervised`, `dev_sandboxed`) while keeping `external_write` / `destructive` gated by default.

## Reversal or Migration Strategy
Policy rules evaluate against a standard `PolicyDecisionRequest` contract; rule engines can later add OPA/Rego or Cedar adapters behind `PolicyEvaluator` without changing tools or orchestration.
