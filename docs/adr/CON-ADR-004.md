# CON-ADR-004 — Agent Execution Isolation

**ADR ID:** CON-ADR-004  
**Title:** Risk-Tiered Three-Level Execution Isolation Model (Async Task, Subprocess/Worktree, Container Sandbox)  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §3.3, §7  

---

## Context
Different agent activities carry vastly different risk profiles: pure LLM reasoning (`Scenario 2`), repository patching (`Scenario 1`), and arbitrary code/data script execution (`Scenario 3`). Running everything in the control-plane process risks host compromise, while spinning up a fresh Docker container for every single LLM turn destroys latency and local DX (especially on Windows where Docker daemon access may be optional/restricted per `CON-RECON-001`).

## Decision Drivers
- Protect host filesystem, credentials, and control-plane database from untrusted tool execution (`SEC-004`).
- Keep pure LLM/API turns fast and lightweight (`NFR-004`).
- Ensure local MVP usability without mandatory containerization for safe workflows (`NFR-010`).

## Options Considered
1. **Option A: Risk-Tiered Isolation (Tier 1 Logical Async Context, Tier 2 Scoped Subprocess/Worktree, Tier 3 Ephemeral Container Sandbox).**
2. **Option B: Container-Per-Agent-Turn for All Execution.**
3. **Option C: In-Process Execution Only (No OS/Container Isolation).**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Risk-Tiered Isolation** | Low latency for LLM/API turns; strong sandboxing where code/files/untrusted tools run; works in MVP without Docker for Tier 1/2 while enforcing Tier 3 for arbitrary code. | Three execution adapter paths to test and maintain; must correctly classify tool isolation requirements. |
| **B: Container Everything** | Uniform OS isolation. | Severe cold-start latency per turn; breaks zero-Docker local dev; higher Windows/OneDrive mount friction. |
| **C: In-Process Only** | Simplest implementation. | Unacceptable security risk (`SEC-004`) for code execution, shell tools, or untrusted data scripts. |

## Recommendation
Adopt **Option A (Risk-Tiered Isolation)**. High-risk code/shell execution tools must declare `isolation_tier=container` (or fail closed with `POLICY_DENIED` if no sandbox runtime is available).

## Consequences
- `COMP-06` Tool Registry enforces an `isolation_tier` attribute on every tool definition.
- Tier 2 workspace/file tools operate inside per-run/per-branch scoped directories (`branch/{task_id}`) with canonical path enforcement.

## Risks
- Misclassified custom tools accidentally running at Tier 1 instead of Tier 3. *Mitigation:* Default custom arbitrary execution tools to Tier 3 and require explicit policy opt-in for lower tiers.

## Reversal or Migration Strategy
All tiers sit behind `ToolAdapter` / `SandboxRunner` Protocols; upgrading all Tier 2 tools to Tier 3 containers requires only configuration/policy updates.
