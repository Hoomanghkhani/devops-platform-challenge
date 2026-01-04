# Architecture Decision Records (ADR)

This document serves as a log for all significant architectural decisions made in this project.

---

## ADR-001: Project Directory Structure

### Status
Accepted

### Date
2025-06-07

### Context
We are starting a new DevOps portfolio project. We need a way to organize both application source code and infrastructure configuration (IaC) in a single repository (Monorepo pattern). We need to ensure maintainability and separation of concerns.

### Decision
We will use a segregated folder structure at the root level:
* `apps/`: For all application source code (Microservices, Web apps).
* `infra/`: For all infrastructure definitions (Docker, K8s, Terraform).
* `docs/`: For project documentation, decisions, and architectural diagrams.

### Consequences
* **Positive:** Clear separation between "Dev" (apps) and "Ops" (infra) responsibilities.
* **Positive:** Easier navigation for new contributors.
* **Negative:** CI/CD pipelines might need complex path filtering (e.g., only trigger infra build if `infra/` changes).

---
