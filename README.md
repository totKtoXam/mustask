# MUSTASK

A full-stack task tracker in the spirit of Jira, ClickUp, and Notion — covering organizations, projects, teams, configurable processes, work items, boards, iterations, rich-text editing, image uploads, Excel/CSV imports, and full-text search.

## Architecture

MUSTASK uses a hybrid **Onion + Vertical Slice** architecture on the backend and **Vertical Slice Design** on the frontend, with strict architectural boundaries enforced by automated tests.

### Backend (`src/backend/`, `Mustask.sln`)

- **`Mustask.Shared`** — Cross-cutting primitives with zero framework dependencies (`MustaskException` hierarchy, structured `ErrorParams`).
- **`Mustask.Domain`** — Pure domain model: entities, value objects, invariants, and domain rules across modules (`Boards`, `Dictionaries`, `Identity`, `Images`, `Imports`, `Iterations`, `Organizations`, `Process`, `Search`, `UserDirectory`, `WorkItems`).
- **`Mustask.Application`** — Vertical slices organized by feature (`Features/<Module>/<UseCase>`), each encapsulating its command/query, validator, handler, and response DTO, plus infrastructure abstractions.
- **`Mustask.Infrastructure`** — EF Core + PostgreSQL persistence, explicit migrations, `xmin` optimistic concurrency, HTML sanitization (AngleSharp), image processing pipeline (NetVips/libvips), and workbook import/export (Open XML SDK).
- **`Mustask.Api`** — ASP.NET Core Minimal APIs grouped by feature, centralized `ProblemDetails` exception mapping backed by a shared localized error catalog (`contracts/errors/`), OpenAPI + Scalar explorer, and OIDC session mediation.
- **`Mustask.ServiceDefaults`** — Shared .NET Aspire service defaults: OpenTelemetry tracing/metrics/logging (OTLP), HTTP resilience, health checks, and service discovery.
- **`Mustask.AppHost`** — .NET Aspire local orchestrator wiring the API, PostgreSQL, Keycloak, and the Vite frontend together without a separate Docker Compose stack.

### Frontend (`src/frontend/`)

- **`src/app/`** — Application shell, routing, navigation model, MUI theme tokens, and auth/access guards.
- **`src/features/`** — Self-contained vertical slices (`auth`, `boards`, `dictionaries`, `home`, `imports`, `iterations`, `organizations`, `process`, `uikit`, `workitems`) exposing only their `index.ts` entry point.
- **`src/shared/`** — Reusable UI kit (`shared/ui/`) wrapping MUI components, HTTP client and error handling (`shared/api/`), and pure utilities (`shared/lib/`).

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | .NET 10 (`net10.0`), ASP.NET Core Minimal APIs, EF Core 10, PostgreSQL (Npgsql), Gridify, Serilog, Scalar/OpenAPI |
| **Orchestration & Observability** | .NET Aspire 13, OpenTelemetry (ASP.NET Core, HTTP, Runtime, OTLP exporter) |
| **Identity & Access** | Keycloak (OIDC Authorization Code + PKCE via token-mediating API, JWT Bearer resource server, instance client roles + DB-backed organization & object-scoped permissions) |
| **Rich Content & Data** | AngleSharp (HTML5 sanitization), NetVips / libvips (image pipeline), DocumentFormat.OpenXml (XLSX import/export) |
| **Frontend** | React 19, TypeScript, Vite 7, Material UI (MUI) 9, TanStack React Query, React Router 7, TipTap |
| **Testing & Quality** | xUnit, Testcontainers (PostgreSQL & Keycloak), Vitest, Testing Library, MSW, Playwright E2E |

## Testing & Verification Gates

Quality is enforced through layered test suites and a single change-proportionate verification entry point (`scripts/verify.sh`) used both locally and in GitHub Actions CI (`.github/workflows/ci.yml`):

- **Backend tests** (`src/backend/tests/`):
  - `Mustask.Domain.Tests`, `Mustask.Shared.Tests`, `Mustask.Application.Tests` — Fast unit tests for domain invariants and use-case handlers.
  - `Mustask.Infrastructure.Tests` & `Mustask.Api.IntegrationTests` — Real PostgreSQL integration tests via Testcontainers, including concurrency/race tests.
  - `Mustask.Architecture.Tests` & `Mustask.Contracts.Tests` — Enforce Onion/VSA dependency rules, permission annotations, error catalog consistency, and Keycloak realm contracts.
- **Frontend tests** (`src/frontend/`):
  - Vitest + Testing Library + MSW unit, component, and page tests.
  - Static source guards (`kitGuard`, `colourLiterals`, `noRawHtml`, `e2eSessionGuard`) preventing UI kit bypasses, hardcoded colors, and unsafe HTML injection.
  - Playwright E2E suite (`e2e/`) running against a live Aspire stand.
- **Coverage floors** (`scripts/coverage-floors.json`), enforced in CI on merged reports:
  - Backend unit coverage: `Mustask.Domain` >= 90%, `Mustask.Shared` >= 70%, `Mustask.Application` >= 60%, `Mustask.Infrastructure` >= 30%, `Mustask.Api` >= 5%.
  - Backend integration coverage: >= 30%.
  - Frontend coverage (Vitest): >= 90%.

## Local Setup

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/) (pinned in `global.json`)
- [Node.js](https://nodejs.org/) 22+ (23 recommended for local development)
- Docker (for Aspire-managed PostgreSQL, Keycloak, and Testcontainers)

### 1. Configure User Secrets

`Mustask.AppHost` reads required local stand secrets from .NET User Secrets rather than hardcoding them:

```bash
dotnet user-secrets set Parameters:mustask-db-password "<db-password>" --project src/backend/Mustask.AppHost
dotnet user-secrets set Parameters:keycloak-admin-password "<admin-password>" --project src/backend/Mustask.AppHost
dotnet user-secrets set Parameters:keycloak-panel-client-secret "<client-secret>" --project src/backend/Mustask.AppHost
```

### 2. Install Frontend Dependencies & Start the Stand

```bash
cd src/frontend && npm ci && cd ../..
dotnet run --project src/backend/Mustask.AppHost
```

Aspire starts PostgreSQL, Keycloak (with the imported `mustask` realm), `Mustask.Api`, and the Vite dev server, and opens the Aspire dashboard with live logs and traces.

Default local ports (configurable via `Mustask.AppHost/appsettings.json` or `Ports__*` env vars):

- **Web Panel:** `http://localhost:3000`
- **API:** `http://localhost:5000` (Scalar API Explorer at `/scalar`, OpenAPI spec at `/openapi/v1.json`)
- **Keycloak:** `http://localhost:5010`
- **PostgreSQL:** `localhost:5432`

### 3. Apply Migrations & Seed Keycloak Users

Database migrations are applied explicitly rather than on API startup (see [docs/runbooks/local-migrations.md](docs/runbooks/local-migrations.md)):

```bash
export ConnectionStrings__mustask="Host=localhost;Port=5432;Database=mustask;Username=postgres;Password=<db-password>"
dotnet ef database update --project src/backend/Mustask.Infrastructure
bash scripts/keycloak-seed.sh
```

### 4. Run Tests & Verification

```bash
# Backend build & tests (Docker required for integration tests)
dotnet build Mustask.sln
dotnet test Mustask.sln

# Frontend lint, type-check/build, and unit tests
cd src/frontend
npm run lint
npm run build
npm test

# Change-proportionate verification (same entry point as CI)
bash scripts/verify.sh
```

## Documentation

- [Backend Conventions](docs/conventions/backend.md) — Onion + Vertical Slice rules, error handling, and API design
- [Frontend Conventions](docs/conventions/frontend.md) — Vertical Slice Design, shell, theme tokens, and UI kit rules
- [Testing Conventions](docs/conventions/testing.md) — Layer ownership and shared test kits
- [Architecture Decision Records (ADRs)](docs/adr/README.md) — Key architectural decisions and trade-offs
- [Local Migrations Runbook](docs/runbooks/local-migrations.md) — Applying and creating EF Core migrations
- [VM Deployment Guide](docs/deploy/vm.md) — Production release and deployment runbook
