# Architecture

NileBank is a modular Spring Boot monolith serving its own HTML/CSS/JavaScript frontend. All funds are simulated. PostgreSQL stores account balances, successful-operation history and a separate personal-finance domain. No real bank or payment integration is present.

## Request and deployment flow

```mermaid
flowchart LR
  Browser[Browser] -->|HTTPS| Edge[Render TLS edge]
  Edge --> App[Single Spring Boot service]
  App -->|JDBC with certificate validation| Neon[(PostgreSQL 17 / Neon)]
  App -->|HTTPS / currency parameters only| Rates[Frankfurter pinned provider]
  GitHub[GitHub Actions] -->|Verify / test / publish| Registry[GHCR runtime image]
  Registry -->|Explicit digest / manual deployment| App
```

Local Compose replaces the managed services with a loopback application port and a private PostgreSQL container. The separate single-host production template additionally requires an operator-managed HTTPS ingress. Hosting a public educational demo does not establish production banking readiness.

## Layers and modules

| Layer/module | Responsibility |
| --- | --- |
| Controllers and DTOs | HTTP routing, request validation and explicit response contracts |
| Services | Ownership, eligibility, business rules and transaction boundaries |
| JPA/JDBC repositories | Persistence and explicit database locking |
| `auth`, `user`, `config` | UUID identity, password/OIDC sessions, optional recovery/MFA and security policy |
| `account`, `transaction`, `transfer` | Primary account, cash operations, audit history and internal transfers |
| `exchange`, `partner`, `savings` | Currency wallets, quotes/history, fictional-bank movements and simulated savings |
| `finance` | Manual entries, categories, budgets, recurrence and planning goals |
| `common` | Shared validation and controlled API errors |

The frontend uses same-origin Fetch requests and ES modules. Maven copies source assets from `frontend/` into the JAR during `process-resources`. There is no separate production frontend server, Node runtime or cross-origin authentication scheme.

## Relational model

Flyway **V1–V18** is append-only migration history; Hibernate validates the schema rather than creating it. [Migration inventory](MIGRATIONS.md).

| Domain | Tables and relationships |
| --- | --- |
| Internal identity | `app_users`: UUID, normalized unique email, optional BCrypt hash, credential version and optional confirmation timestamp |
| External identity | `auth_identities`: user FK, unique validated issuer/subject and one identity per provider/user |
| Primary banking | `bank_accounts`: unique owner, generated account number, THB, nonnegative fixed-precision balance and status |
| Financial history | `banking_transactions`: account FKs, unique reference, operation shape/amount constraints and immutable successful history |
| FX | `currency_wallets`, `exchange_quotes`: parent account, currencies, exact quoted amounts, provider provenance, expiry and execution identity |
| Fictional partners | `partner_connections`, `partner_movements`: owner account, simulated balance, consent/status and scoped retry results |
| Savings | `savings_accounts`, `savings_movements`: parent account, named THB balances, targets/status and immutable movements |
| Cash retries | `cash_requests`: account/operation/key uniqueness and original response snapshots |
| Personal finance | `finance_entries`, `finance_budgets`, `finance_categories`, `finance_recurring_rules`, `finance_occurrences`, `savings_goals` |
| Optional security | `password_reset_tokens`, `mfa_settings`, `mfa_recovery_codes`, `email_verification_tokens` |
| Schema bookkeeping | `flyway_schema_history`, `schema_metadata` |

Foreign keys and check/unique constraints protect relational shape and nonnegative balances. History indexes support account/time queries. PostgreSQL triggers reject audit updates/deletes; the schema owner can still alter those triggers. This is not an externally tamper-proof or double-entry ledger.

## Sessions and authentication

Password login uses BCrypt strength 12 and generic credential errors. Google OIDC is default-off; Spring Security handles authorization-code flow and ID-token validation, with state, nonce and PKCE. An adapter resolves validated issuer/subject to an internal UUID. Concurrent provisioning uses transactional uniqueness and fresh-transaction recovery. Email equality never grants ownership or silently links users.

Both methods use server-side sessions and the same UUID ownership rules. Login rotates the session ID and CSRF state; the SecurityContext is persisted. Logout invalidates the session. Cookies are HTTP-only and SameSite=Lax, with Secure required by deployment profiles. The browser obtains a masked token from `/api/v1/auth/csrf` and sends it on mutations, including password login/registration. Services enforce ownership independently of browser controls.

Credential versions revoke stale sessions after sensitive changes. When configured, TOTP leaves a primary login with pending-only authority until a factor is verified; banking APIs require full USER authority. Seeds are AES-GCM encrypted, counters prevent OTP replay and backup codes are hashed/single-use. SMTP reset/confirmation tokens are separately scoped, hashed, delivered, expiring and single-use. Optional integrations need external credentials/keys and deployment verification; they are not automatically active in the public demo.

[Authentication](AUTHENTICATION.md) · [Account security](ACCOUNT_SECURITY.md) · [MFA](MFA.md) · [Recovery](PASSWORD_RECOVERY.md)

## Money and concurrency

Persisted money uses BigDecimal and PostgreSQL fixed-precision numeric columns. Ordinary banking uses THB with at most two decimals and bounded positive amounts; foreign exchange uses currency metadata, including zero-decimal JPY. Monetary response DTOs use decimal strings to avoid JavaScript integer-range loss.

A service transaction groups balance changes, successful history and retry state. Every monetary mutation first locks its parent account row. Ordinary transfers lock both account UUIDs in deterministic string order; savings locks parent then child. Wallet/partner JDBC operations join the same transaction manager and obey the parent-account protocol. PostgreSQL's default READ COMMITTED isolation plus explicit locks prevents the intended overspending races; `@Transactional` alone would not.

Scalar pre-lock lookups avoid reusing stale managed balances. The version column is an additional safeguard. Lock ordering reduces deadlock risk, not a proof that deadlocks can never happen. Failed operations roll back all financial effects and produce no successful audit entry.

## Idempotency

Internal transfers persist the sender-scoped key with debit, credit and history; unique database constraints backstop the locking protocol. Identical retries return the original result; a different recipient/amount under the key conflicts. Rollback also rolls back the key.

Cash requests use account/operation keys when supplied (the UI supplies them). Savings and fictional-bank movements persist their own account-scoped retry parameters/results. Quotes use their persisted UUID as execution identity. These scopes are intentionally separate. Legacy cash calls without keys and manual tracker additions are not universally idempotent; after an uncertain response or reload, inspect history before creating a new operation.

## Foreign exchange and historical charts

1. Latest quotes request pinned CBM/ECB reference data over HTTPS before acquiring the money lock. Currency coverage, positive rates, common publication date and age are validated. There is no invented fallback.
2. Original decimal currency weights determine settlement directly. Round down once at the destination scale; the eight-decimal rate is approximate presentation data.
3. Persist source/destination amounts, provider/date metadata and a 120-second expiry.
4. Execution locks the owner account, checks status/ownership/expiry/funds and uses the persisted amounts atomically. Executed replay returns the original result.
5. Chart history is a separate read-only path: one pair, 7/30/90-day bounds, actual publication dates and a five-minute successful-response cache. Invalid/empty provider data produces a controlled error, never a generated curve. History never reprices or executes a quote.

All seven wallets exist. CBM is the default official reference source; ECB explicitly excludes MMK. These are daily/reference publications, not intraday market quotes. [Currency policy](CURRENCIES.md).

## Personal finance and savings

Manual entries, budgets and planning allocations never mutate banking balances. Monthly summaries derive income, expenses, category spending and comparisons using deterministic calculations. Owned category constraints prevent cross-user assignment; archiving preserves referenced records.

Recurrence follows a documented calendar policy with bounded catch-up, locks, a transactional cursor and unique occurrence tombstones. Deleted occurrences are not recreated by a retry. An idle/free application does not run background jobs while asleep; catch-up is bounded after it resumes. [Recurrence policy](PERSONAL_FINANCE.md).

Simulated savings accounts are actual child balances, separate from planning goals. A reviewed IN/OUT operation debits one balance, credits the other, appends audit/movement history and persists its retry result in one transaction. There is no interest accrual. [Savings](SAVINGS.md).

## Runtime and delivery boundaries

GitHub Actions verifies against PostgreSQL Testcontainers, checks frontend syntax/formatting, builds a runtime image from the tested JAR and smoke-tests it under 512 MB. A separate main-only job publishes to GHCR with package-write permission. Pull requests do not publish. Render pulls an explicit public image digest; a merge alone does not update the website.

Render's edge terminates public HTTPS. The Render profile deliberately trusts no forwarded client addresses until ingress peers are verified; its conservative socket-peer limiter may group visitors. Canonical URLs use Render's supplied origin unless explicitly overridden. JDBC verifies the Neon hostname/certificate. In-memory sessions end on restart, while PostgreSQL data persists.

[Render configuration](RENDER.md) · [Deployment and rollback](DEPLOYMENT.md) · [Operational tooling](OPERATIONS.md)

## Tradeoffs and limits

A modular monolith keeps session, transaction and same-origin behavior understandable. Balance rows and append-only history fit the educational scope but do not provide a production ledger/reconciliation system. A single in-memory session instance, free-host cold starts, provider dependency and operator-managed recovery/retention are explicit constraints. Passing tests are not a security certification, performance benchmark or regulatory assurance.
