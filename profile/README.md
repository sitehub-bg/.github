# sitehub

Multi-tenant backend platform that hosts **websites for organizations** —
schools first, then any organization type. Each tenant is a *website* identified
by subdomain; the platform serves a public API for the tenant sites + a mobile
app, an admin API for staff, and IAM (auth) — all behind a single public edge.

Built as a **Rust polyrepo** (hexagonal / ports-&-adapters), deployed on Fly.io.

## Architecture

```
            ┌───────────────────────── public ─────────────────────────┐
 client ───►│  sitehub-gateway  (axum REST + OpenAPI/Swagger)           │
            └───────────────┬───────────────────────────────────────────┘
                            │ tarpc (private 6PN)
            ┌───────────────┼───────────────┬───────────────┐
        sitehub-iam     sitehub-website  sitehub-admin   …(internal services)
            │                                              
        SurrealDB (per-context namespace) ── sitehub-datastore
```

- **Edge gateway** owns the public REST contract + Swagger; internal services
  speak **tarpc** (Rust-native RPC, no IDL — the wire messages *are* the domain
  commands) and are never publicly exposed.
- **Shared contracts & kernels** are published to a self-hosted private **kellnr**
  Cargo registry; each service consumes them by version.
- **CI/CD** is centralized as reusable GitHub Actions workflows.

## Repositories

### Backend
| Repo | What |
|---|---|
| [`sitehub-gateway`](https://github.com/sitehub-bg/sitehub-gateway) | public edge — axum REST + OpenAPI, tarpc client to the services |
| [`sitehub-iam`](https://github.com/sitehub-bg/sitehub-iam) | identity & access — login, tokens, sessions, passwords (tarpc service) |
| [`sitehub-website`](https://github.com/sitehub-bg/sitehub-website) | tenant website public API |
| [`sitehub-admin`](https://github.com/sitehub-bg/sitehub-admin) | admin panel API for website staff |
| [`sitehub-common`](https://github.com/sitehub-bg/sitehub-common) | shared leaf crates (error, contracts, http edge, config, storage kernel) |

### Infrastructure
| Repo | What |
|---|---|
| [`sitehub-ci`](https://github.com/sitehub-bg/sitehub-ci) | reusable CI/CD workflows (`rust-lib`, `rust-api`) |
| [`sitehub-kellnr`](https://github.com/sitehub-bg/sitehub-kellnr) | self-hosted private Cargo registry |
| [`sitehub-datastore`](https://github.com/sitehub-bg/sitehub-datastore) | SurrealDB deployment (per-environment) |

### Documentation
| Repo | What |
|---|---|
| [`sitehub-documentation`](https://github.com/sitehub-bg/sitehub-documentation) | architecture decisions (ADR/ODR), code style, ops runbooks |

## Stack

Rust (edition 2024) · axum · tarpc · SurrealDB · utoipa/Scalar · Fly.io ·
private kellnr registry · GitHub Actions.
