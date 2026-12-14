# CON-ADR-013 — Deployment Strategy

**ADR ID:** CON-ADR-013  
**Title:** Phased Deployment Model: Local `uv` Runtime (MVP) -> Docker Compose (V1) -> Kubernetes-Ready Stateless Containers (V2)  
**Status:** Proposed  
**Date:** 2026-12-15  
**Related Spec:** [CON-ARCH-001](../architecture/CON-ARCH-001.md) §13, §14.2  

---

## Context
`CON-RECON-001` verified a Windows development host with Python `3.12.10`, `uv 0.13.13`, Node `v24.22.3`, and Docker Desktop binaries (`docker 29.9.3`, `docker-compose v5.7.1`), while PostgreSQL/Redis are not natively installed and Docker daemon access was unverified in sandbox. Meanwhile, `PDEC-006` directs relocating the workspace outside OneDrive to `C:\dev\Conductor`.

## Decision Drivers
- Fast onboarding for open-source contributors without forcing Kubernetes (`NFR-010`).
- Reproducible V1 self-hosted deployment (`<= 4` core services).
- Clean path to horizontal scaling in V2 without re-architecting (`NFR-003`).

## Options Considered
1. **Option A: Three-Mode Progressive Deployment (Mode 1: Local `uv`/Python SDK; Mode 2: V1 Docker Compose; Mode 3: V2 Kubernetes/Scaled Topology).**
2. **Option B: Kubernetes-First (Helm/k3s/kind Required for Local Dev & V1).**
3. **Option C: Bare-Metal OS Service Installers Only (No Containers).**

## Pros and Cons
| Option | Pros | Cons |
| :--- | :--- | :--- |
| **A: Progressive (`uv` -> Compose -> K8s-Ready)** | Minimal friction in MVP; reproducible single-command V1 self-hosting via Compose; zero premature K8s tax while keeping containers stateless for V2 K8s. | Requires maintaining clean env-driven configuration across local and container profiles. |
| **B: Kubernetes-First** | Production parity for large enterprise clusters. | Severe operational overhead for individual developers and V1 small teams; hurts OSS adoption. |
| **C: Bare-Metal Only** | No Docker needed. | Poor reproducibility across Windows/macOS/Linux for PostgreSQL, `pgvector`, and container tool sandboxes. |

## Recommendation
Adopt **Option A**:
- **MVP:** Zero-container local Python `3.12+` `.venv` (`uv`) mode with SQLite WAL + `LocalRunner` (optional Compose for DB testing).
- **V1:** Official `compose.yaml` (`api`, `worker`, `console` static/reverse-proxy, `postgres` with `pgvector`) + health checks (`/health/live`, `/health/ready`).
- **V2:** Published Helm/Kubernetes manifests leveraging the already stateless API and worker containers.

## Consequences
- All configuration uses 12-factor environment variables / typed settings (`pydantic-settings`), never hardcoded host paths.
- Setup documentation explicitly highlights non-OneDrive local path (`C:\dev\Conductor`, `PDEC-006`) and Windows `python` vs. `python3` alias safety (`CON-RECON-001`).

## Risks
- Local Docker Desktop daemon issues on Windows hosts blocking Tier 3 container sandboxes. *Mitigation:* Tier 1/2 local workflows run without Docker, and sandbox availability checks fail closed with clear diagnostics when Tier 3 tools are requested.

## Reversal or Migration Strategy
Standard OCI images and externalized DB/queue configuration mean moving from Compose to Nomad, ECS, or Kubernetes requires only orchestration manifests—zero application code changes.
