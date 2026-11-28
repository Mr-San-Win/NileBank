# Render + Neon deployment

The public educational demo runs as one Spring Boot service on Render Free, backed
by PostgreSQL in Neon. The frontend is packaged in the same executable JAR. The
application contains no real payment integration, and its balances are simulated.

## Delivery model

```text
main -> Maven/PostgreSQL verification -> tested runtime JAR/image -> GHCR
                                                                |
                                                manual digest selection
                                                                |
                                                        Render + Neon
```

GitHub Actions caches Maven dependencies, runs the full suite and frontend checks,
then builds `backend/Dockerfile.runtime` from the verified JAR. The runtime image is
smoke-tested against isolated PostgreSQL through a local TLS edge under a 512 MB
limit. A separate main-only job publishes the same artifact to GHCR. Pull requests
never publish or receive package-write permission.

Render pulls the finished image, so it does not download Maven dependencies. This
avoids the source-builder HTTP 429 failures encountered during initial deployment.
The original multistage `backend/Dockerfile` remains the local source-build option.

## Initial service setup

1. Create a Free Neon project and PostgreSQL 17 database. Keep credentials private.
2. Choose a matching application/database region where available; this demo uses Singapore.
3. In Neon Connect, select the database/role and disable connection pooling to obtain the direct hostname (without `-pooler`). A small Hikari pool supplies this single JVM and Flyway.
4. Wait for successful `verify` and `publish` jobs on the intended main commit.
5. Confirm the GHCR package can be pulled anonymously. Package visibility is separate from repository visibility; an owner may need to make the application package Public after reviewing it. Do not paste personal access tokens into chat.
6. Create a Render Web Service using **Existing Image**, select Free, and provide the verified immutable image digest. No repository root, Maven command or Dockerfile path is needed for an image-backed service.
7. Set the private environment variables below and health path `/api/v1/health`. Keep deployments manual initially.

Use the actual published digest from GitHub's image output/package version:

```text
ghcr.io/mr-san-win/nilebank@sha256:ACTUAL_PUBLISHED_DIGEST
```

The placeholder is not a deployable image. A commit-SHA tag identifies its source;
an immutable digest identifies the exact published image. Do not repeatedly deploy
an old digest expecting it to pick up new GitHub commits.

## Private environment

| Key | Value |
| --- | --- |
| `SPRING_PROFILES_ACTIVE` | `render` |
| `DB_URL` | `jdbc:postgresql://DIRECT_NEON_HOST:5432/DATABASE_NAME?sslmode=verify-full&sslfactory=org.postgresql.ssl.DefaultJavaSSLFactory` |
| `DB_USER` | The actual Neon role |
| `DB_PASSWORD` | Its private provider-generated password, copied directly from Neon to Render |
| `JAVA_TOOL_OPTIONS` | `-Xms64m -Xmx256m -XX:MaxMetaspaceSize=128m -XX:ReservedCodeCacheSize=48m -Xss512k -XX:ActiveProcessorCount=1 -XX:+ExitOnOutOfMemoryError` |

Do not enter `APP_PUBLIC_URL` for the first onrender.com deployment: the Render
profile reads the platform's `RENDER_EXTERNAL_URL`. Remove an empty row entirely;
an explicitly empty value overrides the fallback and is rejected. A manually
supplied canonical HTTPS origin takes precedence when adding a verified custom domain.
Render supplies `PORT`; do not set it manually. No TRUSTED_PROXY_REGEX variable is
needed for this profile.

These integrations default off in a fresh setup. The existing hosted demo now has
Google login enabled and owner-tested; its last configured audience is Testing.
Recent Google verification, SMTP recovery/email confirmation and new MFA enrollment
are separate configuration choices. Enable each only after its client, delivery
and encryption configuration is verified. Never remove encryption keys if users have already
enrolled MFA. See the dedicated authentication/security guides for activation.

Neon enforces password entropy upstream. The validator accepts shorter generated
credentials (at least 16 characters) only in the Render profile for a Neon hostname
with verify-full and Java certificate validation. Other deployment configurations
retain the 24-character policy. Never pad or edit a provider password; rotate it
at the provider if exposed, then update all clients. Secrets belong in Render's
private environment editor, not Git, screenshots, image layers or chat.

## HTTPS and proxy boundary

Render redirects public HTTP to HTTPS and terminates TLS before forwarding HTTP
to the container. RenderConfig marks its internal connector as secure with external
port 443. This profile does not implement TLS itself and must not be used on a
standalone publicly exposed HTTP server.

Forwarded client addresses are deliberately untrusted until real ingress peers
are verified. Caller-supplied forwarded headers cannot establish client identity.
The conservative socket-peer rate limiter can group unrelated visitors sharing an
ingress. Do not remove protection or trust arbitrary private ranges as a workaround.
Canonical callbacks/origins are explicit, and secure cookies/production validation
remain enabled. The Neon JDBC connection verifies the server hostname/certificate;
do not disable TLS verification to hide a configuration error.

## Updating the hosted application

1. Review and merge the intended PR into main.
2. Wait for both GitHub jobs to pass; inspect failures rather than deploying an unverified build.
3. Retrieve the newly published digest and verify anonymous registry access.
4. In Render Settings, edit Image/Source and select that digest, keeping credentials unset for a public image and preserving the environment.
5. Saving may start deployment. Otherwise use Manual Deploy, then inspect startup/health logs without sharing secrets.
6. Once Live, check health, frontend assets, authentication, ownership, CSRF and representative money/FX/finance/savings flows. A green deploy alone does not verify every feature.

Merges do not automatically replace a pinned digest. For documentation-only changes,
there is no application change that requires updating the live image. Database
migrations apply on startup; never edit applied V1–V18 files, reset the database or
copy workstation balances to resolve a deployment issue. See [rollout/rollback](DEPLOYMENT.md).

## Persistence, cold starts and limits

Render's filesystem and in-memory sessions are ephemeral. Neon retains the database;
restarts require signing in again. Free Render instances sleep with inactivity,
and Neon Free can suspend compute too. A custom domain changes the address, not
this behavior. Recurring generation resumes with bounded catch-up when awake.

Keep the free URL until functionality is verified. After adding a custom domain,
verify DNS/TLS, update APP_PUBLIC_URL and any enabled OAuth/recovery origins, and
retest. Google audience publication, SMTP setup, off-host backups, alerts, privacy/retention
and operator ownership remain separate responsibilities.

Local image smoke tests passed under a hard 512 MB limit with all 18 migrations.
Those checks do not benchmark Render's lower free CPU allocation or certify
availability, production readiness or disaster recovery. [Testing evidence](TESTING.md).

## Reproduce runtime packaging

First complete the Maven verification suite:

```sh
mkdir -p .tools/release-image
cp backend/target/nilebank-0.1.0.jar .tools/release-image/
docker build -f backend/Dockerfile.runtime -t nilebank:render-local .tools/release-image
python3 scripts/verify_render.py
```

Only the verified JAR enters the runtime build context. The QA script creates its
own disposable credentials, TLS certificate, containers and network; it does not
use the hosted database. Dependency/registry outages can still happen, but Maven
is no longer part of Render's deployment path.

References: [Render images](https://render.com/docs/deploying-an-image),
[platform variables](https://render.com/docs/environment-variables),
[Neon connections](https://neon.com/docs/get-started/connect-neon),
[Neon password policy](https://neon.com/docs/security/security-overview),
[pgJDBC TLS](https://jdbc.postgresql.org/documentation/ssl/).
