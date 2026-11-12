# Agent Instructions — ClickTrade Wiki

This repository is the GitHub wiki for the **ClickTrade** Private Bank /
Wealth Management platform. It holds project specification content in
markdown, organized as GitHub wiki pages.

## Repo structure

- `Home.md` — wiki landing page
- `_Sidebar.md` — navigation grouping all spec pages into Level 1 sections
- `*.md` at root — individual wiki pages (GitHub wiki UI only serves
  root-level markdown files; do **not** nest pages in subfolders)
- `skills/` — agent-agnostic skill definitions (portable across agent hosts)

## Level 1 sections (in `_Sidebar.md` order)

1. **User Manual** — end-user guidance (getting started, portfolio, orders,
   trading, statements, account settings)
2. **Business Functional Specification** — business rules per trade flow
   (Pre-Trade, At-Trade, Post-Trade)
3. **Technical Architecture Specification** — architecture, multi-tenancy,
   connectivity, data, infrastructure, security, operations
4. **Developer Guide** — getting started, build/test, APIs & SDKs, deployment

## Page naming conventions

Each section uses a prefix so related pages sort together and are easy to
find:

| Section | Prefix | Example |
|---------|--------|---------|
| User Manual | `User-` | `User-Getting-Started.md` |
| Business Functional | `Biz-` | `Biz-Pre-Trade-Order-Entry.md` |
| Technical Architecture | varies by concern | `Tenancy-Model-Isolation.md`, `Flows-Pre-Trade.md`, `Infra-Cluster.md` |
| Developer Guide | `Dev-` | `Dev-Getting-Started.md` |

## Captured technical decisions (from `Technical-Architecture-Overview.md`)

- **Stack:** Spring Boot Java, scaffolded with JHipster, evolved via JHipster
- **Web UI:** Angular vs React undecided; requires PWA, Push Notifications,
  Web Worker local caching
- **Data store:** PostgreSQL, using JSONB and full-text search
- **Integration layer:** Enterprise Integration Patterns; sync RPC vs
  fire-and-forget chosen per use case
- **API contract:** OpenAPI documented via Java annotations
  (`springdoc-openapi` / `springfox`), auto-generated at build time,
  grouped functionally by business domain
- **Real-time:** Server-Sent Events (server→client) and WebSocket
  (bidirectional), secured by Spring Security, with cross-instance
  broadcast support for multi-instance deployment
- **Multi-tenancy:** leaning toward per-Booking-Center PostgreSQL schemas
  with shared reference data (view-based "symlink" pattern), decision open
  pending a POC

## How to add a new spec page

1. Create `*.md` at the repo root using the section prefix convention.
2. Add a link to `_Sidebar.md` under the appropriate Level 1 section /
   subsection.
3. Commit with the project attribution line.

## Git conventions

Commit messages must end with:

```
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

Pull request descriptions must end with:

```
🤖 Generated with [Claude Code](https://claude.com/claude-code)
```
