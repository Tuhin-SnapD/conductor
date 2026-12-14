# CON-ADR-010 — Human Approval Architecture

**ADR ID:** CON-ADR-010  
**Title:** Durable Checkpoint Suspension with Cryptographic Payload Hashing and Single-Use Approval Grants  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §8  

---

## Context
Under `PDEC-003`, approval-gated execution is Conductor's default model. Workflows must pause cleanly at high-risk actions for hours or days, survive restarts (`NFR-002`), allow human inspection and safe edits (`FR-039`), prevent replay/tampering (`SEC-005`), and support emergency cancellation (`FR-040`).

## Decision Drivers
- Zero worker resource consumption while waiting for human approval.
- Cryptographic binding between what the human reviewed and what actually executes (`SEC-005`).
- Clean concurrency safety if multiple reviewers click approve simultaneously or a run is cancelled mid-wait.

## Options Considered
1. **Option A: Durable DB-Persisted `ApprovalRequest` + Run State Suspension (`WAITING_APPROVAL`) + Canonical `payload_sha256` Verification + Atomic Single-Use Transition.**
2. **Option B: In-Memory Blocking `asyncio.Future` / Webhook Wait Inside Worker Process.**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Durable State Suspension + Payload Hash** | Survives unlimited restarts; zero idle worker memory; tamper-evident; supports CLI, API, and Web Console uniformly. | Requires explicit checkpoint serialization before pause and rehydration on resume. |
| **B: In-Memory Blocking Wait** | Minimal code for short demos. | Fails `NFR-002` immediately on process restart; starves worker pools during human wait times. |

## Recommendation
Adopt **Option A (Durable State Suspension + Cryptographic Payload Hashing)**.

## Consequences
- Every `ApprovalRequest` stores `canonical_payload_json`, `payload_sha256`, `diff_preview`, `risk_tier`, `expires_at`, and `status`.
- Submitting a decision performs an atomic `UPDATE ... WHERE status = 'PENDING'` plus `expected_payload_sha256` match, returning `409 Conflict` on duplicate/stale submissions.
- `approve_with_edits` re-validates edited arguments through `COMP-06` schema & static deny checks before re-hashing and resuming.

## Risks
- External target state drifting between approval request creation and human approval hours later. *Mitigation:* Enforce configurable `expires_at` TTLs and surface staleness warnings in `UX-004`.

## Reversal or Migration Strategy
Notification channels (Console inbox, CLI poll, webhooks, Slack/email adapters) subscribe cleanly to `ApprovalRequested` events without altering core state-transition logic.
