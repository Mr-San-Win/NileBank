# Demo walkthrough

NileBank uses fictional accounts and simulated money. No real bank details, payment
cards or financial records are required. The [hosted demo](https://nilebank.onrender.com/)
may need time to wake after inactivity; the [local Docker setup](../README.md#run-locally)
is useful for a predictable presentation.

## Banking flow

1. Register a fictional profile, sign in and create a primary account. Its opening balance is zero.
2. Deposit 1,000.50 simulated THB and withdraw 100.25. Confirm the 900.25 balance and persisted history.
3. Create a second user/account in a separate browser profile or private window and copy its account number. Ordinary tabs share a session cookie.
4. Transfer 250.25 from the first account to the second. Review before confirmation, then verify the sender has 650.00 and the recipient 250.25, with matching reference.
5. Try an insufficient-funds withdrawal. Confirm it fails without adding a successful history entry.

Discuss the difference between transaction atomicity, row-lock concurrency control
and idempotent retries. A timeout does not prove an operation failed: inspect
history and reuse the original retry key where supported.

## Currency exchange

Open Currency exchange. Inspect all seven wallets and the source/publication date.
Change From/To to select the chart pair, then try 7D, 1M and 3M. Expand the dated
rate table for an accessible alternative. Missing days are not fabricated and the
chart does not represent intraday market ticks.

Request a small conversion quote, inspect source/destination amounts, confirm and
check wallet balances/history. Quotes expire after 120 seconds. Persisted amounts
control execution, not the approximate display rate. JPY uses whole yen.

## Savings and personal finance

- Create a named THB savings account with an optional target. Move 100 from main
  to savings and 25 back; the combined balance is conserved.
- Record fictional manual income and an expense, set a category budget, inspect
  comparisons and edit/filter an entry. Explain that tracker records do not move
  simulated bank funds.
- Create a category and a monthly recurring entry beginning today. Refreshing must
  not duplicate a due occurrence. Planning goals remain distinct from funded savings.
- If demonstrating partner connections, identify them explicitly as fictional.

## Security settings

Show the available sign-in methods and password change/session revocation behavior.
Google Sign-In is active on the hosted demo and was owner-tested with an allowed
Google account. The OAuth audience was configured in Testing mode; do not assume
all Google users are allowed. SMTP delivery and authenticator enrollment still
require separate configuration.
Use deterministic local OIDC/SMTP fixtures and test-only encryption keys for a
security demonstration; never display real credentials or raw recovery tokens.

## Screenshots

Authenticated screens in the [gallery](../README.md#screenshots) were captured from
the running local Docker application using fictional profiles and actual persisted
operations. The sign-in screen came from the hosted app with Google enabled.
Historical chart data came from the configured provider. No real customer data is shown.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Render wake-up screen | Allow the free instance to start; a domain does not remove cold starts |
| Maven Central HTTP 429 on Render source build | Use the verified runtime-image delivery path in [Render setup](RENDER.md); do not repeatedly retry downloads |
| Missing database password locally | Edit ignored `.env`; do not post it |
| Docker/test startup fails | Start the Linux container engine; review `docker compose ps` and app/database logs without sharing secrets |
| Existing volume rejects a new password | Environment changes do not reset an initialized PostgreSQL role; update the actual role/clients deliberately |
| Session expires after deployment | Sign in again; database balances persist |
| FX unavailable | Check the provider/date/error; no fixed fallback is used |
| Code merged but website unchanged | Wait for image publication, then manually select the new digest in Render |

[Full testing instructions](TESTING.md) · [Deployment and rollback](DEPLOYMENT.md).
