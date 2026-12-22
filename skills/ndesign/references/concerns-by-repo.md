# Design Concerns Catalog (By Project Type)

Scan only the sections that apply to this repo. Keep relevant concerns; skip everything else. Never invent docs for concerns that do not apply.

## Shared Across Non-Trivial Projects
- Domain model & glossary (canonical terms, invariants, state machines)
- Testing & verification strategy (test seams, unit/integration/contract/E2E boundaries, built vs. proven-live criteria)
- Migration & legacy removal (`Build beside → switch → prove → remove`, caller migration, feature flags)
- Build milestones & explicit `Out of Scope`
- Lazy ADRs (`docs/adr/0001-*.md`) for hard-to-reverse trade-offs

## Frontend / UI
- Component & state hierarchy (server vs. client vs. URL state)
- UI states: loading, empty, error, offline, and optimistic update + rollback
- Responsive layout breakpoints and keyboard / WCAG accessibility
- Browser runtime, asset budgets, and visual/E2E verification

## Backend / API / Data
- Data model & storage choice, schemas, indexing, partitioning, and consistency (ACID vs. eventual)
- Caching strategy, TTL/invalidation, and zero-downtime migrations (expand-and-contract)
- External & internal contracts (REST/gRPC/GraphQL/WebSocket/IPC/CLI/event schemas, versioning, backward compatibility)
- Idempotency keys, pagination/filtering, rate limiting, and standardized error payloads
- AuthN/AuthZ (RBAC/ABAC, fail-closed checks), secrets handling, encryption, OWASP/SSRF protections, and PII retention/erasure

## Concurrency, Resiliency & Infrastructure
- Shared-state isolation vs. locking, ordering, timeouts, retries with backoff/jitter
- Failure modes: SPOFs, circuit breakers, graceful degradation, bulkheads, RPO/RTO & failover
- Observability: structured logs (no PII/secrets), correlation/trace IDs, bounded-cardinality metrics (SLIs/SLOs), health probes, symptom alerts & runbooks
- Deployment & infra: IaC, env parity, containers/orchestration, canary/blue-green rollouts, rollback steps, network isolation

## AI / Systems / Hardware
- Deterministic code vs. model boundary, safety floors, and no hardcoded message-meaning rules
- Prompt/raw-trace separation, zero user-text/model-output logging, and fixed event-code catalogues
- Model-tier routing, batching/cost minimization, and qualification/eval gates
- OS/kernel requirements (cgroups, namespaces, signals, firewall, sysfs, permissions), hardware adapters, startup/shutdown lifecycle
