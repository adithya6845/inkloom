<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="apps/web/public/logo-wordmark-invert.png">
  <img src="apps/web/public/logo-wordmark.png" alt="Inkloom" width="280">
</picture>

**Specialised AI models for logo design.**

[inkloom.art](https://inkloom.art)

</div>

---

## What we are building

A logo is not a picture. It is a constructed object with rules: a mark that
holds at sixteen pixels and on the side of a building, letterforms spaced by
eye rather than by metric, clear space derived from the mark's own geometry,
and lockups that still read when one of them is all you have room for.

General image models do not work this way. They produce something
logo-shaped — a plausible arrangement of marks with no construction behind it,
no reasoning about the business, and nothing you can hand to a printer or a
sign maker.

Inkloom is building models that construct a mark the way a studio does, as a
sequence of decisions that can each be explained:

| Stage                   | What it produces                                                                                                                                                                       |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Brand analysis**      | Turns a description of a business — sector, audience, tone, competitors — into concrete constraints: stroke weight, width, geometry, counter shape, which symbol families fit          |
| **Typography**          | Selects and fits letterforms against those constraints, then does the work that makes a wordmark: optical spacing, kerning at display size, a custom ligature where the name needs one |
| **Symbol construction** | Composes geometric primitives under construction rules — shared radii, tangent junctions, consistent terminals — so the result is built rather than sampled                            |
| **Composition**         | Optical alignment rather than mathematical centring, clear-space ratios taken from the mark itself, and the lockup variants a brand actually needs                                     |

The output is meant to be a specification, not a bitmap: a mark you can describe,
defend and reproduce.

---

## Where we are

**Early access is open at [inkloom.art](https://inkloom.art).** Create an
account, redeem a code, and credits are reserved against your account.

**Generation is not live yet.** We would rather say that plainly than imply
otherwise: every page in the product says so, credits are described as reserved
rather than spendable, and the feature flags that would switch generation on
default to off and are not togglable from the console — because enabling a flag
whose feature does not exist exposes a broken surface rather than a feature.

What runs today is the platform the models will ship on. Accounts and
authentication, the credit ledger, the access-code system, the operations
console, and the machinery around them: backups that are restore-tested rather
than merely taken, an alerting pair where each half watches what the other
cannot see, and a deployment path that refuses to migrate a database whose
identity has not been confirmed.

### What comes next

Generation itself, then the things that only make sense once it exists: export
in the formats a designer and a printer each need, brand kits, revision history
on a mark, and paid plans. None of it is claimed as present until it is.

---

## About this repository

This source is published so the engineering can be read and audited — in
particular the security and data-handling claims we make. It is not a
distribution: see [LICENCE](LICENCE).

Found a security issue? [SECURITY.md](SECURITY.md) says where to send it and
what to expect. Please do not open a public issue.

Operational documentation — deployment, incident response, environment and
runbooks — is kept internal. Source comments occasionally point at it by
filename; that is a reference for the people who run the service, not a broken
link. It describes how the service is operated, which is of no use to a reader
and of some use to an attacker.

Built on Cloudflare Workers, Postgres and React Router, with the application and
its API served from one origin — which is what makes the session cookie
first-party and removes cross-origin handling entirely.

The test suite runs against a real database, a real browser and a real mail
server rather than mocks of any of them, because the guarantees that matter here
are transaction guarantees and a mock cannot have one. The test that matters
most fires twenty-five simultaneous redemptions of a single code at a real
database and asserts that exactly one redemption, one ledger entry and one
balance exist afterwards.

## Develop locally

### Prerequisites

- Node.js 22 or newer and pnpm 11.9.0 (the version declared by `package.json`).
- Docker Compose v2 for the local PostgreSQL and Mailpit services.

### Setup and run

From the repository root:

```sh
cp .env.example .env
pnpm install --frozen-lockfile
pnpm up
pnpm db:migrate
```

The Compose file binds PostgreSQL to `127.0.0.1:5433` and Mailpit to
`http://localhost:8025` (SMTP port 1025). On its first initialization, the
PostgreSQL volume also creates the separate `inkloom_test` database used by
integration tests.

The app runs inside Wrangler's local Worker runtime, which reads runtime secrets
from `apps/web/.dev.vars`; the root `.env` is used by CLI scripts and the build.
For the local defaults in `.env.example`, copy the Worker-required secrets into
Wrangler's ignored local file:

```sh
grep -E '^(BETTER_AUTH_SECRET|ACCESS_CODE_PEPPER|IP_HASH_PEPPER|TURNSTILE_SECRET_KEY)=' .env > apps/web/.dev.vars
```

These are development-only sample values, not production credentials. If you
customize `ADMIN_PATH`, set the same value in both `.env` and
`apps/web/.dev.vars`: the route is selected at build time and checked again at
runtime. Do not commit either local environment file.

Then start the app:

```sh
pnpm dev
```

Open `http://localhost:5173`. Local mail sent through the default Mailpit
transport is visible at `http://localhost:8025` and does not go to real
recipients.

### Tests and checks

```sh
pnpm test:unit       # Pure unit tests; no database required
pnpm test            # Unit plus integration tests; integration tests use the local inkloom_test database
pnpm test:security   # Security tests against the local test database
pnpm test:e2e        # Browser journeys; requires the local services and Playwright Chromium
pnpm typecheck
pnpm lint
pnpm format:check
pnpm build
```

Integration and security tests migrate and truncate their isolated test
database. Their setup refuses a non-local database or a database whose name
does not contain `test`; do not point `TEST_DATABASE_URL` at data you need to
keep. `pnpm test` intentionally excludes the security and end-to-end projects.

### Code layout

- `apps/web` contains the React Router server-rendered app and its Cloudflare
  Worker entry point. The Worker serves the web app and `/api/*` from the same
  origin.
- `packages/api` provides the Hono API; `packages/core` contains shared domain
  logic; `packages/db` owns the PostgreSQL schema and migrations; and
  `packages/email` provides email transports and templates.
- `e2e` contains Playwright browser journeys. Unit, integration, and security
  tests are grouped by project in `vitest.config.ts`.

The local environment contract and development-only values are documented in
`.env.example`; deployed secrets and operational procedures are deliberately
not included in this public repository.

---

## Contact

|          |                                                                       |
| -------- | --------------------------------------------------------------------- |
| General  | <support@inkloom.art>                                                 |
| Security | <security@inkloom.art> — please read [SECURITY.md](SECURITY.md) first |

---

<div align="center">

Copyright © Inkloom. All rights reserved.

</div>
