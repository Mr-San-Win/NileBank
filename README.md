# NileBank

A full-stack digital banking simulator and personal finance platform built with **Java 21, Spring Boot and PostgreSQL**.

Designed around transactional consistency, concurrency-safe financial operations, scoped idempotency, secure authentication and automated integration testing. Features include virtual accounts, seven-currency exchange, savings, budgeting, recurring entries and Google Sign-In.

[![Java 21](https://img.shields.io/badge/Java-21-007396)](backend/pom.xml) [![Spring Boot 3.5.16](https://img.shields.io/badge/Spring_Boot-3.5.16-6DB33F)](backend/pom.xml) [![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-4169E1)](compose.yaml) [![Build and PostgreSQL tests](https://github.com/Mr-San-Win/NileBank/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mr-San-Win/NileBank/actions/workflows/ci.yml) [![275 tests passed](https://img.shields.io/badge/Verified_tests-275_passed-2e7d32)](docs/TESTING.md) [![MIT license](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

**[Live Demo](https://nilebank.onrender.com/) · [Architecture](docs/ARCHITECTURE.md) · [API Reference](docs/API.md) · [Testing](docs/TESTING.md)**

> **Educational simulation. All funds are fictional.** NileBank is not a bank, processes no real payments and connects to no real financial institutions. Use fictional profile details and never enter banking credentials.

![NileBank dashboard showing a simulated account balance and persisted transaction history](docs/screenshots/dashboard-desktop.jpg)

## Engineering Highlights

- **Transactional integrity:** debit, credit and history commit together or roll back together.
- **Concurrency safety:** PostgreSQL pessimistic row locks and deterministic multi-account lock ordering.
- **Scoped idempotency:** retry-safe transfers, persisted quote execution and operation-specific retry records.
- **Financial precision:** BigDecimal, fixed-precision numeric storage and one final currency-specific settlement rounding.
- **Authentication:** Spring Security sessions, Google OIDC, CSRF and UUID-based ownership checks.
- **Automated verification:** 275 recorded passing tests, including PostgreSQL integration and concurrency scenarios.
- **Container delivery:** GitHub Actions verifies and publishes tested images; Render releases are manual.

## Features

| Area | Implemented workflows |
| --- | --- |
| Banking | THB account, simulated deposits/withdrawals, reviewed internal transfers, paginated history |
| Currency exchange | THB/USD/EUR/MMK/SGD/JPY/CNY wallets, expiring quotes, atomic settlement and replay protection |
| Historical rates | Pair selection, 7D/1M/3M reference charts and a dated accessible table |
| Savings | Named THB accounts, targets, reviewed IN/OUT and immutable history |
| Personal finance | Manual income/expenses, custom categories, monthly budgets, comparisons, insights, planning goals |
| Recurring entries | Daily/weekly/monthly schedules, pause/resume, bounded catch-up and deduplication |
| Partner banks | Fictional connections/movements; no real bank access |
| Account security | Sessions, credential-change revocation, abuse controls, Google Sign-In |

Owner-tested Google login retains **Testing-mode audience** restrictions. Recovery/email and TOTP enrollment need configuration. [Activation status](docs/IMPLEMENTATION_STATUS.md).

Frankfurter supplies pinned CBM data; ECB coverage is narrower. These are **reference rates, not live trading prices**. No fabricated history/fallback rates.

## System Architecture

```mermaid
flowchart TB
  Browser["Browser: HTML, CSS, vanilla JavaScript"] -->|HTTPS| Edge["Render TLS edge"]
  subgraph App["Render: Spring Boot modular monolith, serving frontend and API"]
    Security["Spring Security: sessions and CSRF"] --> MVC["Spring MVC REST controllers"]
    MVC --> Modules["Banking, FX, savings and finance modules"]
    Modules --> Data["JPA / JdbcTemplate and Spring transactions"]
    Flyway["Flyway V1-V18 migrations"]
  end
  Edge --> Security
  Data -->|JDBC over TLS| DB[("Neon PostgreSQL 17")]
  Flyway --> DB
  Security -. OIDC sign-in only .-> Google["Google OpenID Connect"]
  Rates["Frankfurter: pinned central-bank references"] -->|Latest and historical rates| Modules
```

Spring Boot serves the same-origin frontend/API. Google participates only in OIDC sign-in. [Detailed architecture and database model](docs/ARCHITECTURE.md).

## Application Screenshots

Authentic screenshots: local Docker views use fictional profiles and persisted simulated transactions; sign-in shows the hosted Google-enabled app. Charts use actual reference-rate history.

| Exchange and historical rates | Income, expenses and budgets |
| --- | --- |
| ![Seven-currency wallets and historical exchange-rate chart](docs/screenshots/currency-exchange.png) | ![Personal finance tracker with category budgets and recorded entries](docs/screenshots/finance-tracker.png) |

<details>
<summary>View sign-in, savings and mobile screens</summary>

### Google-enabled sign-in

![Hosted NileBank sign-in screen](docs/screenshots/sign-in.png)

### Simulated savings

![Savings account target and reviewed transfer controls](docs/screenshots/savings.png)

### Mobile dashboard

<img src="docs/screenshots/dashboard-mobile.jpg" width="390" alt="NileBank dashboard at a 390-pixel mobile viewport">

</details>

## Technology Stack

| Responsibility | Technologies |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5.16, Spring MVC, Bean Validation |
| Database | PostgreSQL 17, Spring Data JPA, JdbcTemplate, Flyway |
| Authentication/security | Spring Security sessions, BCrypt, OAuth2 Client/OIDC, CSRF |
| Frontend | HTML/CSS, vanilla JavaScript ES modules, Fetch, self-hosted Manrope, SVG |
| Testing | JUnit 5, Mockito, Spring Boot Test, PostgreSQL Testcontainers, optional Chromium |
| Build/delivery | Maven Wrapper, Docker Compose, GitHub Actions, GHCR |
| Cloud | Render application hosting, Neon PostgreSQL; Google OIDC identity provider |

## Engineering Design Decisions

**Atomicity and concurrency.** Debit, credit, history and retry state share one transaction. Operations lock the parent account before checking balances; transfers lock accounts in deterministic UUID order. `@Transactional` supplies atomicity; the locking protocol prevents concurrent overspending. Ordering reduces, but does not eliminate, deadlocks.

**Idempotency.** Keys commit with financial changes. Identical retries return the original result; conflicting parameters fail. Transfers, cash, savings, partners and quotes have distinct scopes. Legacy cash calls without keys and manual finance additions are not universally idempotent.

**Precision.** BigDecimal and fixed-precision PostgreSQL numeric columns represent money. FX-001 uses original decimal weights and one final downward rounding: JPY has zero decimals, others two. Persisted source/destination amounts control execution, never approximate display rates.

**Identity.** Password/OIDC identities resolve to internal UUIDs; email equality never automatically links accounts. CSRF protects mutations; services enforce ownership. Google tokens stay server-side.

**Accounting boundaries.** Manual finance and recurring entries never debit bank balances. Savings accounts hold simulated funds through atomic transfers; planning goals are separate.

**Tradeoff.** This is a balance-based simulator with immutable successful-operation history, **not a production double-entry ledger**. [Consistency details](docs/BANKING_CONSISTENCY.md).

## Testing and Verification

Recorded local verification (28 November 2026): **275 passed · 0 failures · 0 errors · 0 skipped**, using PostgreSQL Testcontainers. Actions reflects main separately.

```sh
cd backend
sh mvnw -B clean verify
```

Requires Java 21 and Docker. Windows: `.\mvnw.cmd -B clean verify`. Reports: `backend/target/surefire-reports/`. No H2 substitute or silent Docker skip.

JUnit 5/Mockito/Spring Boot Test cover rollback, insufficient funds, concurrent withdrawals/transfers, idempotency conflicts, precision, quote expiry/replay, identity provisioning, OIDC failures, session security, authorization, CSRF, savings and recurrence. Browser checks exercise real controls, error recovery and desktop/390px layouts.

[Reproducible checks and evidence](docs/TESTING.md) · [GitHub Actions](https://github.com/Mr-San-Win/NileBank/actions/workflows/ci.yml)

## Run Locally

Requires Git, Docker with Linux containers/Compose, and network access for the first dependency/image download.

```sh
git clone https://github.com/Mr-San-Win/NileBank.git
cd NileBank
cp .env.example .env
# Set a local-only DB_PASSWORD in .env, then:
docker compose up --build
```

PowerShell: use `Copy-Item .env.example .env`. Open [localhost:8080](http://localhost:8080); database-aware health is `/api/v1/health`.

Loopback app access, private Compose PostgreSQL and a named volume preserve local boundaries/data. `docker compose down` retains the volume. Keep `.env` out of Git; editing it does not reset database passwords.

For host development, configure dedicated PostgreSQL via `DB_URL`, `DB_USER`, `DB_PASSWORD`; run `mvn -f backend/pom.xml spring-boot:run`. Spring Boot does not load Compose's `.env` automatically.

## Try the Live Demo

[Register fictional details](https://nilebank.onrender.com/), create a zero-balance account and deposit simulated funds. Use another browser profile/private window for a transfer recipient; ordinary tabs share a session. No shared public demo password.

Render Free cold starts can take a minute or longer. Password registration remains available alongside restricted Google Testing access. [Walkthrough](docs/DEMO.md).

## Deployment

**GitHub → Actions verification → tested JAR → runtime image → GHCR → manual Render deployment.** Neon persists data separately. Render pins an image digest: merges do not update the site automatically. Repository and deployed releases can differ.

Runtime-only images avoid Maven downloads on Render. [Setup](docs/RENDER.md) · [Release/rollback](docs/DEPLOYMENT.md).

## Security and Operational Limitations

Controls include BCrypt, HTTP-only SameSite=Lax/secure deployment cookies, session rotation/logout, CSRF and ownership checks. OIDC binds validated issuer/subject; browser storage holds no authentication secrets. Optional recovery uses hashed expiring single-use tokens; TOTP requires managed encryption keys/recovery codes.

Sessions end on restart; per-process limits and Render's proxy policy can group visitors. Rates may be delayed/unavailable. Inspect history after uncertain responses/reloads before retrying. Schema owners can alter audit triggers. Off-host backups, alerts, retention and support need an operator.

Public availability is not independent security assurance, a performance benchmark or regulatory compliance. [Security setup](docs/ACCOUNT_SECURITY.md) · [Operations](docs/OPERATIONS.md) · [Privacy](docs/PRIVACY.md).

## Repository Structure

```text
backend/                 Spring Boot, Maven Wrapper, migrations, tests, Dockerfiles
frontend/                HTML, CSS, ES modules and font assets
docs/                    Architecture, APIs, operations and screenshots
scripts/                 HTTP, browser, formatting and operational checks
infra/                   PostgreSQL initialization and HTTPS proxy template
.github/workflows/       Verification and gated image publication
compose.yaml             Local app and PostgreSQL
compose.production.yaml  Separate single-host deployment template
```

Maven packages `frontend/` into the JAR; generated `target/` copies are ignored. No separate frontend server is required.

## Documentation

[Architecture](docs/ARCHITECTURE.md) · [API](docs/API.md) · [Testing](docs/TESTING.md) · [Migrations](docs/MIGRATIONS.md) · [Authentication](docs/AUTHENTICATION.md) · [Currency policy](docs/CURRENCIES.md) · [Savings](docs/SAVINGS.md) · [Personal finance](docs/PERSONAL_FINANCE.md) · [Current status](docs/IMPLEMENTATION_STATUS.md)

## Maintainer and License

Maintained by [San Win](https://github.com/Mr-San-Win). Released under the [MIT License](LICENSE). The bundled Manrope font retains its [SIL Open Font License](frontend/assets/fonts/OFL-Manrope.txt).
