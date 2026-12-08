<div align="center">

# Rezvy Davi

**Backend Programmer · Distributed Systems & API Architecture**

Designing fault-tolerant server-side systems, high-integrity data layers, and scalable SaaS infrastructure.

[![GitHub](https://img.shields.io/badge/GitHub-RezvyDavi-181717?style=flat-square&logo=github)](https://github.com/RezvyDavi)
<!-- Uncomment dan isi jika ingin menampilkan kontak -->
<!-- [![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/USERNAME) -->
<!-- [![Portfolio](https://img.shields.io/badge/Web-Portfolio-0F172A?style=flat-square&logo=googlechrome&logoColor=white)](https://domain-anda.com) -->
<!-- [![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:email@domain.com) -->

</div>

---

## Engineering Philosophy

I build backend systems where **correctness under concurrency** and **operational predictability** come first:

- **Consistency & Atomicity** — Eliminating read-then-write race conditions through database transactions, advisory/row locks, and atomic Lua scripts.
- **Retry-Safe APIs** — Designing idempotent endpoints, bounded retries, and deterministic state transitions.
- **Security by Default** — Fail-closed authorization boundaries, strict tenant isolation, and input/overflow validation.
- **Maintainable Architecture** — Framework-independent core domain logic separated from transport and storage adapters.

---

## Backend Architecture & Capabilities

```mermaid
flowchart LR
    Client["Clients / Gateways"] --> API["API Layer (Auth, Rate Limit, Idempotency)"]
    API --> Domain["Core Domain & Business Rules"]
    Domain --> Cache["Redis (Atomic Counters & Cache)"]
    Domain --> DB["PostgreSQL / MySQL (Authoritative State)"]
    Domain --> Queue["Async Workers & Event Pipelines"]
```

| Domain | Focus Areas |
|---|---|
| **API & Transport** | RESTful design, request validation, idempotency keys, middleware, structured error contracts |
| **Data & Persistence** | Schema & index design, ACID transactions, optimistic/pessimistic locking, zero-downtime migrations |
| **Caching & Concurrency** | Cache-aside & write-through strategies, TTL management, distributed locks, atomic counters |
| **Multi-Tenancy & Auth** | RBAC/ABAC, entitlement & quota enforcement, tenant data isolation, token lifecycle |
| **Reliability & DevOps** | Containerization, CI/CD pipelines, structured logging, integration & concurrency testing |

---

## Tech Stack

| Category | Technologies |
|---|---|
| **Languages** | `PHP` · `TypeScript` · `Rust` · `SQL` |
| **Backend Frameworks** | `Laravel` · `Node.js` · `Axum` · `Actix Web` |
| **Databases & Cache** | `PostgreSQL` · `MySQL` · `Redis` |
| **Infrastructure & Tooling** | `Docker` · `Linux` · `Nginx` · `GitHub Actions` |

---

## Featured Project

### [`RezvyDavi/entitle`](https://github.com/RezvyDavi/entitle)
**Universal Entitlement & Usage Limit Engine**
- Framework-independent core separating domain rules from storage and HTTP layers.
- Atomic quota enforcement across **In-Memory**, **PostgreSQL** (`pg_advisory_xact_lock` + transactions), and **Redis** (Lua scripts + hybrid persistence).
- Supports multi-tenant overrides, idempotent consumption, and reserve/commit workflows.

---

<div align="center">
<sub>Open to collaborating on backend architecture, developer tooling, and high-reliability systems.</sub>
</div>
