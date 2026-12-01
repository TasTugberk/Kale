# Kale: handover

*Written by Claude (Anthropic's AI coding assistant), which wrote most of Kale's code under the project owner's direction between 2026-10-04 and 2026-11-04. As of 2026-11-05. Türkçe: [handover.tr.md](handover.tr.md).*

This is for the developers who take Kale over. It doesn't repeat what other files already say well. It tells you where to look, what's missing, and why things are the way they are.

**Language.** Sections 0–5 and 13 are in both languages. Sections 6–12 are technical and change with the code, so they are in English only. Two copies would soon disagree.

## Contents

0. [How to read this](#0-how-to-read-this)
1. [Kale on one page](#1-kale-on-one-page)
2. [Your first day](#2-your-first-day)
3. [Access, secrets, feeds, contacts](#3-access-secrets-feeds-contacts)
4. [Open work, risks and gaps](#4-open-work-risks-and-gaps)
5. [Suggested next steps](#5-suggested-next-steps)
6. [Architecture and domain](#6-architecture-and-domain)
7. [How data flows](#7-how-data-flows)
8. [Decision log: the alternatives and why](#8-decision-log-the-alternatives-and-why)
9. [Security, and a server-side production checklist](#9-security-and-a-server-side-production-checklist)
10. [Code tour: where do I change X?](#10-code-tour-where-do-i-change-x)
11. [Testing and how we work](#11-testing-and-how-we-work)
12. [Troubleshooting (server and dev stack)](#12-troubleshooting-server-and-dev-stack)
13. [Glossary](#13-glossary)

---

## 0. How to read this

**Reading order.** On your first day, read sections 1–4. Read the rest when you start on that part of the code.

**Where each kind of fact lives.** If two sources disagree, trust them in this order: the code, then `CLAUDE.md`, then this document, then `DESIGN.md`.

| File | What it is | How far to trust it |
|---|---|---|
| [CLAUDE.md](../../CLAUDE.md) | The rules and every **approved decision**, kept up to date with each PR. Claude Code also reads it as its instructions (see [section 11](#11-testing-and-how-we-work)). | The most current description in prose. |
| [docs/DESIGN.md](../DESIGN.md) | The **original brief** that the owner gave Claude on day one: requirements, phases, open items. | Historical. It describes what was asked for, not what was built. All of its "Open items" have been decided since (`CLAUDE.md`, "Decisions on the spec's open items"). Its phase list ends at 6; the admin UI came later as Phase 7. |
| [docs/design/phase-3-openiddict.md](../design/phase-3-openiddict.md) | The approved proposal for how OpenIddict's tables relate to our `applications`, and how keys are handled (option A). | Current. |
| [docs/design/locking.md](../design/locking.md) | Which code locks which rows, in which order, and why. | Current (new with this handover). |
| [docs/integration/](../integration/README.md) | For **teams whose applications use Kale**: quick start and full guide, TR and EN. Its samples were run against the stack. | Current. Keep it in step with any change an application would notice. |
| Code comments | The *why* behind lines that aren't obvious (a convention in this repo). | Current. Read them: they hold most of the reasoning. |

## 1. Kale on one page

**The problem.** The owner had several C# APIs, each with its own copy-pasted authentication code, so a bug fix had to be made in every copy.

**What Kale is.**
- **AuthService**: one central service that owns users, groups, applications, roles, operations and sessions. It's an OpenID Connect server (OpenIddict) with its own sign-in pages.
- **Kale.Auth.Client**: a thin NuGet package. An application adds it and protects endpoints with `[Authorize(MyOperations.X)]`. It holds no data: on each request it asks AuthService over gRPC (with caching) whether the session is active and which operations the session's role has.
- **Admin UI**: a Next.js app in Turkish and English where administrators manage everything.

**Who uses it.**

| Who | What they do |
|---|---|
| Application teams | Register their app, declare operations as a C# enum, and add the package (see `docs/integration`). |
| Administrators | Create users, groups and roles, and grant access, in the admin UI. |
| End users | Sign in on Kale's pages and pick a role when they have more than one. |

**State on 2026-11-05.**

| Phase (`DESIGN.md`) | State |
|---|---|
| 0 Environment, `CLAUDE.md` | Done |
| 1 Data model and migrations | Done |
| 2 Application registration and operation sync | Done |
| 3 OpenIddict, sign-in, role selection, sessions, tokens | Done |
| 4 Client package | Done; version **1.0.0** (`Directory.Build.props`) |
| 5 Invalidation events (outbox, gRPC stream) | Done; first built on RabbitMQ, which has since been removed (7.5) |
| 6 SampleApp end to end, everything in `podman compose` | Done; `scripts/smoke-test.sh` checks it |
| 7 Admin UI | Done; `scripts/browser-test.sh` checks it in a real browser |

Since then the work has been polish and fixes: restyling the sign-in pages, Windows support (paused, see section 4), clearer refusals in applications (401, 403 or 503, PR #100), and replacing RabbitMQ: invalidation events now reach applications over a gRPC stream from AuthService, so there is no message broker to run (PR #99).

All of this happened in one month: 67 merged PRs, each one feature branch. Each PR was reviewed by the `pr-reviewer` agent and approved by the owner.

**Not yet:** Kale has **never been deployed to production**. A production-like setup (Production environment, TLS on Kestrel for HTTP and gRPC behind a re-encrypting proxy, the Data Protection certificate, secrets as files, a backup restored) has been run on one Mac: the [production installation guide](../production/guide.en.md) walks through it, and `deploy/` holds it. Everything else has been run locally, on macOS (Apple Silicon) and Windows 10, with Podman. Section 9 lists what a first deployment has to settle.

## 2. Your first day

**Install:**
- the .NET SDK version in `global.json`
- Podman, with podman-compose 1.6
- Node 22
- git and jq

On Windows you also need Git Bash, because the scripts are bash. Kale was built on **macOS (Apple Silicon)** and every image is multi-arch.

**Windows.** It works, but with manual steps:
- Run the bash scripts from Git Bash.
- Behind the company's TLS-inspecting proxy, the Podman VM and the image builds must trust the proxy's certificate.

PR #68 (`scripts/dev-stack.ps1`) automates all of this but is paused (section 4). Its description lists every Windows problem found and how to get past it.

**Steps:**

1. Start Podman: `podman machine start`. Do this once after each reboot.
2. Tell Testcontainers where Podman is: create `~/.testcontainers.properties` with `ryuk.disabled=true` and a `docker.host` line.
   - **macOS:** `docker.host=unix://<socket>`. Get the socket with `podman machine inspect --format '{{.ConnectionInfo.PodmanSocket.Path}}'`.
   - **Windows:** `docker.host=npipe://./pipe/docker_engine`. Podman serves this pipe while its machine runs.
3. Start the stack: `./scripts/dev-stack.sh`. It creates `.env` and the secrets, builds the images, and starts PostgreSQL, the migration, AuthService, SampleApp and the admin UI. It prints the addresses:
   - AuthService: `http://auth.kale.localhost:8080/`
   - SampleApp: `http://localhost:8082/notes`
   - Admin UI: `http://localhost:8083/` (user `admin`). Get the password with `podman secret inspect --showsecret --format '{{.SecretData}}' kale_admin_password`.
4. Check that it works: `./scripts/smoke-test.sh` (a real sign-in, allow and deny by role, and a role edit arriving over AuthService's invalidation stream). Then `dotnet build && dotnet test`, and `(cd admin-ui && npm ci && npm test && npm run typecheck && npm run build)`.
5. Try it by hand:
   - In the admin UI, create a user, give them access to `sample` with a role, and sign in to SampleApp as that user.
   - Then take the role away and watch the next request get refused.
   - The admin UI's **Test token** page gives you a token without a web front end.
6. Read [docs/integration/quickstart.en.md](../integration/quickstart.en.md). It's how other teams see Kale.

**Stop the stack:** `podman compose down`. Adding `-v` also deletes the database. The next `dev-stack.sh` then recreates the database, the `sample` application and the first admin, with new client secrets for `sample` and the admin UI. The PostgreSQL and admin passwords are Podman secrets, not volumes, so they stay.

## 3. Access, secrets, feeds, contacts

*Placeholders: the owner fills these in before handing over.*

| What | Where / who |
|---|---|
| Repository | `github.com/TasTugberk/Kale`. **A personal account.** Move it to an organisation account, or add the new maintainers as admins: `<to fill>` |
| Project owner (decisions, approvals) | `<name, contact>` |
| Other people who know the system | `<names>` |
| NuGet feed for `Kale.Auth.Client` and `Kale.Auth.Contracts` | `<feed URL>`. Nothing is configured yet: `scripts/publish-client.sh <feed>` pushes to any feed you give it, with the API key on stdin. Version 1.0.0 is built but `<published? where?>` |
| Applications already using the package | `<list, or "none yet">` |
| Production / test environments | `<none yet>` |
| Production secrets: database password, admin UI client secret, Data Protection certificate and key | `<secret store, who has access>`. They must reach the services as files (section 9) |
| Production database backups | `<where, how often, who checks restores>`. See section 9 for what must be backed up together |
| Development secrets | Podman secrets on each developer's machine, created by `dev-stack.sh`: `kale_postgres_password`, `kale_sample_client_secret`, `kale_admin_password`, `kale_admin_ui_client_secret`. Nothing to hand over: every machine makes its own |
| Machine-specific setup not in the repo | `~/.testcontainers.properties` (section 2). User secrets for running AuthService with `dotnet run` (`scripts/dev-db.sh` writes them) and for applications (`scripts/register-app.sh`) |
| Claude Code setup | In the repo: `CLAUDE.md` and `.claude/agents/pr-reviewer.md`. Each user's Claude Code memory (notes it keeps between sessions) is on that user's machine, not in the repo. Anything in it that matters is in this document |

## 4. Open work, risks and gaps

The code review of 2026-11-12 ([docs/review/2026-11-12](../review/2026-11-12/00-summary.txt)) is where most of the work in #79–#129 came from; its summary says what became of each finding. Each row has a GitHub issue. Keep the backlog in the issues: add new work there, not here, and update this table only when an item closes or a new risk deserves a line.

| Item | Why it matters | Issue |
|---|---|---|
| **No CI** | Build, tests and image builds run only on developers' machines and through the `pr-reviewer` agent. Nothing stops a PR whose tests weren't run. | [#70](https://github.com/TasTugberk/Kale/issues/70) |
| **Never run in production** | TLS on Kestrel (for HTTP and gRPC, including the event stream), the Data Protection certificate, secrets as files and a backup restore have been run together once, on one machine ([production guide](../production/guide.en.md)), not yet on a real server. The Data Protection certificate can't be replaced (only one certificate decrypts the key ring). | [#72](https://github.com/TasTugberk/Kale/issues/72) |
| **Behind a TLS-terminating proxy** | AuthService reads `X-Forwarded-For`/`-Proto` from the proxies listed in `ForwardedHeaders:KnownProxies`/`KnownNetworks` (nothing by default), so such a proxy can send plain HTTP/1.1. gRPC still needs HTTP/2 over TLS (h2c is development-only), so the tried setup re-encrypts to Kestrel ([production guide §10](../production/guide.en.md#10-the-reverse-proxy)); plain-HTTP termination isn't tried. | Fixed by [#72](https://github.com/TasTugberk/Kale/issues/72) |
| **Two-step sign-in is opt-in** | Users change their own password and turn on two-step sign-in (an authenticator app, plus recovery codes) on Kale's own pages; admins set passwords and reset two-step sign-in (admin UI, `admin set-password`, `admin reset-two-factor`). Nobody has to use it unless `SignIn:RequireTwoFactor` is `true`, which applies to every user. The authenticator keys and recovery codes are stored as Identity stores them, in `user_tokens`, not encrypted: a copy of the database is enough to make codes. No "remember this browser", no SMS or e-mail codes. | [#71](https://github.com/TasTugberk/Kale/issues/71) |
| **Locking: a shared advisory lock and a possible deadlock** | `KeyRing` and `LastAdminCheck` both use advisory lock `(1002, 0)`, so key rotation and last-admin checks wait for each other (harmless, a two-line fix). Separately, two admins changing the same `auth` admin role at the same moment might deadlock; PostgreSQL would fail one request. Not reproduced ([locking.md](../design/locking.md)). | [#73](https://github.com/TasTugberk/Kale/issues/73) |
| **Registering operations doesn't invalidate client caches** | When an app redeploys with fewer operations or changed `[Implies]`, its instances keep the old effective operations for up to 5 minutes. | [#74](https://github.com/TasTugberk/Kale/issues/74) |
| **Admin UI sessions live in memory** | One instance only. A restart signs every admin out. | [#75](https://github.com/TasTugberk/Kale/issues/75) |
| **No secret-provider abstraction** | `DESIGN.md` asked for one. Secrets are files only. Decide whether files are enough. | [#76](https://github.com/TasTugberk/Kale/issues/76) |
| **Observability** | Only `GET /health`, which doesn't check the database. No metrics or traces. | [#77](https://github.com/TasTugberk/Kale/issues/77) |
| **Audit** | Only domain events (hooks), as decided. No stored record of who changed what. | [#78](https://github.com/TasTugberk/Kale/issues/78) |
| **PR #68: Windows dev stack, paused** | `scripts/dev-stack.ps1`. The pushed version works end to end. The fixes from the review sit **uncommitted** in another worktree on the owner's machine, and the company antivirus blocks the rewritten script as "malicious content". Decide: (a) ask IT to allow it as a false positive; (b) read the first admin's password inside a container from its Podman secret, so no secret passes through PowerShell; or (c) close it and document the Git Bash route. | [#68](https://github.com/TasTugberk/Kale/pull/68) |

**Limits by design** (decided, not bugs; change them only on purpose):
- One open session per user and application. Signing in again elsewhere ends the earlier session. The database enforces it (a unique index on not-ended sessions).
- Stopping a session (admin UI) ends only that application's sign-in. The device stays signed in to Kale itself (up to 8 h), so its other applications still sign in without a password. To make someone enter the password everywhere, disable the user or change their password.
- One superadmin level (`auth.Admin`). Application owners can't manage only their own roles.
- Groups are flat (no nesting).
- Deleting a user (admin UI, `admin delete-user`) is for good: their sessions stop (events), and their access, roles, group memberships and OpenIddict tokens go with them. Disabling keeps everything for later. The last admin can't be deleted, and an admin can't delete their own account. Correcting a user's names keeps them signed in; ID tokens carry the new names from the next refresh on (at most 10 minutes).
- An application is deleted (admin UI, `admin delete-application`) only after it was deactivated, and `auth` never: its open sessions stop (events), and its roles, operations, access rows and OpenIddict clients (with their tokens) go. Users and groups stay. Its key can be registered again afterwards, as a new application.
- Renaming an enum member creates a new operation, and the old one becomes obsolete.
- Each instance of a client application has its own cache. If a shared cache is ever needed, use Valkey, not Redis.

## 5. Suggested next steps

In this order:

1. **Ownership.** Fill in section 3, and move the repository to an organisation account (it carries the issues and PRs with it).
2. **CI.** Without it, every other change is a risk.
3. **A first deployment to a test environment**, following section 9. Settle the reverse-proxy question there.
4. **Two-step sign-in for everyone?** Decide whether to set `SignIn:RequireTwoFactor` (all users or none), and whether the authenticator keys should be encrypted in the database (section 4).
5. **Small fixes:** the shared advisory lock, and the cache invalidation after operation registration.
6. **Observability:** OpenTelemetry metrics and traces, and a database check in `/health`.
7. **Publish `Kale.Auth.Client` 1.0.0** to the company feed, and connect the first real application by following the integration guide. Its feedback is worth more than any other next feature.
8. **Decide on PR #68.**

---

## 6. Architecture and domain

### 6.1 Components

| Component | Owns | Doesn't |
|---|---|---|
| `src/AuthService` | The database (EF Core, migrations); OpenIddict (OIDC/OAuth endpoints, keys); sign-in pages (TR/EN); gRPC API for applications, including the invalidation stream; admin REST API; outbox; background jobs; admin CLI (`AuthService admin …`) | Call client apps |
| `src/Auth.Contracts` | `.proto` files: registration, sessions, roles, invalidation events. Published as `Kale.Auth.Contracts`. | Logic |
| `src/Auth.Client` | `AddKaleAuth<TOperations>()`, `[Authorize(...)]`, `[Implies(...)]`, policy provider, JWT validation, the app's own client-credentials token, gRPC lookups with caches, operation registration at startup, `InvalidationListener`. Published as `Kale.Auth.Client`. | Store anything beyond short caches |
| `admin-ui` | Next.js backend-for-frontend. Admins' tokens stay on its server. Pages for every admin task. | Touch the database: everything goes through `/admin/api` |
| `samples/SampleApp` | A minimal API using `Auth.Client` (`/notes`). End-to-end tests and the smoke test use it. | Anything else |

AuthService is also a client of itself. It is the application `auth`, with the operation `auth.Admin`, and it uses Auth.Client's `[Authorize]` (with lookups served in-process) to protect the admin API. Its cache gets every event from the same instance, in-process (`AdminInvalidationFeed`), so taking away admin rights works at once.

### 6.2 Runtime (the local compose stack)

```mermaid
flowchart LR
    browser([Browser])
    subgraph compose["podman compose (Development)"]
        ui["admin-ui<br/>Next.js BFF<br/>:8083"]
        auth["AuthService<br/>HTTP :8080 · gRPC h2c :8081"]
        sample["SampleApp<br/>:8082"]
        pg[("PostgreSQL<br/>:5432")]
        migrate["migrate<br/>(one-shot)"]
    end
    browser -- "admin pages" --> ui
    browser -- "sign-in pages, /connect/*" --> auth
    browser -- "API calls with bearer token" --> sample
    ui -- "/admin/api (admin's bearer token)<br/>/connect/token" --> auth
    sample -- "gRPC: registration, sessions, roles,<br/>opens the invalidation stream (app token)" --> auth
    sample -- "JWKS" --> auth
    auth -. "events over that stream" .-> sample
    auth -- "data, LISTEN kale_invalidation" --> pg
    migrate --> pg
```

- The **issuer** is `http://auth.kale.localhost:8080/` everywhere. Browsers and curl resolve `*.localhost` to this machine, and inside compose it's AuthService's network alias, with the same port. So the browser and SampleApp see the same token issuer and discovery URLs.
- Ports come from `.env`, and the defaults are shown above. They are published on `127.0.0.1` only. AuthService's gRPC port is published too, for an application you run with `dotnet run`.
- There is no message broker. Invalidation events go from AuthService to each application over a gRPC stream that the application keeps open (7.5).
- The `migrate` container runs `AuthService admin migrate` before AuthService starts. It needs only the database connection.

### 6.3 Trust boundaries

| Boundary | What crosses it | What protects it |
|---|---|---|
| Browser ↔ AuthService | Password, two-step sign-in codes, the `kale.signin` cookie (8 h, httpOnly, never seen by apps), authorization codes | HTTPS in production, Identity lockout (5 tries, 15 min, wrong passwords and codes together; an admin can end it early), an optional per-address limit on sign-in attempts (off by default: behind a proxy everyone would share it until #72), PKCE S256, registered redirect URIs |
| Browser ↔ admin UI | Only the `kale_admin_session` cookie (httpOnly). Tokens never reach the browser. | Same-origin checks on every change (`requireSameOrigin`), sign-out as POST |
| Admin UI ↔ AuthService | The admin's access token (bearer), the UI's client secret | `auth.Admin` checked on every call. The sign-in cookie never counts on the admin API (against CSRF). |
| Client app ↔ AuthService | The app's client-credentials token (`aud` = `urn:kale:auth-api`), gRPC | `AppCaller` policy: active application on every call; other applications' data is `NOT_FOUND` |
| Client app ↔ its users | User access tokens (`aud` = app key, `sid`, `sub`) | Local JWT validation (JWKS), then a session check and an operations check on every request, denying access if AuthService doesn't answer |

### 6.4 Domain model

```mermaid
erDiagram
    APPLICATION ||--o{ OPERATION : declares
    APPLICATION ||--o{ ROLE : has
    OPERATION ||--o{ OPERATION_IMPLICATION : implies
    ROLE ||--o{ ROLE_OPERATION : grants
    OPERATION ||--o{ ROLE_OPERATION : "granted by"
    USER ||--o{ USER_APPLICATION : "has access to"
    APPLICATION ||--o{ USER_APPLICATION : ""
    USER ||--o{ USER_ROLE : "holds directly"
    ROLE ||--o{ USER_ROLE : ""
    USER ||--o{ USER_GROUP : "member of"
    GROUP ||--o{ USER_GROUP : ""
    GROUP ||--o{ GROUP_ROLE : grants
    ROLE ||--o{ GROUP_ROLE : ""
    SESSION }o--|| USER : ""
    SESSION }o--|| ROLE : "uses one"
    SESSION }o--|| USER_APPLICATION : "needs"
    APPLICATION ||--|| OPENIDDICT_APPLICATION : "client_id = key"
```

Also: `server_keys` (signing and encryption keys), `data_protection_keys` (the key ring that encrypts them), `outbox_messages`, and OpenIddict's `openiddict_*` tables. The entities are in `src/AuthService/Domain`, and their mapping is in `Persistence/Configurations`.

- **Global vs per application.** Users and groups are global. Operations, roles, access rows (`user_applications`) and sessions belong to one application.
- **The database enforces this, not just the code.**
  - Composite foreign keys carry `application_id`, so a role can't be granted another application's operation, and a session can't use another application's role. Their names end in `_same_application`.
  - The `{appKey}.` prefix on an operation's name is checked by the database, so an application's key can't change once it has operations.
  - Constraints have explicit names (`ck_…`, `fk_…`) so an error says which rule fired.
  - Sessions **restrict** deleting their user, role or access row, because a cascade would remove sessions without sending a "session stopped" event.
- **Operations** come only from the application's enum, sent at startup. Administrators never create them. An operation the app stops declaring becomes **obsolete**, never deleted. It can no longer be granted, and it's left out of effective operations.
- **Implications.** `[Implies(OrderRead)] OrderCreate` means that holding `OrderCreate` also gives `OrderRead`. They're stored in `operation_implications` (replaced on each registration). Registration refuses loops (`OperationImplications.FindCycle`). The full chain is followed when a role's **effective operations** are computed (`EffectiveOperations`, `OperationImplications.Expand`), so endpoints declare only the lowest operation they need.
- **An ACTIVE session**, the one definition used everywhere (`Sessions/SessionCheck.cs`): `IsActiveAt(now)` (not ended, not past its absolute lifetime) **and** the user, the access row and the application are active **and** the user still holds the session's role, directly or through a group. `EndedAt` is the only record of "ended": there is no status column.

## 7. How data flows

The details and edge cases are in `CLAUDE.md` ("Decisions"). This section shows how the pieces connect.

### 7.1 Registering an application and its operations

1. An administrator creates the application in the admin UI, or with `scripts/register-app.sh` / `AuthService admin create-application`. `ApplicationService` creates our `applications` row and the OpenIddict client in **one transaction**. The client secret is shown once, and only its hash is stored.
2. The application starts. `Auth.Client` gets a client-credentials token, reads its operations enum (names and `[Implies]`), and calls the gRPC `RegisterOperations` in the background.
   - It retries with growing waits (up to 30 s), except on `INVALID_ARGUMENT` (a bad name or a loop), which it logs.
   - Several instances may register at once. A per-application advisory lock makes them take turns.
3. An administrator creates roles, grants operations, and gives users access and roles.

### 7.2 Sign-in

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as Client app (web)
    participant K as AuthService
    participant DB as PostgreSQL
    B->>A: open a protected page
    A->>B: redirect to K /connect/authorize (code + PKCE S256)
    B->>K: /connect/authorize
    alt no kale.signin cookie
        K->>B: login page (TR/EN)
        B->>K: user name + password (Identity, lockout)
    end
    K->>DB: UserSignIn: lock user (FOR SHARE), check active app + user + access row
    alt several eligible roles, no usable default
        K->>B: /account/select-role
        B->>K: chosen role (kale_role)
    end
    K->>DB: end the user's earlier open session in this app (SessionStopped to outbox), insert Session
    K->>B: redirect to A with code
    B->>A: code
    A->>K: /connect/token (code + verifier + client secret)
    K->>DB: SessionCheck (ACTIVE?)
    K->>A: access token (10 min: sub, sid, aud = app key), refresh token, ID token
```

- Choosing a role: the one asked for (`kale_role`) if eligible, otherwise the access row's default role if eligible, otherwise the only eligible role, otherwise the picker. With `prompt=none`, Kale answers `login_required` or `account_selection_required` instead of showing a page.
- The token holds no operations. They're looked up on each request (7.3).
- Code: `SignIn/AuthorizeEndpoint.cs`, `SignIn/UserSignIn.cs`, `Pages/Account/*`, `Tokens/TokenEndpoint.cs`, `Tokens/TokenClaims.cs`.

### 7.3 Each request in a client app

1. The JWT bearer handler validates the signature (from AuthService's JWKS), expiry, issuer, audience (= the app's key) and type (`at+jwt` only).
2. The policy from `[Authorize(...)]` (named `kale-operations:{enum}:{members}`) asks:
   - Is session `sid` active? Cached for **20 s**, or **2 min** while the app is receiving events (7.5).
   - What are the effective operations of its role? Cached per role for **5 min**.
   Both questions go over gRPC to AuthService (`SessionGrpcService`, `RoleGrpcService`).
3. Several operations in one attribute mean OR. Several attributes mean AND.
4. **AuthService must answer.** If it can't be reached (no answer within 5 s), an expired cached answer may stand in for up to 5 more minutes; after that the request is refused with **503**. Access is never granted without an answer from AuthService.
5. A refusal says why: **401** when the session has ended (or isn't ACTIVE), **403** when the role lacks the operation, **503** when AuthService can't be reached.

Code: `Auth.Client/OperationAuthorization.cs`, `SessionAccess.cs`, `GrpcLookups.cs`, `TimedCache.cs`.

### 7.4 Token refresh

The front end refreshes about a minute before the access token expires. On refresh, AuthService runs `SessionCheck` (the full ACTIVE definition above), so a stopped session or a lost role can't refresh, even before any event arrives. Refresh tokens are single-use, and each answer carries a new one. A session ends at most 8 h after sign-in, however often it's refreshed.

### 7.5 How a change reaches the client caches

```mermaid
sequenceDiagram
    autonumber
    participant UI as Admin UI
    participant K as AuthService (domain service)
    participant DB as PostgreSQL
    participant L as Every AuthService instance (InvalidationNotificationListener)
    participant C as Client app instances (InvalidationListener)
    C->>L: InvalidationStream.Subscribe (gRPC, app token), kept open
    UI->>K: e.g. remove an operation from a role
    K->>DB: one transaction: the change + outbox_messages row (RoleEdited)
    DB-->>L: on commit, a trigger's pg_notify('kale_invalidation') carries the event
    L-->>C: the event, only to the streams of its application
    C->>C: evict the role (or session) from the cache
    Note over C: the next request asks AuthService again
```

- **Events:**
  - `SessionStopped` evicts the session from the cache.
  - `RoleEdited` evicts the role.
  - `UserDisabled` is for audit only and isn't sent to applications; the sessions it stopped have their own `SessionStopped` events.

  The format is protobuf `InvalidationEvent` (`Auth.Contracts/Protos/invalidation.proto`), sent over the gRPC server stream `InvalidationStream.Subscribe` (`invalidation_stream.proto`, policy `AppCaller`). An application gets only its own sessions' and roles' events.
- **Delivery is at least once.** Events are only hints to evict, so receiving one twice does no harm. Events sent while an instance isn't connected are lost, so `InvalidationListener` clears both caches whenever it (re)connects (when the stream's response headers arrive), and reconnects every 5 s after the stream ends. The cache lifetimes are the fallback: 20 s for a session while no events arrive, 5 min for a role.
- **Only these services write events:** `SessionStopper` (the only way to end a session), `RoleEditor` (the only way to change a role) and `UserAccounts`. `UserAccess` and `GroupEditor` take roles away by stopping the sessions that no longer have their role. A new kind of change that client caches must see needs its own outbox row **in the same `SaveChanges`**.
- **Saving the row is what sends the event.** An `AFTER INSERT` trigger on `outbox_messages` (migration `InvalidationNotify`) calls `pg_notify`, which PostgreSQL delivers on commit, in commit order, and not at all after a rollback. Nothing reads or marks the row afterwards. The hourly `SessionCleanupService` deletes rows older than a day (`OutboxCleanup.KeepFor`); the day is only for looking into a recent problem in SQL.
- **More than one AuthService instance.** Each instance LISTENs on one dedicated connection (`InvalidationNotificationListener`) and passes every event to the streams it holds itself (`InvalidationSubscribers`), so it doesn't matter which instance changed the data or which one an application is connected to. If that connection breaks, the instance ends its streams and refuses new ones until it listens again; applications reconnect and clear their caches. It checks a quiet connection after 30 s and reconnects every 5 s.
- **Limits.** Each stream has a queue of 1000 events and is ended when it overflows, so a slow application never holds up the others. A stream of an application that has been deactivated ends with `PERMISSION_DENIED`.

### 7.6 Admin UI (backend for frontend)

1. The admin signs in to the application `auth` with code + PKCE (`openid-client`). The admin UI keeps the tokens on its own server, in memory (`SessionStore`, 8 h), keyed by the httpOnly cookie `kale_admin_session`.
2. A page reads data in a server component (`adminApi`). A change goes through a server action that starts with `requireSameOrigin()`.
3. Both call `/admin/api` with the admin's bearer token. The token is renewed a minute before it expires, only once even when several calls run in parallel, because refresh tokens are single-use.
4. A 401 or a refused refresh drops the session and shows `/signed-out?state=session-ended`. A 403 (the admin's role lost `auth.Admin`) drops it too, ends it at AuthService and shows `/signed-out?state=not-admin`.
5. A refusal (400) carries a code per reason; the form shows the text for that code from `messages/{tr,en}.json` (`Refusals`), or AuthService's English when there's none.

The decisions are in `admin-ui/src/lib/auth-flow.ts` (no Next.js, unit-tested); the routes only wire them up.

### 7.7 Background jobs (inside AuthService)

| Job | When | What |
|---|---|---|
| `ServerKeyRefresher` | Before startup completes, then hourly | Applies `KeyRotationPolicy` through `KeyRing` (a new key every 30 days, published 1 day before use, kept 1 day after its successor takes over), then reloads OpenIddict's keys without a restart. Broken key storage stops startup; later failures are logged and retried. |
| `SessionCleanupService` | Hourly | Deletes sessions that finished more than `Sessions:KeepFinishedFor` ago (default 7 days), and OpenIddict tokens and authorizations older than the same cutoff. Also deletes outbox rows older than 1 day. |
| `InvalidationNotificationListener` | Always | LISTENs for new outbox rows and passes them to this instance's open streams (7.5). Reconnects every 5 s. |
| `InvalidationListener` (Auth.Client) | Always | Keeps the invalidation stream open and evicts cache entries; reconnects every 5 s when the stream ends. |
| Operation registration (Auth.Client) | At app startup | 7.1 above. |

### 7.8 Configuration and secrets

**Rule:** a secret travels as a **file**, a mounted Podman secret, and never as an environment variable or in `.env`/compose. Everything else comes from configuration (`appsettings*.json`, environment, or `.env` through compose).

```
Podman secret ──mounted at /run/secrets/…──▶ *PasswordFile / *SecretFile setting ──▶ read at startup
```

| Service | Secret settings |
|---|---|
| AuthService | `AuthDb:PasswordFile` (added to `ConnectionStrings:AuthDb`), `DataProtection:CertificatePath` + `DataProtection:PrivateKeyPath` (PEM) |
| Client apps (Auth.Client) | `Kale:ClientSecretFile` |
| Admin UI | `KALE_ADMIN_CLIENT_SECRET_FILE` |

For local `dotnet run`, user secrets take their place: `scripts/dev-db.sh` for AuthService, `scripts/register-app.sh` for an application.

## 8. Decision log: the alternatives and why

`CLAUDE.md` says **what** was decided. This table adds what else was considered and **why**. The decision rows in `CLAUDE.md` have the details.

Most reasons were written down when the decision was made (in `DESIGN.md`, `CLAUDE.md`, a design document or a code comment). The ones marked † weren't: they are my reconstruction. Treat them as likely, not as recorded.

| Decision | Alternatives considered | Why |
|---|---|---|
| **OpenIddict + ASP.NET Core Identity** | Duende IdentityServer, Keycloak | The owner's requirement. Duende isn't open source for commercial use. Keycloak is a separate Java product that would hold the data outside our model. OpenIddict (Apache 2.0) is a library, so its data lives in our database and transactions. † |
| **Our `applications` table owns applications; OpenIddict's client is linked 1:1 by key** | Keep two independent registrations | One home for each fact, changed only by `ApplicationService` in one transaction ([phase-3 doc](../design/phase-3-openiddict.md)). |
| **Keys in PostgreSQL, encrypted with Data Protection, rotated by AuthService (option A)** | PEM files/Podman secrets rotated by hand; ephemeral keys | `DESIGN.md` says keys are "generated and rotated inside the auth service". Works with several instances without shared files. |
| **No operations in tokens; looked up per request with caches** | Operations as token claims | A role change must take effect at once, even on tokens already issued. Tokens stay small. |
| **Code + PKCE, S256 only; access tokens 10 min, sessions 8 h** | Implicit flow; `plain` PKCE; longer tokens | Current OAuth best practice. Short tokens bound what a stolen one can do, and refresh re-checks the session. † |
| **One open session per user and application** | Several parallel sessions | Switching roles is a new sign-in. Keeping only one session makes "which role is this user acting as" clear and makes stopping simple. † |
| **Database constraints for cross-application integrity (composite FKs)** | Checks in code only | An owner rule: a bug or a hand-written SQL statement can't mix applications. |
| **UUID v7 ids, `timestamptz`, snake_case** | Sequential ints; `timestamp` | Ids are ordered by time (good for indexes), can't be guessed, and are safe to expose. Times have no time zone ambiguity. † |
| **No message broker: a gRPC stream from AuthService to each client instance, PostgreSQL LISTEN/NOTIFY between AuthService instances** | RabbitMQ (built first, removed in PR #99), NATS, Kafka | The owner's decision. One service fewer to run, secure and back up. The events are few and small, each application needs only its own, and the stream reuses the gRPC connection and app token the client already has. † |
| **Outbox: saving the row sends the event (trigger + `pg_notify`); rows deleted after a day** | A publisher that polls the table and marks or deletes what it sent | No polling and nothing to mark. Events arrive in commit order, and a rolled-back change sends nothing. Nothing replays old rows, because a reconnecting client clears its caches instead. |
| **In-memory caches in each client instance** | Valkey (shared) | Enough for the first version. Events keep them fresh. Valkey (BSD) is the named option if a shared cache becomes necessary; Redis isn't, because of its license changes. |
| **One superadmin level (`auth.Admin`); AuthService registers itself as application `auth`** | Delegated admins per application | Simplest model that works. The admin API reuses Auth.Client's own `[Authorize]`, so it gets the same checks as every app. |
| **Last-admin check with an advisory lock** | Nothing (risk of locking everyone out) | Two admins removing each other at once would otherwise both succeed. |
| **Flat groups** | Nested groups | Simpler eligibility rules and locking. No need yet. † |
| **No enum rename support** | `[PreviousName]` attribute | Rare, and a rename can be done in steps (add, grant, remove). † |
| **Audit: domain events only, no table** | An audit table now | Not required yet. The outbox events are the hook to add it later. |
| **Next.js backend-for-frontend for the admin UI** | A single-page app holding tokens in the browser; Razor pages inside AuthService | Tokens never reach the browser. The admin UI is deployed separately from AuthService. |
| **Tailwind + Radix UI + TanStack Table + cmdk (MIT)** | PrimeReact / PrimeIcons | PrimeReact v11 and PrimeIcons v8 are proprietary (a paid license per developer). |
| **Podman only; Containerfiles; secrets as files** | Docker; environment variables for secrets | Owner's rule (open source, rootless). Environment variables leak through process listings, `inspect` and crash dumps. |
| **h2c gRPC in local development** (behind `Grpc:AllowInsecureDevOnly`) | TLS locally too | Avoids local certificates. It's refused outside Development/Testing, and TLS is supported. |
| **Issuer `auth.kale.localhost` in the dev stack** | `localhost` plus a container name | The same issuer for the browser and for containers, with no hosts-file changes. |
| **Central package management with transitive pinning; vulnerability audit fails the build** | Versions in each project | One place for versions. Vulnerable packages can't slip in. |

## 9. Security, and a server-side production checklist

The step-by-step installation, tried on a production-like setup, is the [production installation guide](../production/guide.en.md). This section is the short checklist.

The client side of production is in [integration guide §15](../integration/guide.en.md#15-going-to-production). This section is for whoever runs AuthService and the admin UI.

### 9.1 Development-only switches and what stops them

| Switch | What it allows | Guard |
|---|---|---|
| `OpenIddict:AllowInsecureHttpDevOnly` | Plain HTTP for OIDC | Startup fails outside Development/Testing |
| `Grpc:AllowInsecureDevOnly` | An h2c (HTTP/2 without TLS) Kestrel endpoint | Without it, such an endpoint is refused. Outside Development/Testing, the flag itself is refused |
| Auth.Client `AllowInsecureHttpDevOnly` | `http://` authority and gRPC | Startup fails outside Development/Testing |
| `KALE_ALLOW_INSECURE_HTTP_DEV_ONLY` (admin UI) | Plain HTTP | Refused outside Development/Testing |
| Test-token grant (`urn:kale:params:oauth:grant-type:test-token`) | Tokens for any user, for testing | OpenIddict doesn't know the grant outside Development/Testing, and the page doesn't exist there |
| No `Auth:Issuer` | Issuer taken from the request | Required outside Development/Testing |
| Unencrypted Data Protection key ring | Keys stored without a certificate | Outside Development/Testing, startup fails without `DataProtection:CertificatePath` + `PrivateKeyPath` |

### 9.2 Production checklist (AuthService and admin UI)

- [ ] `ASPNETCORE_ENVIRONMENT=Production` (anything other than Development or Testing turns every guard above on).
- [ ] `Auth:Issuer` = the public `https://` address, ending in `/`.
- [ ] TLS on Kestrel for HTTP and gRPC (no `GrpcDevOnly` endpoint), **or** fix the forwarded-headers gap first if a proxy terminates TLS (section 4).
- [ ] `ConnectionStrings:AuthDb` without the password, plus `AuthDb:PasswordFile`.
- [ ] Run `AuthService admin migrate` (a one-shot container) before each new version starts.
- [ ] AuthService reaches PostgreSQL directly or through a **session**-pooling proxy. Each instance keeps one connection that LISTENs for events; a transaction-pooling proxy (PgBouncer in transaction mode) breaks it.
- [ ] Anything between applications and AuthService's gRPC port lets long HTTP/2 streams stay open (the invalidation stream). Auth.Client sends keep-alive pings every 30 s and reconnects by itself, but a proxy that cuts streams often makes applications clear their caches each time.
- [ ] Settings left from the RabbitMQ version (`RabbitMq:*`, `Kale:RabbitMq*`) are ignored; remove them.
- [ ] A Data Protection certificate and private key (PEM), as mounted files.
- [ ] `AuthService admin bootstrap <user> <display-name> <admin-ui-redirect-uri> [<post-logout-uri>]` once, with the password on stdin. Store the admin UI client secret it prints.
- [ ] Admin UI: `KALE_AUTH_ISSUER`, `KALE_ADMIN_UI_URL` (https), `KALE_ADMIN_CLIENT_SECRET_FILE`, `KALE_ENVIRONMENT=Production`, `KALE_TIME_ZONE`. Run **one instance** only (section 4).
- [ ] **Backups.** Back up the whole database, and treat `data_protection_keys` and `server_keys` as a pair. The certificate also has to be kept: without it the key ring can't be decrypted, without the key ring the server keys can't be decrypted, and without the server keys every token and refresh token is invalid. Test a restore.
- [ ] Health checks on `GET /health`. It only says the process runs; it doesn't check the database (section 4).
- [ ] Logs to watch until there are metrics:
  - **Error:** "Refreshing the server keys failed"; in applications, "AuthService couldn't be reached to check the session; access refused (503)", "Couldn't ask AuthService about the session; access refused" and "AuthService rejected this application's operations".
  - **Warning:** "Listening for invalidation events failed; open streams ended", "Cleanup failed"; in applications, "The invalidation stream ended; reconnecting" and "Couldn't register operations".
  - **Information:** refused sign-ins ("Sign-in to {Application} refused for user {UserId}: {Reason}") and every test token issued.

### 9.3 Recovery: when no administrator can sign in

An admin who forgot their password or lost their phone gets back in with `admin set-password <user>` (password on stdin; it also ends a lockout) or `admin reset-two-factor <user>`; both stop their sessions. `admin unlock <user>` only ends a lockout (e.g. someone keeps the account locked with wrong passwords). When no admin account is left, create one. Run the admin commands with the AuthService image and the production configuration (the same settings and mounted secrets as the service). The image's entrypoint is `dotnet AuthService.dll`, so the arguments follow the image name:

```bash
# A new admin user (password on the first line of stdin), then give them the Admin role of auth.
podman run --rm -i <same env and secrets as AuthService> <authservice-image> admin create-user <new-user> "<Display name>" < password-file
podman run --rm <same env and secrets as AuthService> <authservice-image> admin assign-role <new-user> auth Admin

# Or inside a running AuthService container:
podman exec -i <container> dotnet AuthService.dll admin create-user <new-user> "<Display name>" < password-file
podman exec <container> dotnet AuthService.dll admin assign-role <new-user> auth Admin
```

`scripts/dev-stack.sh` runs its admin commands the second way (`podman exec … dotnet AuthService.dll admin …`). Don't use `dotnet run` for this: it adds its own first line to standard output.

`assign-role` also gives the user active access to `auth`. Lockouts end by themselves after 15 minutes, or at once with `admin unlock <user>`. With `SignIn:RequireTwoFactor`, the new admin sets up two-step sign-in right after their password.

## 10. Code tour: where do I change X?

The folder map is in `CLAUDE.md` ("Layout"). Inside AuthService, each folder is one area (`Applications/`, `Operations/`, `Roles/`, `Users/`, `Groups/`, `Sessions/`, `SignIn/`, `Tokens/`, `Keys/`, `Outbox/`, `Invalidation/`, `Grpc/`, `Admin/`). **Data changes only through the area's services**: `ApplicationService`, `OperationRegistrar`, `RoleEditor`, `UserCreator`/`UserAccounts`/`UserEditor`/`UserAccess`, `GroupEditor`, `SessionStopper`, `UserSignIn`, `KeyRing`. Endpoints only call those services.

| I want to… | Where |
|---|---|
| Change an entity | `Domain/<Entity>.cs`, `Persistence/Configurations/<Entity>Configuration.cs`, then `dotnet ef migrations add <Name> --project src/AuthService --output-dir Persistence/Migrations`. `MigrationTests` and `ConfigurationValidationTests` fail if you forget the migration. |
| Change who may sign in, or how the role is chosen | `SignIn/UserSignIn.cs`, `Roles/EligibleRoles.cs`. Keep the lock order ([locking.md](../design/locking.md)). |
| Change what makes a session ACTIVE | `Sessions/SessionCheck.cs` (one place, used by token refresh and gRPC). |
| End sessions for a new reason | Call `SessionStopper.Stop(session)` and save it **with** your change. Never set `EndedAt` yourself. |
| Add an admin API endpoint | `Admin/<Area>Endpoints.cs`. Change data only through the area's service. A `RefusedException` (code from `RefusalCodes`, plus texts in the admin UI's `Refusals`) becomes a 400 automatically. |
| Add an admin UI page or action | `admin-ui/src/app/<area>/` (page, `actions.ts`, `forms.tsx`), API calls and parsing in `admin-ui/src/lib/<area>.ts` (unit-tested), texts in `admin-ui/messages/tr.json` and `en.json` (a test keeps their keys equal). |
| Add an event type | `Auth.Contracts/Protos/invalidation.proto`, `Outbox/OutboxEvents.cs` (with the `application_id` whose streams get it), write it in the same `SaveChanges` as the change, handle it in `Auth.Client/InvalidationListener.cs`. |
| Add a gRPC call for applications | `Auth.Contracts/Protos/*.proto`, `Grpc/*GrpcService.cs` (policy `AppCaller`; other applications' items are `NOT_FOUND`), the caller in `Auth.Client/GrpcLookups.cs`. |
| Change token contents | `Tokens/TokenClaims.cs`. Don't add operations (a rule). |
| Change a sign-in page or its texts | `Pages/Account/*`, `Pages/Shared/_Layout.cshtml`, `wwwroot/kale.css`, `Resources/SharedText.{tr,en}.resx`. No external fonts or scripts. |
| Add a setup command | `Admin/AdminCommands.cs` (and its `Usage`). |
| Add a package | `Directory.Packages.props` (version) plus a version-less `<PackageReference>`. Check the license first. |
| Release the client package | Raise `<VersionPrefix>` in `Directory.Build.props`, then `scripts/publish-client.sh <feed>`. Update `docs/integration` if applications see a difference. |

## 11. Testing and how we work

The rules are in `CLAUDE.md` ("Tests", "Workflow", "PR review"). What matters most:

- **TDD.** Every behaviour starts with a failing test. If a new test passes on its first run, break the code on purpose to prove the test can fail.
- **Real databases.** PostgreSQL through Testcontainers (`[Collection(UsesPostgres.Name)]`, a fresh database per test). App-level tests start the real `Program` (`AuthServiceApp.CreateAsync`, `FakeTimeProvider`). `EndToEnd.Tests` run SampleApp and client apps against an in-memory AuthService.
- **Outside `dotnet test`:**
  - `scripts/smoke-test.sh` runs against the compose stack.
  - `scripts/browser-test.sh` runs Playwright against the admin UI.
  - The admin UI's unit tests run with `npm test`.
- **Branches and PRs.**
  - One branch per feature (`feature/…`, `fix/…`, `chore/…`, `docs/…`).
  - Merge `origin/main` into the branch before opening or updating a PR (merge, don't rebase).
  - Every PR description shows the real `dotnet build` and `dotnet test` output.
- **Review.** After opening a PR, run the `pr-reviewer` agent with its number. It builds and tests the PR in a temporary worktree and posts a review. Fix its blocking and should-fix items, answer each thread in the thread, then resolve it. A human (the owner) approves and merges.

**How Claude Code is used here.** Most of the code was written by Claude Code, working with the owner.
- `CLAUDE.md` is both the team's rulebook and Claude's standing instructions: **editing it changes how the agents work.** Keep it accurate and short. It records decisions, not history.
- `.claude/agents/pr-reviewer.md` defines the reviewer agent.
- The usual loop: the owner states the goal, Claude proposes a plan or design, the owner approves, then TDD on a branch, a PR, the `pr-reviewer` review, fixes, and the owner merges.
- Decisions the owner made along the way went into `CLAUDE.md` in the same PR.
- You don't have to use Claude Code. The rules apply to people as well.

## 12. Troubleshooting (server and dev stack)

For problems an application sees, see [integration guide §16](../integration/guide.en.md#16-troubleshooting).

| Symptom | Cause and fix |
|---|---|
| Any `podman` command, or the tests: "cannot connect", "Docker is either not running or misconfigured" | The Podman machine isn't running: `podman machine start`. For tests, also check `~/.testcontainers.properties` (section 2). |
| AuthService container exits with `CultureNotFoundException` | The image lacks ICU or uses invariant globalization. The Containerfile adds `icu-libs` and turns invariant mode off; keep it that way (TR/EN pages need cultures). |
| A `kale-rabbitmq` container, volume or secret is still there | Left from the RabbitMQ version; compose no longer knows about them. Remove them by hand: `podman rm -f kale-rabbitmq; podman volume rm kale_rabbitmq-data; podman secret rm kale_rabbitmq_password`. |
| `dev-stack.sh`: "The application 'sample' (or 'auth') exists but its secret is gone" | The Podman secret was removed but the database kept the application. `podman compose down -v && ./scripts/dev-stack.sh`. |
| Admin password from `podman secret inspect` doesn't work (Windows) | A byte-order mark or CR LF got into the secret when it was created from PowerShell. Create secrets from Git Bash, or see PR #68. |
| Image build on Windows fails with `archive/tar: missed writing … bytes` | A file named `NUL` was created in the checkout (Git's ssh came first on PATH). Delete it; put Windows' OpenSSH first on PATH. |
| Image pulls or `dotnet restore`/`npm ci` in builds fail with certificate errors | A TLS-inspecting proxy. The Podman VM and the builds must trust the proxy's root certificate (PR #68 shows how). |
| `git fetch`/`push` fails with "SSL peer certificate … was not OK" while `gh` works | The same proxy, for git. Git for Windows uses OpenSSL with its own CA bundle, which lacks the proxy's root certificate. Windows' certificate store has it: `git config --global http.sslBackend schannel` (or `git -c http.sslBackend=schannel push …` once). |
| Startup fails: "Set Auth:Issuer…", "…only allowed in Development and Testing", certificate errors | A guard from 9.1. The message says which setting. |
| Startup fails while loading keys | `server_keys` can't be decrypted: the Data Protection key ring or its certificate doesn't match the database (for example, a database restored without them). See the backups item in 9.2. |
| Events don't reach applications | AuthService's log should say "Listening for invalidation events."; if it warns that listening failed instead, check its database connection (a transaction-pooling proxy breaks LISTEN). The application's log should say "Receiving invalidation events from AuthService."; if it keeps warning that the stream ended, check its gRPC address and anything in between (HTTP/2, long streams). Rows in `outbox_messages` don't tell you whether an event was delivered: they stay a day either way. |
| `dotnet build` fails on a vulnerability audit warning | A package has a known vulnerability. Move it (or the transitive package, pinned in `Directory.Packages.props`) to the patched version, keeping all Microsoft `10.0.x` packages on one version. |

## 13. Glossary

The basic terms (application, operation, role, group, access, session, access/refresh token) are in [integration guide §2](../integration/guide.en.md#2-the-words-youll-meet) ([TR](../integration/guide.tr.md)). Terms used inside Kale's code:

| English (code) | Türkçe | Meaning |
|---|---|---|
| Access row (`UserApplication`) | Erişim satırı | A user's access to one application: active or not, with an optional default role. |
| Effective operations | Etkin işlemler | A role's granted operations plus everything they imply, without obsolete ones. |
| Implication (`[Implies]`) | Kapsama | Holding one operation also grants another. |
| Obsolete operation | Eskimiş işlem | An operation the application no longer declares. It is kept but can't be granted. |
| ACTIVE session | ETKİN oturum | The full definition in 6.4 (`SessionCheck`). |
| App token | Uygulama belirteci | An application's client-credentials token for calling AuthService (`aud` = `urn:kale:auth-api`, no `sid`). |
| Outbox | Giden kutusu (outbox) | Table of events saved with the change. Saving a row sends its event to AuthService's instances (a trigger, `pg_notify`), which pass it to the applications' streams. Rows are deleted after a day. |
| Invalidation event | Geçersiz kılma olayı | `SessionStopped`, `RoleEdited`, `UserDisabled`: tells client apps to drop a cached answer. |
| Issuer | Yayımlayıcı (issuer) | AuthService's public base address. It appears in every token. |
| Key ring | Anahtar halkası | Data Protection's keys, which encrypt `server_keys`. |
| BFF (backend for frontend) | Ön yüz için arka uç (BFF) | The admin UI's server, which holds the tokens instead of the browser. |
| Fail closed | Kapalı kalma | When AuthService can't answer, refuse instead of allowing. |
| Superadmin (`auth.Admin`) | Süper yönetici | The only admin level. |
| h2c | h2c | HTTP/2 without TLS. Used for gRPC in local development only. |
