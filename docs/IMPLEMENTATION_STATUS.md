# Project status

## Current checkpoint — 28 November 2026

The application is available at [nilebank.onrender.com](https://nilebank.onrender.com/).
It is a publicly hosted educational demo, not production banking software.
Source is merged into `main`; release images are verified and published by GitHub
Actions, then deployed manually to Render by immutable image digest. PostgreSQL
persists separately in Neon. The live stylesheet matched the repository during
this review and the database-backed health endpoint reported UP.

## Feature and activation matrix

| Area | Implementation | Hosted/external boundary |
| --- | --- | --- |
| Password authentication | Registration, BCrypt, sessions, logout, CSRF and credential-version revocation | Available in the demo |
| Google OIDC | Framework code flow, validated identity mapping, explicit linking/unlinking and optional recent identity proof | Enabled on the hosted app; the owner confirmed a successful real Google login. Last configured in Testing mode; broad public Google access is not assumed |
| Recovery and confirmation | Hashed delivered single-use tokens, SMTP transport, revocation and purpose separation | External SMTP setup required; public auth options reported recovery disabled |
| TOTP MFA | Encrypted seeds, pending-only login, OTP replay controls and one-time backup codes | Enrollment requires configured encryption keys; public activation not claimed |
| Banking | Primary THB account, cash operations, internal transfers, ownership, history and concurrency safeguards | Available with simulated funds |
| FX | Seven wallets, exact settlement, persisted expiring quotes and replay protection | Reference-provider availability/coverage still applies |
| Historical rates | Authenticated read-only 7/30/90-day series, pinned provider, actual dates, bounded cache and SVG/table presentation | Daily publications, not intraday trading prices |
| Savings | Named THB accounts, atomic IN/OUT, targets, status and immutable movement history | No interest accrual |
| Finance | Manual entries, owned categories, monthly budgets, comparisons, recurring rules and planning goals | Separate from bank balances; jobs do not run while the free host sleeps |
| Fictional banks | Simulated connections and movements with consent and retry scopes | No real institution integration |
| UI | Same-origin ES modules, self-hosted typography, responsive navigation and high-contrast table headings | Desktop and 390px browser checks passed; no formal accessibility certification |
| Operations | Secure profiles, environment validation, structured logs, health, encrypted backup tools and a deployment runbook | Off-host backup/alert execution and public operating policies need an owner |

## Verification evidence

- Latest recorded complete local Maven run: **275 tests, 0 failures, 0 errors, 0 skips**,
  using PostgreSQL 17 Testcontainers. No H2 replacement or silent Docker skip.
- Current main release: [verification and image publication passed](https://github.com/Mr-San-Win/NileBank/actions/runs/46151848411).
- Financial coverage includes exact decimals, rollback, simultaneous withdrawals,
  transfers, savings/FX concurrency and retry/replay conflicts.
- Authentication coverage includes signed local-provider OIDC callbacks, invalid
  protocol claims, identity races, CSRF/session changes, recovery and MFA boundaries.
- History coverage includes provider parsing, actual date bounds, invalid/missing
  data, caching, controlled errors and unauthenticated access rejection.
- Browser checks exercised actual forms, money flows, finance/savings, history,
  chart pair/period controls, error recovery and mobile overflow containment.
- The runtime image passed isolated HTTPS-edge banking checks under a hard 512 MB
  memory limit with all 18 migrations. Samples are not peak-load benchmarks.
- The documentation review captured six genuine current UI screens, with fictional local
  accounts for authenticated views and a public hosted sign-in screen. It did not create users or move money on the hosted service.

See [testing](TESTING.md) for the recorded run, commands, requirements and evidence boundaries.

## Readiness

| Environment | Assessment |
| --- | --- |
| Local development | Verified Docker setup and packaged frontend/backend |
| Integration tests | Verified on real PostgreSQL with isolated fixtures |
| Public educational demo | Running on Render/Neon; health and stylesheet checked |
| Production financial service | Not established and outside this simulator's purpose |

## Remaining limits

Google login is enabled and owner-tested on the hosted app; the public options endpoint independently reports googleEnabled=true. Publishing the OAuth audience beyond configured test users remains a separate decision. SMTP activation and inbox delivery checks remain external tasks.
Free hosting has cold starts and in-memory sessions end on restart. Provider rates
are reference data and can be unavailable. The conservative Render proxy policy
can group visitors for per-process authentication limiting. There is no distributed
session/rate-limit service, production double-entry ledger, reconciliation engine,
real payment processing or independent security/performance certification.

Off-host backup retention, recovery drills, monitoring/alerts, privacy retention,
user-data support/export/deletion policy and an explicit operator remain operational
responsibilities. Never delete financial records or rewrite migrations as a setup
workaround. [Deployment](DEPLOYMENT.md) · [Privacy](PRIVACY.md).
