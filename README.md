# NileBank

A digital banking simulator and personal finance tracker built with **Java 21, Spring Boot and PostgreSQL**. Explore virtual accounts, retry-safe transfers, seven-currency exchange, savings and budgeting through a same-origin web dashboard.

[Live demo](https://nilebank.onrender.com/) · [Architecture](docs/ARCHITECTURE.md) · [API](docs/API.md) · [Testing](docs/TESTING.md)

[![Build and PostgreSQL tests](https://github.com/Mr-San-Win/NileBank/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mr-San-Win/NileBank/actions/workflows/ci.yml)

> **Educational simulation. All balances and transfers are fictional.** NileBank is not a bank, does not process real payments and has no connections to real financial institutions. Use fictional details for password-based registration and never enter banking credentials.

![NileBank dashboard with simulated balances and transaction activity](docs/screenshots/dashboard-desktop.jpg)

## Try the demo

Open **[nilebank.onrender.com](https://nilebank.onrender.com/)**, register a fictional profile and create a virtual account. Accounts start at zero; add simulated funds using Deposit.

To try a transfer, create a second account in another browser profile or private window and copy its account number. Ordinary tabs share a login session. There is no shared public demo password.

The demo runs on Render Free with Neon PostgreSQL. It sleeps when idle, so the first visit can take a minute or longer. Restarting the application ends login sessions; persisted accounts and transactions remain in PostgreSQL.

Google Sign-In is enabled on the hosted demo and has been manually tested by the project owner. The OAuth client was configured in Testing mode: only allowlisted Google test users should be assumed to have access. Password registration remains available. Email recovery/confirmation and authenticator enrollment require separate configuration. See [authentication](docs/AUTHENTICATION.md) and [current status](docs/IMPLEMENTATION_STATUS.md).

## Features

| Area | What is implemented |
| --- | --- |
| Accounts and transfers | One primary THB account, simulated deposits/withdrawals, confirmation before transfers, account-number recipients and paginated history |
| Currency exchange | THB, USD, EUR, MMK, SGD, JPY and CNY wallets; dated reference quotes; atomic execution and replay protection |
| Rate history | Real daily publications, currency-pair selection, 7-day/1-month/3-month charts and an accessible data table |
| Savings | Named simulated THB savings accounts, targets, main-account transfers and immutable movement history |
| Personal finance | Separate manual income/expenses, owned categories, monthly budgets, comparisons and explainable summaries |
| Recurring entries | Daily/weekly/monthly schedules, pause/resume, bounded catch-up and duplicate protection |
| Demo partner banks | Explicitly fictional connections and simulated movements; no external bank access |
| Account security | Server-side sessions, CSRF, credential-change session revocation and authentication abuse controls |

Reference rates come from a pinned central-bank source through Frankfurter: CBM by default, or ECB with explicitly narrower currency coverage. They are **published reference data, not live trading prices**. Missing history is not fabricated, and provider failures do not silently substitute fixed rates.

## Screenshots

Dashboard, exchange, finance, savings and mobile screens were captured from the running local Docker application with fictional profiles and persisted simulated transactions. The sign-in screen was captured from the hosted app with Google enabled. The chart uses actual published historical data. These are application screenshots, not mockups.

| Currency exchange and rate history | Personal finance tracker |
| --- | --- |
| ![Seven-currency wallets and historical reference-rate chart](docs/screenshots/currency-exchange.png) | ![Income, expense, budget and category summary](docs/screenshots/finance-tracker.png) |

<details>
<summary>Sign-in, savings and mobile dashboard</summary>

### Sign-in

![NileBank sign-in screen](docs/screenshots/sign-in.png)

### Savings accounts

![Simulated savings account and transfer controls](docs/screenshots/savings.png)

### Mobile dashboard

<img src="docs/screenshots/dashboard-mobile.jpg" width="390" alt="NileBank dashboard on a 390-pixel mobile viewport">

</details>

## Technology

| Layer | Stack |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5.16, Spring MVC, Spring Data JPA, Spring Security, Bean Validation |
| Data | PostgreSQL 17, Flyway V1–V18, BigDecimal and fixed-precision numeric columns |
| Frontend | HTML, CSS, vanilla JavaScript ES modules, Fetch API, self-hosted Manrope font and SVG charts |
| Testing | JUnit 5, Spring Boot Test, Mockito, PostgreSQL Testcontainers, optional Chromium walkthroughs |
| Delivery | Maven Wrapper, Docker Compose, GitHub Actions and GitHub Container Registry |

Spring Boot serves both the packaged frontend and `/api/v1` APIs. No separate frontend server or JavaScript framework is required.

## Run locally

Install Git and Docker with a running Linux container engine and Compose support. The first build requires network access for container images and Maven dependencies.

```sh
git clone https://github.com/Mr-San-Win/NileBank.git
cd NileBank
cp .env.example .env
```

Set `DB_PASSWORD` to a local-only database password in `.env`, then start:

```sh
docker compose up --build
```

Open **[localhost:8080](http://localhost:8080)**. The health endpoint is `/api/v1/health`. On PowerShell, use `Copy-Item .env.example .env` instead of `cp`.

The application binds to host loopback; PostgreSQL is private to the Compose network. A named volume retains demo data. `docker compose down` stops the services without deleting that volume. Keep `.env` out of Git. Changing an environment password does not automatically change a role in an already initialized database.

For host Java development, set `DB_URL`, `DB_USER` and `DB_PASSWORD` in the process environment and run `mvn -f backend/pom.xml spring-boot:run` against a dedicated PostgreSQL database. Spring Boot does not automatically load Compose's `.env` file.

## Engineering design

```mermaid
flowchart LR
  Browser[HTML / CSS / JavaScript] -->|Session cookie + JSON + CSRF| Security[Spring Security]
  Security --> API[Controllers and DTO validation]
  API --> Services[Ownership and transactional services]
  Services --> Persistence[JPA / JdbcTemplate]
  Persistence --> DB[(PostgreSQL 17)]
  Flyway[Flyway migrations] --> DB
  Provider[Frankfurter / pinned central bank] -->|Reference data| Services
```

**Atomic money movements.** A transfer debits the sender, credits the recipient and records its history in one database transaction. Failures roll back the complete operation.

**Explicit concurrency control.** Monetary operations acquire PostgreSQL row locks before validating/changing balances. Two-account transfers use deterministic UUID ordering to reduce deadlock risk. `@Transactional` supplies atomicity; the locking protocol prevents concurrent overspending.

**Retry safety.** Transfer keys are persisted with the financial changes. Identical retries return the original result; different parameters under the same key are rejected. Cash requests, savings movements, partner movements and quote execution have their own documented retry scopes.

**Exact settlement.** The backend uses BigDecimal. FX computes from original decimal currency weights and rounds down once at the destination scale. Persisted source/destination amounts are authoritative; approximate display rates never determine execution amounts. JPY uses whole yen; the other enabled currencies use two decimal places.

**Separate accounting domains.** Manual income, expenses, budgets, planning allocations and recurring entries never automatically debit simulated bank balances. Savings accounts hold actual simulated funds and use explicit atomic transfers.

This is a balance-based simulator with immutable successful-operation history, **not a production double-entry ledger**. See [architecture](docs/ARCHITECTURE.md) and [banking consistency](docs/BANKING_CONSISTENCY.md).

## Verification

The latest recorded full local Maven verification passed **275 tests: 0 failures, 0 errors, 0 skipped** on PostgreSQL Testcontainers. The current release also passed GitHub's verification and image-publication jobs.

```sh
cd backend
sh mvnw -B clean verify
```

On Windows, use `.\mvnw.cmd -B clean verify` from `backend/`. Java 21 and Docker are required; PostgreSQL tests are not replaced with H2 or silently skipped. Reports are written to `backend/target/surefire-reports/`.

Coverage includes monetary precision, rollback, concurrent withdrawals/transfers, retry conflicts, quote expiry/replay/ownership, FX conservation, identity provisioning, OIDC protocol failures, sessions, CSRF, recurrence and savings. Frontend checks cover module syntax, exact currency formatting and real browser journeys at desktop and 390px mobile widths.

[Testing commands and evidence boundaries](docs/TESTING.md) · [GitHub Actions](https://github.com/Mr-San-Win/NileBank/actions/workflows/ci.yml)

## Security and operational limits

- BCrypt password hashing, HTTP-only SameSite=Lax cookies, secure deployment cookies, login session rotation and logout invalidation.
- Session-bound CSRF protection, including login and registration; ownership checks in backend services.
- OIDC identities bind validated issuer/subject to internal UUIDs. Matching emails never automatically link accounts.
- Optional recovery uses hashed expiring single-use tokens; optional TOTP uses encrypted seeds and one-time recovery codes. These features require real delivery/key configuration before activation.
- No passwords or authentication tokens in localStorage. API errors omit stack traces and password hashes.
- Sessions are in memory and do not survive application restarts. Authentication limits are per process; Render's deliberately untrusted forwarded-IP chain can group visitors by proxy peer.
- Legacy cash API calls without retry keys remain non-idempotent. After an uncertain response or page reload, inspect history before starting a new monetary operation.
- Database-owner privileges can defeat audit triggers. Public deployment does not establish independent security assurance, performance capacity or regulatory compliance.
- Off-host backup operations, monitoring, retention and user-data support policies require an operator. Do not enter real financial information.

## Deployment

GitHub Actions verifies the application, builds and smoke-tests a runtime image from the tested JAR, then publishes it to GHCR after a successful main-branch run. Render uses an **explicit image digest**; merging code alone does not replace the live image. Updates are deployed manually after verification.

The runtime-only path avoids Maven dependency downloads on Render, where shared-builder rate limits previously blocked source builds. Neon persists data separately from the ephemeral application container.

[Render + Neon guide](docs/RENDER.md) · [Deployment runbook](docs/DEPLOYMENT.md) · [Backup and monitoring tools](docs/OPERATIONS.md)

## Repository map

```text
backend/              Spring Boot source, Maven Wrapper, migrations and tests
frontend/             HTML, CSS, JavaScript and self-hosted font assets
docs/                 Architecture, APIs, configuration, operations and screenshots
scripts/              HTTP, browser, formatting and operational checks
infra/                PostgreSQL initialization and HTTPS proxy template
.github/workflows/    Verification and gated runtime-image publication
compose.yaml          Local application and PostgreSQL
compose.production.yaml  Separate single-host deployment template
```

Maven packages `frontend/` into the executable JAR's static resources during the build. Maintain source assets in `frontend/`; generated `target/` copies are ignored.

## Documentation

[Architecture](docs/ARCHITECTURE.md) · [API reference](docs/API.md) · [Demo walkthrough](docs/DEMO.md) · [Schema migrations](docs/MIGRATIONS.md) · [Authentication](docs/AUTHENTICATION.md) · [Currency policy](docs/CURRENCIES.md) · [Savings](docs/SAVINGS.md) · [Personal finance](docs/PERSONAL_FINANCE.md) · [Privacy](docs/PRIVACY.md) · [Current status](docs/IMPLEMENTATION_STATUS.md)

Maintained by [San Win](https://github.com/Mr-San-Win).
