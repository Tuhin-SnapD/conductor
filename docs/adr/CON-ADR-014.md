# CON-ADR-014 — Multi-Tenancy Strategy

**ADR ID:** CON-ADR-014  
**Title:** Workspace-Scoped Schema Design in V1 (`default` Workspace) Enabling Non-Breaking Multi-Tenant RBAC in V2  
**Status:** Proposed  
**Date:** 2026-12-15  
**Revision:** 1.2 (Hardened per `TASK 003B`: explicit repository interface enforcement & API key security alignment)  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §2.7, §9, §12  

---

## Context
Per `CON-PRD-001` §5.2 (`Capability 20`), multi-user and multi-workspace support is **Won't have in v1** and targeted for **V2**, while `FR-076` proposes including `workspace_id` / `owner_id` scoping in V1 models so V2 does not require breaking schema rewrites (`ASSUMP-001`).

## Decision Drivers
- Avoid V1 delivery bloat from premature SSO/SAML, complex RBAC UIs, and org billing (`CON-PRD-001` §16.1).
- Prevent painful database migrations and cross-data leakage when V2 introduces multiple teams/workspaces.
- Maintain API security even in V1 single-team self-hosted deployments (`SEC-006`).

## Options Considered
1. **Option A: Logical `workspace_id` + `project_id` Columns & `IdentityContext` Middleware in V1 (Single Default Workspace + Token Auth), Expanding to Full Multi-Workspace RBAC/OIDC in V2.**
2. **Option B: Omit All User/Workspace/Identity Concepts Until V2.**
3. **Option C: Build Full Multi-Tenant RBAC, OIDC, and Database-Per-Tenant Isolation in V1.**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Workspace-Scoped V1 + V2 RBAC** | Keeps V1 lean while making `workspace_id` mandatory in every repository query, memory namespace, and audit event; smooth V1->V2 upgrade. | Minor discipline required in V1 to pass `RequestContext(workspace_id, actor_id)` through service calls. |
| **B: Zero Identity/Scope in V1** | Slightly fewer columns in V1. | Causes breaking API, DB migration, and memory-namespace refactoring in V2. |
| **C: Full Multi-Tenancy in V1** | Ready for SaaS immediately. | Violates V1 MoSCoW scope (`Capability 20 = Won't have in v1`) and delays core orchestration reliability. |

## Recommendation
Adopt **Option A**: Include `workspace_id`, `project_id`, and `actor_id` in core entities, `MemoryRecord` scopes, `ToolPermission`, and `AuditEvent` from Day 1, backed by scoped token/API-key auth in V1 (`SEC-006`), and layer OIDC + RBAC (`Admin`, `Author`, `Approver`, `Viewer`) + optional row-level security in V2.

## Consequences
- Every repository method in `COMP-10` requires an explicit `workspace_id` argument (or typed `WorkspaceScope` dependency) enforced by static typing and automated cross-workspace isolation tests—preventing ambient/unscoped queries even in V1 single-operator `default` workspace mode.
- V1 API keys (`cnd_live_<key_id>_<secret>`) use HMAC-SHA256 hashing, least-privilege scopes (including `reconciliations:decide`), overlapping rotation windows, and immediate revocation (`CON-ARCH-001` §12).

## Risks
- A V1 developer forgetting to filter a query by `workspace_id`, creating latent V2 tenant-isolation bugs. *Mitigation:* Enforce `workspace_id` as a required parameter on all `COMP-10` repository interfaces and add cross-workspace isolation tests early.

## Reversal or Migration Strategy
Shared-schema logical isolation (`workspace_id`) can later add PostgreSQL Row-Level Security (RLS) or shard dedicated enterprise tenants onto isolated DB instances behind `COMP-10` connection routing without changing application code.
