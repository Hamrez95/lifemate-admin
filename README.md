# LifeMate Command Center

When someone needs help updating an account or resolving a support issue, staff need the right tools without browsing that person’s health history. Command Center brings those tools together for the [LifeMate ecosystem](https://github.com/Hamrez95/LifeMate), with separate permissions for account, support, commerce and security tasks.

**Status:** Public source for technical review and contribution. The product is paused. There is no public staff account or verified production demo. A route, passing test or build artifact is not evidence that a connected service has been configured or rolled out.

[🖼 Interface preview](#interface-preview) · [🛠 Run it locally](#local-review-without-accounts-or-sms) · [🧭 Code map](#code-map) · [Agent handoff](docs/project/AI_HANDOFF.md)

## Interface preview

![Command Center design artwork: green and blue paths on the LifeMate landscape](public/design-assets/ecosystem-paths-v1.webp)

![Command Center RTL operations view: sidebar, operations workspace and a clear server-authorized status](e2e/mfa-workspace.spec.ts-snapshots/authorized-operations-workspace-desktop-chromium-linux.png)

*A saved browser QA snapshot of the Persian operations layout using synthetic staff access. The central panel is a placeholder for an unfinished workflow; it does not display live telemetry. [Mobile view](e2e/mfa-workspace.spec.ts-snapshots/authorized-operations-workspace-mobile-chromium-linux.png) · [Current browser test source](e2e/mfa-workspace.spec.ts).*

## What is in the source

| Area                       | What to look at                                                                                                                                                                                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Accounts and relationships | [User directory and User 360](app/users), [relationship and access-grant views](app/relationships), [support workflows](app/support). Relationship, consent and access-grant states are separate.                                                                                                                |
| Operations and security    | [Operations and release evidence](app/operations), [RBAC, workforce and audit views](app/security), and [privacy controls](app/privacy). A visible route does not confer permission to use it.                                                                                                                   |
| Commerce and analytics     | [Plans, entitlements, subscriptions, transactions and rewards](app/commerce), plus [KPI, funnel and cohort views](app/analytics). Missing data remains unavailable or not instrumented.                                                                                                                          |
| Marketing, finance and AI  | [Marketing review workflows](app/marketing), [finance views](app/finance), and [AI advisor views](app/ai). Individual features depend on Core data, scoped permissions and provider configuration. The public checkout does not prove provider connectivity, live publishing or access to a configured AI model. |
| Desktop and web packaging  | The [web manifest](app/manifest.ts) and optional [.NET Windows launcher](desktop/LifeMateCommandCenter) wrap the same Admin workspace. Public CI can build and check this code; it does not distribute a production-connected application.                                                                       |

For a route-by-route map of data sources and unavailable states, see [Admin data-source parity](docs/architecture/ADMIN_DATA_SOURCE_PARITY.md). See the [verification guide](docs/project/CURRENT_STATE.md) for what each class of evidence actually proves.

## How it fits together

```mermaid
flowchart LR
    Staff["Staff browser"] --> Web["Command Center (Next.js)"]
    Web --> Auth["Supabase Auth / workforce auth"]
    Web --> API["LifeMate Core Admin Edge API"]
    API --> Check["Server-side MFA, permissions and audit"]
    Check --> Data["Approved Admin read models and operations"]
```

**Text equivalent:** The browser uses the Next.js app and the configured Supabase Auth project to sign in. The separate [Core Admin API](https://github.com/Hamrez95/LifeMate/tree/main/supabase/functions/lifemate-admin-api) enforces membership, MFA and permissions before returning approved data or applying a mutation. The browser does not call protected business tables directly. The mobile healthcare API remains a separate boundary.

## Stack and versions

The [package manifest](package.json) declares inputs; [package-lock.json](package-lock.json) is the resolved npm source of truth. Use `npm ci` rather than selecting newer versions independently.

| Technology                                 | Declared                          | Resolved in the lockfile / selected by CI                                                                              |
| ------------------------------------------ | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Node.js                                    | `>=20.9.0` in the app manifest    | **24** in CI; use this major. The locked Supabase JS package requires Node `>=22`.                                     |
| Next.js App Router                         | `16.5.1`                          | `16.5.1`                                                                                                               |
| React / React DOM                          | `19.2.7` / `19.2.7`               | `19.2.7` / `19.2.7`                                                                                                    |
| Supabase JS / SSR                          | `2.111.0` / `0.12.4`              | `2.111.0` / `0.12.4`                                                                                                   |
| TypeScript                                 | `^6.0.0`                          | `6.0.3`                                                                                                                |
| ESLint / Next.js ESLint config / Prettier  | `9.39.5` / `16.2.11` / `3.9.0`    | `9.39.5` / `16.2.11` / `3.9.0`                                                                                         |
| Vitest / Playwright / axe-core Playwright  | `^4.1.0` / `^1.62.1` / `^4.13.0`  | `4.1.12` / `1.62.1` / `4.13.0`                                                                                         |
| Node / React / React DOM type declarations | `^24.0.0` / `^19.2.0` / `^19.2.0` | `24.13.3` / `19.2.18` / `19.2.4`                                                                                       |
| Optional Windows launcher                  | `net8.0-windows` (Windows Forms)  | Declared in the [launcher project](desktop/LifeMateCommandCenter/LifeMateCommandCenter.csproj); not an npm dependency. |

## Local review without accounts or SMS

Use Node.js 24 and run `npm ci`. To compile without any service accounts, use loopback URLs and a placeholder publishable key. This verifies the build; the placeholder does not enable sign-in.

```bash
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321 \
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=ci-placeholder-publishable-key \
NEXT_PUBLIC_ADMIN_API_URL=http://127.0.0.1:54321/functions/v1/lifemate-admin-api \
npm run build
```

For browser verification, the [QA harness](scripts/qa/start-e2e-server.mjs) starts local Next.js and synthetic Supabase Auth, workforce auth and Admin API services:

```bash
npx playwright install chromium
npm run test:qa
```

See the [QA guide](docs/qa/COMMAND_CENTER_QA_GATE.md) for the mock MFA, role denial and visual/accessibility checks. The QA suite does not contact a real SMS provider, authorize real staff or validate hosted configuration.

## Run with your own backend

1. Use the Core [fork database guide](https://github.com/Hamrez95/LifeMate/blob/main/docs/development/FORK_DATABASE_SETUP.md) for a fresh local or dedicated development project. Use the same reviewed Core revision for the migrations, administrative setup, and `lifemate-admin-api` / `lifemate-admin-auth` Edge functions.
2. Copy [`.env.example`](.env.example) to `.env.local`. Set `NEXT_PUBLIC_SUPABASE_URL` to your own project URL, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` to that project's publishable key, and `NEXT_PUBLIC_ADMIN_API_URL` to its `/functions/v1/lifemate-admin-api` URL. The Next.js workforce auth proxy defaults to the `lifemate-admin-auth` function on the configured project.
3. Provision a synthetic staff account using the Core setup; sign-in alone never grants Admin permissions, and ordinary staff access requires server-verified MFA. Run `npm run dev` and open `http://localhost:3000`.
4. Keep SMS credentials in your own Core Supabase project's server-side secrets if testing real SMS. The Admin client does not configure or store an SMS provider key. Don't import production data or reuse another project's credentials.
5. The deployment parity GitHub lookup is off unless you set server-only `LIFEMATE_ADMIN_REPOSITORY` to your own `owner/repo`. Optional `GITHUB_READ_TOKEN` must stay server-side.

## Code map

| Path                                                                                                                   | Owns                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [`app/`](app)                                                                                                          | Next.js routes, layouts, local API routes and action entry points.                    |
| [`src/components/`](src/components) and [`src/config/`](src/config)                                                    | Shared UI, design-system primitives and navigation configuration.                     |
| [`src/lib/admin-api/`](src/lib/admin-api), [`src/lib/auth/`](src/lib/auth) and [`src/lib/supabase/`](src/lib/supabase) | Core Admin API adapters, permissions/session helpers and Supabase client integration. |
| [`tests/`](tests), [`e2e/`](e2e) and [`scripts/qa/`](scripts/qa)                                                       | Unit/contracts, browser checks and loopback fixtures.                                 |
| [`docs/`](docs), [`.github/workflows/`](.github/workflows) and [`desktop/`](desktop)                                   | Architecture/QA/runbooks, CI definitions, and the optional launcher.                  |

## Contribute

Start with the [open Admin issues](https://github.com/Hamrez95/lifemate-admin/issues?q=is%3Aissue+is%3Aopen), the [engineering rules](AGENTS.md), or the [agent handoff](docs/project/AI_HANDOFF.md). Fork this repo and open a focused upstream PR. Include the commands and results you ran, the route/API contract affected and any checks you could not run. For UI changes, show reproducible synthetic states; never attach real staff, user or health data.

Run `npm run format:check`, `npm run security:check`, `npm run architecture:check`, `npm run delivery:check`, `npm run workflow:check`, `npm run lint`, `npm run typecheck` and `npm test`. Use the loopback build above and the browser suite for behavior changes; [CI](.github/workflows/ci.yml) and [QA](.github/workflows/qa.yml) are the authoritative check definitions. A deployment is a separate, explicitly authorized operation.

[Core: mobile, backend and migrations](https://github.com/Hamrez95/LifeMate) · [Web: public site source](https://github.com/Hamrez95/lifemate-web) · [Project collaboration](https://github.com/Hamrez95/LifeMate/issues/1260) · [Security reporting](SECURITY.md)

No project-wide open-source license is identified for this repository at this revision. Use the project collaboration channel for licensing, redistribution or brand-use questions.
