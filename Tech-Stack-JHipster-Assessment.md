# Technical Stack — JHipster Capability Assessment

## Summary

JHipster is a reasonable starting scaffold for the ClickTrade platform, but it does **not** cover several of the stated requirements out of the box. Use it to generate the initial Spring Boot + frontend skeleton, and plan custom work for the gaps below.

## Match with ClickTrade requirements

| ClickTrade requirement | JHipster status | Detail |
|---|---|---|
| Spring Boot Java application | ✅ Built-in | JHipster generates Spring Boot apps (Java or Kotlin) with Maven or Gradle |
| Web UI framework choice (Angular vs React) | ✅ Built-in | Angular, React, and Vue are all first-class generator options |
| PostgreSQL data store | ✅ Built-in | PostgreSQL supported via Spring Data JPA, alongside MySQL, MariaDB, MSSQL, Oracle |
| WebSocket communication | ✅ Built-in optional | "WebSockets using Spring Websocket" available as a generator option |
| Authentication (JWT/OAuth2/OIDC) | ✅ Built-in | JWT, OAuth 2.0 / OIDC, and HTTP Session authentication all supported |
| API contract / OpenAPI | ⚠️ Partial / mismatch | JHipster's built-in is **swagger-codegen API-first** (you write the spec, it generates server stubs). Your requirement is annotation-first spec generation from Java code (e.g., springdoc-openapi) — this would replace or supplement JHipster's setup |
| PWA (Progressive Web App) | ❌ Not built-in | Not offered as a generator option. Community guides show it's possible with custom service-worker setup, but not JHipster-managed |
| Push Notifications | ❌ Not built-in | No browser Push API support in the generator |
| Web Worker local caching | ❌ Not built-in | Custom frontend code required |
| Server-Sent Events (SSE) | ❌ Not built-in | No generator support; would require Spring WebFlux/Reactor or custom Spring MVC endpoints |
| Multi-tenancy — schema per Booking Center | ❌ Not built-in | Not supported by JHipster. Open GitHub issue tracking the request; third-party blueprint exists (sonalake/generator-jhipster-multitenancy) but is not official. Schema-per-tenant via Hibernate multi-tenancy is custom Spring/Hibernate work |
| Cross-instance real-time broadcast | ❌ Not built-in | No built-in mechanism for fan-out across multiple Spring instances behind a load balancer; would require Redis pub/sub or similar |

## Recommended approach

1. **Generate with JHipster** — Spring Boot backend + chosen frontend (Angular or React) + PostgreSQL + authentication. This gets the core stack running quickly.
2. **Supplement OpenAPI** — Add springdoc-openapi (annotation-based) alongside or instead of JHipster's swagger-codegen setup, so the spec is generated from Java controller annotations and grouped functionally.
3. **Plan custom work for gaps** — PWA service workers, Push API, Web Workers, SSE, cross-instance broadcast, and Booking Center schema multi-tenancy all require custom implementation on top of the JHipster scaffold.
4. **POC before committing** — Before adopting JHipster long-term, verify that springdoc-openapi, SSE/WebSocket with cross-instance broadcast, and schema-per-tenant multi-tenancy can coexist cleanly with JHipster's generated structure and future JHipster upgrades.

## Sources

- [JHipster — Creating an application](https://www.jhipster.tech/creating-an-app/) — frontend frameworks, databases, authentication, WebSocket, Swagger/OpenAPI, build tools
- [JHipster homepage](https://www.jhipster.tech/) — overall capability summary
- [JHipster multi-tenancy issue](https://github.com/jhipster/generator-jhipster/issues/25028) — multi-tenancy not built-in
- [sonalake/generator-jhipster-multitenancy](https://github.com/sonalake/generator-jhipster-multitenancy) — third-party multi-tenancy blueprint
- [Building a PWA in JHipster](https://blog.ippon.tech/build-a-pwa-in-jhipster) — community PWA guide (custom, not built-in)

## Status

Assessment complete. Decision open: adopt JHipster as initial scaffold with known custom gaps, or evaluate alternative stacks.
