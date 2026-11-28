# Verification guide

## Latest recorded results

The last full local clean Maven verification passed **275 tests, zero failures,
zero errors and zero skips** on 28 November 2026. The current main release also
passed [GitHub verification and image publication](https://github.com/Mr-San-Win/NileBank/actions/runs/46151848411).
These totals describe that recorded full run; individual CI runs remain the source
for their own results.

Current browser checks include real historical charts, pair/period selection,
provider-error recovery, public font/module loading and navy/white headings across
populated dashboard, history, finance and exchange tables. Desktop and 390px page
containment checks passed. Screenshot capture used only fictional local records.

## Mandatory backend suite

Java 21 and a running Linux Docker engine are required. PostgreSQL Testcontainers
uses `postgres:17-alpine`; no H2 substitute or silent Docker skip is used.

```sh
cd backend
sh mvnw -B clean verify
```

PowerShell may use `mvnw.cmd`. An existing local Maven cache can be passed with
`-Dmaven.repo.local=...`; that is optional and machine-specific. Results are in
`backend/target/surefire-reports/`. Tests create isolated PostgreSQL containers,
including migration upgrade fixtures, concurrency, OIDC protocol, session security,
finance recurrence and money conservation checks. They do not need Google secrets.

## Frontend checks

```sh
for file in frontend/*.js; do node --check --input-type=module < "$file"; done
node scripts/check_currency_format.mjs
```

Seven exact formatting assertions include JPY, MMK and balances larger than the
JavaScript safe integer range. This does not substitute for a browser walkthrough.

## Isolated browser walkthrough (Linux / WSL)

Optional Playwright tooling is separate from application and Maven dependencies.
Install it only when performing browser QA:

```sh
python3 -m pip install --target .tools/browser-lib -r scripts/requirements-browser.txt
PYTHONPATH=.tools/browser-lib PLAYWRIGHT_BROWSERS_PATH=.tools/pw-browsers \
  python3 -m playwright install chromium --only-shell
# Complete the Maven build first; do not repackage the JAR during the walkthrough.
python3 scripts/browser_walkthrough.py
```

Chromium needs its normal Linux shared libraries. The script starts a new disposable
PostgreSQL container with no persistent volume, generates its test-only password in
memory, starts the built JAR on a free loopback port, and cleans up only its own
process/container. It never connects to the existing Compose database. Runtime logs
are ignored under `.tools/`. All user profiles and financial activity are fictional.

It exercises real HTML controls and fetch requests: registration/login, account
creation, deposits/withdrawals, reviewed internal transfer, savings in/out, custom
categories, recurring generation, budgets, expenses, seven-currency wallets, a quote
and exchange, fictional partner linking/movement, history/settings navigation,
390px mobile overflow checks and logout. It also uses a loopback-only SMTP sink
to test recovery requests, same-tab reset links, fragment removal, new-password login
and revocation of an existing session. It supplies a random in-memory QA encryption
key and tests authenticator enrollment, OTP replay rejection, pending API denial,
TOTP login, code replacement/recovery login and factor removal. No real emails are sent. Google is disabled; its protocol is tested
against a deterministic local signed-token provider in the Maven suite.

The exchange walkthrough intentionally uses the configured real delayed-reference
provider. A provider/network failure fails this optional check; it never substitutes
invented rates. The mandatory Maven financial tests use fixed snapshots.

## Existing HTTP smoke scripts

`python3 scripts/smoke.py [base-url]` and `smoke_extensions.py [base-url]` run against
an already running app and create fictional persisted records there. Prefer the
isolated browser script when existing demo data must remain untouched. Older smoke
expectations must be reviewed whenever API contracts or currency coverage change.

## Evidence boundaries

Passing tests do not establish independent security assurance, performance capacity,
real Google consent/client configuration, or production readiness. Remote CI results
cannot include unpublished local commits. See implementation status for actual local
results and the deployment runbook for environment verification still required.

The isolated SMTP/Chromium walkthrough also verifies profile confirmation: an owned
request, same-tab fragment removal, explicit confirmation, no automatic login and
the verified state after signing in. All messages remain in the loopback QA sink.

## Runtime and operational checks

After the Maven suite packages the application, CI builds `backend/Dockerfile.runtime`
from a context containing the tested JAR, then runs `scripts/verify_render.py` against
a fresh PostgreSQL database through a local TLS edge under a 512 MB memory limit.
The main-only publish job uses that verified artifact; it does not rerun Maven on Render.

```sh
mkdir -p .tools/release-image
cp backend/target/nilebank-0.1.0.jar .tools/release-image/
docker build -f backend/Dockerfile.runtime -t nilebank:render-local .tools/release-image
python3 scripts/verify_render.py
python3 -m unittest discover -s scripts -p test_operations.py
```

Operational integration checks need GnuPG/OpenSSL and Docker; see
[operational tooling](OPERATIONS.md). They exercise disposable QA databases and
keys, not production backups. Source tests and local fixtures do not prove real
Google consent, inbox delivery or the public hosting environment is configured correctly.

The project owner subsequently confirmed a successful real Google login on the
hosted app. The public options endpoint independently reports Google enabled.
This manual check does not replace the deterministic OIDC regression tests or
establish Google-audience publication beyond allowlisted test users.
