# LifeMate Command Center

LifeMate Command Center is the staff-facing web client for [LifeMate](https://github.com/Hamrez95/LifeMate), a digital health and family care development project. It explores how a small operations team can manage the ecosystem while keeping staff permissions, caregiver consent and health data access separate.

**LifeMate is paused, not forgotten.** Command Center contains implemented admin surfaces and work in progress. This repository provides source and technical review material. No public admin account or verified production demo is offered.

AI agents and new contributors should start with the [Command Center handoff](docs/project/AI_HANDOFF.md) before exploring this repository.

## What to explore

- `app/` contains Next.js routes and layouts for authentication and administrative workflows, including users, commerce, operations and feature controls.
- `src/` contains the TypeScript frontend implementation, staff navigation, authentication and API adapters.
- `tests/` and `e2e/` contain Vitest contract tests and Playwright browser suites.
- The [architecture notes](docs/architecture/ADMIN_DATA_SOURCE_PARITY.md) describe route-to-data contract coverage. Individual modules depend on the corresponding backend data and operational gates.

The Next.js browser UI uses Supabase Auth and calls the [separate Admin Edge API](https://github.com/Hamrez95/LifeMate/tree/main/supabase/functions/lifemate-admin-api). Staff MFA and authorization are server-side boundaries. The administrative client must use that boundary for protected data. An ordinary staff role does not grant health-record access.

## Local review

Use Node.js 24 as in [CI](.github/workflows/ci.yml) and run `npm ci`. A build requires the public configuration listed in [.env.example](.env.example). The following build uses only loopback URLs and a placeholder. It does not enable sign-in.

```bash
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321 \
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=ci-placeholder-publishable-key \
NEXT_PUBLIC_ADMIN_API_URL=http://127.0.0.1:54321/functions/v1/lifemate-admin-api \
npm run build
```

For authenticated local development, create `.env.local` using the example and configure an isolated Supabase Auth instance, compatible Admin API and authorized synthetic staff account. Run `npm run dev` and open `http://localhost:3000`. Keep production configuration and privileged credentials outside the browser.

Run `npm run security:check`, `npm run lint`, `npm run typecheck` and `npm test` before proposing changes. The full set of checks is in [CI](.github/workflows/ci.yml). Tests and a static build do not validate live authorization or staff access.

[Contribution workflow and credits](https://github.com/Hamrez95/LifeMate#collaborate) · [Security reporting](SECURITY.md) · [Website source](https://github.com/Hamrez95/lifemate-web)

Hamidreza Pakpour originated and leads development of the LifeMate ecosystem. No project-wide open-source license is identified for this repository at this revision. Contact the maintainer about commercial use, redistribution or use of the LifeMate brand.
