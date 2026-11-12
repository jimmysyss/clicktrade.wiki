# Technical Architecture Specification — Overview

## High-Level Requirements

The following is the initial requirement brief for the ClickTrade Private Bank / Wealth Management platform. These are the anchor constraints; detailed design (service boundaries, data models, integration patterns, deployment topology) will be added progressively.

### 1. Application Stack — Spring Boot + JHipster

- **Runtime:** Spring Boot Java application.
- **Scaffolding:** Generate the initial project skeleton with JHipster.
- **Evolution:** Subsequent upgrades and feature scaffolding are expected to be driven through JHipster (entity generation, client regeneration, dependency upgrades, etc.).
- **Implication:** Domain model and service layer should align with JHipster conventions so that JHipster can be re-run without destructive rework.

### 2. Web UI — Undecided (Angular vs React)

- A modern web UI is required; the framework choice (Angular or React) is open.
- Required browser capabilities:
  - **PWA** (Progressive Web App) — installable, offline-capable, service-worker-backed.
  - **Push Notifications** — real-time alerts to the client.
  - **Local Caching via Web Worker** — client-side data caching / processing off the main thread.
- These capabilities will be discussed per use case (pros/cons, complexity, browser support) before a framework and implementation path are selected.

### 3. Data Store — PostgreSQL with Advanced Features

- **Primary store:** Standard PostgreSQL.
- **Advanced PostgreSQL features to be used:**
  - JSON / JSONB columns for semi-structured data.
  - Full-text search.
  - (Additional advanced features to be enumerated as requirements emerge.)
- The schema should be designed to exploit PostgreSQL capabilities rather than treating it as a dumb relational store.

### 4. Integration Layer — Enterprise Integration Patterns

- Integration style driven by use case:
  - **Synchronous / RPC** — request-response where the caller needs an immediate result.
  - **Notification / Fire-and-Forget** — asynchronous, event-driven communication where the caller does not wait.
- Patterns and transport choices (message broker, HTTP, gRPC, etc.) will be selected per integration scenario.

### 5. API Contract — Web UI to Spring Server

- **Specification format:** OpenAPI (formerly Swagger).
- **Direction:** Spring Server exposes the contract; Web UI consumes it.
- **Documentation:** Java annotations on Spring controllers (e.g., `springdoc-openapi` / `springfox`), not hand-written YAML.
- **Generation:** OpenAPI spec generated automatically from the annotated Java code at build time.
- **Organization:** Endpoints grouped functionally (tags / grouping by business domain, e.g., Pre-Trade, At-Trade, Post-Trade, Reference Data, Tenant Administration).
- **Implication:** Controller methods, DTOs, and error responses must be annotated consistently so the generated spec is accurate and consumable by the Web UI (and potentially client SDK generation).

### 6. Real-Time Communication — SSE & WebSocket

- **Server-Sent Events (SSE):** Spring Server pushes notifications to the Web UI (server → client, one-way). Use cases: price updates, trade execution alerts, compliance notifications, order status changes.
- **WebSocket:** Bidirectional, full-duplex communication between Web UI and Spring Server (client ↔ server). Use cases: interactive trading, live order book, two-way chat/collaboration.
- **Spring Server support:** Both SSE and WebSocket must be natively supported on the Spring Boot server (Spring MVC or WebFlux for SSE; WebSocket / STOMP broker for WebSocket).
- **Authentication & Authorization:** Real-time endpoints must be secured — SSE connections and WebSocket handshakes authenticated and authorized per tenant/user (e.g., Spring Security, JWT propagation, tenant-scoped roles).
- **Cross-instance communication:** With multiple Spring Server instances behind a load balancer, a message published on one instance must reach clients connected to any instance (e.g., Redis pub/sub, Spring Cloud Stream, or database-based broadcast for SSE/WebSocket message fan-out).

## Open Decisions (to discuss next)

| Area | Open Question | Why It Matters |
|------|---------------|----------------|
| Web UI | Angular vs React | Affects PWA support, push notification implementation, JHipster compatibility, team skills. |
| PWA | Which use cases need offline vs online-only? | Drives service-worker complexity and local caching strategy. |
| Push Notifications | Browser push (Push API) vs in-app websocket/SSE notifications? | Different infrastructure and permission models. |
| Local Caching | Web Worker scope — read cache, write-through cache, or full offline queue? | Affects consistency model with the backend. |
| PostgreSQL | Which entities need JSONB vs normalized columns? Which search fields need full-text indexes? | Drives schema design and query performance. |
| Integration | Sync RPC vs fire-and-forget per integration partner (market data, execution venues, custodians, FX)? | Drives transport selection (HTTP/gRPC vs Kafka/RabbitMQ/etc.). |
| OpenAPI | Annotation library (springdoc-openapi vs springfox), grouping/tags convention, client codegen? | Affects spec accuracy, Web UI consumption, and JHipster upgrade compatibility. |
| Real-Time | SSE vs WebSocket per use case; WebSocket sub-protocol (STOMP vs raw); cross-instance broadcast mechanism? | Affects server stack, client library, and infra (Redis vs DB broadcast). |

## Next Areas to Drill Into

1. **Domain & subdomain boundaries** — what constitutes Pre-Trade, At-Trade, Post-Trade services.
2. **Multi-tenancy model** — database-per-tenant, schema-per-tenant, or shared-schema with tenant discriminator; implications for JHipster and PostgreSQL.
3. **API design** — REST vs GraphQL vs gRPC for internal/external clients; versioning strategy.
4. **Authentication & authorization** — OIDC/OAuth2, tenant-scoped roles, JHipster's built-in security vs custom; WebSocket handshake auth.
5. **Integration pattern catalog** — concrete patterns (Message Channel, Publish-Subscribe, Request-Reply, etc.) mapped to integration partners.
6. **API contract** — OpenAPI annotation conventions, functional grouping/tags, versioning strategy, and whether to generate client code for the Web UI.
7. **Real-time topology** — SSE vs WebSocket assignment per use case, cross-instance broadcast mechanism, connection affinity under load balancing.

---

*Status: High-level requirements expanded — six requirement areas captured (stack, UI, data store, integration layer, API contract, real-time communication). Ready to expand section by section.*
