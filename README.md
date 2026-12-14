# AMC — Access Monitoring Console

[![CI](https://github.com/DD01XC-docx/access-monitoring-service/actions/workflows/ci.yml/badge.svg)](https://github.com/DD01XC-docx/access-monitoring-service/actions/workflows/ci.yml)
[![CodeQL](https://github.com/DD01XC-docx/access-monitoring-service/actions/workflows/codeql.yml/badge.svg)](https://github.com/DD01XC-docx/access-monitoring-service/actions/workflows/codeql.yml)
[![Security](https://github.com/DD01XC-docx/access-monitoring-service/actions/workflows/security.yml/badge.svg)](https://github.com/DD01XC-docx/access-monitoring-service/actions/workflows/security.yml)

Self-hosted service that records every authentication attempt, locks brute-force attacks and turns the audit trail into a live security dashboard.

**Spring Boot 4.0 · Java 21 · PostgreSQL 16 · React 19 · TypeScript · Tailwind CSS · Docker**

> Portfolio and learning project. Built with production practices in mind, but not intended for production use.

## Highlights

- **Live security dashboard** — login activity by hour or day, alert levels, response time, top failed accounts and a recent event log, refreshed every 30 seconds.
- **Brute-force lockout** — five failed logins lock an email for 15 minutes and return `429` with `Retry-After`.
- **Full audit trail** — every login and signup attempt is stored with status, IP address and latency.
- **Hardened authentication**
  - The same `401` for an unknown email, a wrong password and a disabled account, so accounts cannot be enumerated.
  - Equalized login timing: BCrypt runs even when the user does not exist.
  - Passwords are capped at 72 bytes, the BCrypt input limit, so nothing is silently truncated.
  - Per-account PostgreSQL advisory locks keep parallel requests from slipping past the lockout.
- **One-command deploy** — a multi-stage Docker build ships the React app inside the Spring Boot jar.

## Quick Start

Requires Docker with Docker Compose.

```bash
# one-time: generate a signing key
printf 'JWT_SECRET=%s\n' "$(openssl rand -base64 32)" > .env
docker compose up --build
```

Open http://localhost:8080, create an account and sign in. Your logins appear on the dashboard.

## Architecture

```mermaid
flowchart LR
    Browser["React SPA<br/>(served by Spring Boot)"] -->|"REST + JWT"| API

    subgraph App["Spring Boot"]
        API["Controllers"] --> Auth["AuthService"]
        API --> Stats["AccessStatService"]
        Auth --> Lockout["LoginAttemptService"]
        Filter["JwtAuthenticationFilter"] -.-> API
    end

    Auth -->|"users, access events"| DB[("PostgreSQL")]
    Lockout -->|"failure count, advisory lock"| DB
    Stats -->|"analytics queries"| DB
```

- **Stateless auth.** The client sends a signed JWT on every request, and `JwtAuthenticationFilter` re-checks the account status each time.
- **Events.** Every auth attempt is written to `access_events` with status `SUCCESS`, `FAILED`, `LOCKED` or `REGISTER_FAILED`.
- **Lockout.** `LoginAttemptService` counts recent `FAILED` events per email. `LOCKED` and `REGISTER_FAILED` events are not counted, so blocked attempts do not extend the lock and duplicate signups cannot lock someone else out.
- **One jar.** The React app is built into the jar, and `SpaController` forwards client routes to `index.html`.

## Tech Stack

| Layer    | Technology                                                                 |
|----------|----------------------------------------------------------------------------|
| Backend  | Java 21, Spring Boot 4.0, Spring Security 7, Hibernate 7, Spring Data JPA, Bean Validation |
| Auth     | Stateless JWT (jjwt 0.12), BCrypt                                           |
| Database | PostgreSQL 16                                                               |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4, shadcn/ui, Recharts           |
| Data     | TanStack Query, react-hook-form, zod                                        |
| Testing  | JUnit 5, Mockito, MockMvc, Spring Security Test                             |
| Delivery | Maven (frontend-maven-plugin), Docker multi-stage build, Docker Compose     |

## Local Development

Requires JDK 21 and Docker. Node is optional, because Maven downloads its own.

```bash
# PostgreSQL on localhost:5444
docker compose up -d postgres
# API + built UI on http://localhost:8080 (needs .env from Quick Start)
./mvnw spring-boot:run
# optional: UI with hot reload on http://localhost:5173, proxies /api
npm --prefix frontend run dev
```

- `./mvnw package` builds the React app into the jar. Add `-Dskip.installnodenpm -Dskip.npm` to skip the frontend build.
- `./mvnw test` runs the backend tests. Mockito does not support JDK 25 yet, so use JDK 21. Integration tests start PostgreSQL 16 with Testcontainers and are skipped when Docker is not running.
- The schema is managed by Flyway (`src/main/resources/db/migration`); Hibernate only validates entities against it. A database created before Flyway is baselined as V1 on first start.

### Configuration

| Variable                      | Required | Default    | Description                                             |
|-------------------------------|----------|------------|---------------------------------------------------------|
| `JWT_SECRET`                  | yes      | —          | Base64-encoded HMAC key, at least 32 bytes when decoded |
| `JWT_EXPIRATION_MS`           | no       | `86400000` | Token lifetime in milliseconds (24 h)                   |
| `DB_PASSWORD`                 | no       | `root`     | PostgreSQL password                                     |
| `AUTH_LOCKOUT_MAX_ATTEMPTS`   | no       | `5`        | Failed logins per email that trigger a lockout          |
| `AUTH_LOCKOUT_WINDOW_MINUTES` | no       | `15`       | Lockout window in minutes                               |
| `APP_PORT`                    | no       | `8080`     | Host port for the Docker Compose app service            |

Locally, the variables are read from `.env` in the project root. The file is gitignored and loaded with `spring.config.import`. In production, set real environment variables instead. Without `JWT_SECRET` the application refuses to start.

## API

Every endpoint except `/api/auth/**` and the agent API requires `Authorization: Bearer <token>`.

| Method | Path                             | Description                                  |
|--------|----------------------------------|----------------------------------------------|
| POST   | `/api/auth/register`             | Create an account                            |
| POST   | `/api/auth/login`                | Authenticate and receive a JWT               |
| POST   | `/api/auth/check`                | Verify that a token is valid                 |
| GET    | `/api/profile/me`                | Current user's profile                       |
| GET    | `/api/access/stat/hourly`        | Successful and failed logins over `range`    |
| GET    | `/api/access/stat/alert-lvls`    | Failure intensity levels over `range`        |
| GET    | `/api/access/stat/sla`           | Login success rate                           |
| GET    | `/api/access/stat/top-failed`    | Accounts with most failures, last 24 h       |
| GET    | `/api/access/stat/agent-status`  | Accounts by role and status                  |
| GET    | `/api/access/stat/health`        | Database health                              |
| GET    | `/api/access/stat/responce-time` | Login latency distribution by hour           |
| GET    | `/api/access/logs/recent`        | Last 10 access events                        |
| POST   | `/api/agents/keys`               | Create an agent API key (shown once)         |
| GET    | `/api/agents/keys`               | List own agent keys (no secrets)             |
| DELETE | `/api/agents/keys/{id}`          | Revoke an own agent key                      |

`range` accepts `1h`, `24h` or `7d`.

**Agent API** (`/api/agent/**`) is for AI agent hooks and accepts only `X-AMC-Agent-Key: amc_<prefix>_<secret>`, never a user JWT; user endpoints never accept an agent key. Missing, wrong and revoked keys all return 401.

| Method | Path                  | Description                                 |
|--------|-----------------------|---------------------------------------------|
| GET    | `/api/agent/whoami`   | Key name and prefix, to check a hook setup  |

**Validation:** username 3–20 characters (letters, digits, `_`, `.`, `-`), a valid email up to 254 characters, and a password of at least 8 characters and at most 72 bytes.

| Status | Meaning                                                          |
|--------|------------------------------------------------------------------|
| 400    | Validation failed; the body maps each field to a message         |
| 401    | Invalid credentials, inactive account, or a missing or bad token |
| 403    | Authenticated, but access is denied                              |
| 404    | Agent key not found (or owned by another user)                   |
| 409    | Username or email already registered, or agent key limit (10) reached |
| 429    | Login locked; `Retry-After` gives the wait in seconds            |

## Testing

```bash
# skip the frontend build for speed
./mvnw test -Dskip.installnodenpm -Dskip.npm
```

54 tests cover:

- auth service logic: lockout, timing equalization, and an inactive account getting the same response as a wrong password;
- lockout window math with a fixed clock;
- DTO validation edge cases;
- the web layer with the real security chain and JWT filter (401, 404 and 429 paths, SPA routing);
- against a real PostgreSQL (Testcontainers): Flyway migrations, Hibernate schema validation and the native analytics SQL.

## Supply-Chain Security

Every pull request and push to `main` runs:

| Check | Tool | Fails the build on |
| --- | --- | --- |
| Static analysis (Java, TypeScript) | CodeQL, `security-extended` queries | results shown in the Security tab |
| Secrets in the full git history | gitleaks | any finding not reviewed in `.gitleaksignore` |
| Docker image vulnerabilities | Trivy | CRITICAL or HIGH with a fix available |
| Dependency updates | Dependabot (Maven, npm, Actions, Docker) | weekly PRs |

The jar embeds a CycloneDX SBOM of the Maven dependencies (`META-INF/sbom/application.cdx.json`), also uploaded as a CI artifact. GitHub Actions are pinned to commit SHAs. CodeQL and Trivy re-run weekly.

### Signed images

Every push to `main` publishes `ghcr.io/dd01xc-docx/access-monitoring-service` (tags `latest` and `sha-<commit>`). The image is signed by digest with [cosign](https://github.com/sigstore/cosign) keyless signing: the workflow's GitHub OIDC identity is the signer, and the signature is recorded in the public Rekor log. No signing key is stored anywhere.

```bash
# succeeds only for images built by this repository's workflows
cosign verify ghcr.io/dd01xc-docx/access-monitoring-service:latest \
  --certificate-identity-regexp '^https://github.com/DD01XC-docx/access-monitoring-service/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Project Structure

```text
src/main/java/com/dd01xc/service/
├── config/           Security chain, JWT filter
├── controller/       REST controllers, SPA route forwarding
├── model/            JPA entities and DTOs
├── repository/       Data access and analytics queries
└── service/          Auth, lockout, analytics
    └── exception/    Domain exceptions, global error handler
frontend/src/
├── components/       Layout and shadcn/ui components
├── features/         Dashboard widgets, landing preview
├── lib/              API client, session, validation schemas
└── pages/            Landing, login, signup, dashboard, profile
Dockerfile            Multi-stage build: frontend → jar → JRE runtime
docker-compose.yml    App + PostgreSQL with health checks
```

## Known Limitations

- No per-IP rate limiting on `/api/auth/**`. Signup reveals whether an email or username is taken.
- `access_events` has no retention policy and grows without bound.
- CORS is open to all origins, and `X-Forwarded-For` is trusted without a proxy allow-list.
- There is no role-based authorization beyond authenticated or anonymous.
- The login advisory lock and lockout queries are covered only by unit tests with mocks, not yet against a real PostgreSQL.

## Roadmap

- [x] JWT authentication with hardened login flow
- [x] Per-account brute-force lockout
- [x] React dashboard and landing page
- [x] Single-jar build and Docker Compose deployment
- [ ] Per-IP rate limiting
- [x] Testcontainers integration tests
- [x] Flyway migrations
- [ ] Admin role: disable accounts, browse full logs
- [ ] Production profile (restricted CORS, trusted proxies)
- [ ] CI pipeline

## License

Educational and portfolio use only. No license is granted for redistribution.
