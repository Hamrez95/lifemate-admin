# LifeMate Command Center: agent and developer handoff

Start with the [repository overview](../../README.md), [engineering rules](../../AGENTS.md) and [open Admin issues](https://github.com/Hamrez95/lifemate-admin/issues?q=is%3Aissue+is%3Aopen). Check the current default branch, the issue's actual state and the exact PR head before relying on old roadmap or CI notes. The [verification guide](CURRENT_STATE.md) separates source evidence from hosted behavior.

## First 15 minutes

1. Reproduce in a clean fork using Node.js 24 and `npm ci`. Start with [loopback build and synthetic QA](../../README.md#local-review-without-accounts-or-sms); no production credentials, SMS or connected services are needed.
2. Locate the route in [`app/`](../../app), shared UI in [`src/components/`](../../src/components), and the corresponding parser/adapter in [`src/lib/admin-api/`](../../src/lib/admin-api). Use the [canonical source map](../architecture/ADMIN_DATA_SOURCE_PARITY.md) as a starting point, then read the current files.
3. For authorization, read [`src/lib/auth/`](../../src/lib/auth) and the [Core Admin API implementation](https://github.com/Hamrez95/LifeMate/tree/main/supabase/functions/lifemate-admin-api). Supabase sign-in identifies the account; the server decides what staff can see or change.
4. Use the existing [UI building guide](BUILDING_ADMIN_UI.md) for Persian-first, RTL/LTR-safe, keyboard-accessible shared patterns. Choose a small change that is reviewable independently.
5. Run checks for the exact revision and open an upstream PR from your fork. Report the test commands and results, whether fixtures or live services were used, and what remains unverified.

## Keep these boundaries

- **Authentication → staff membership → MFA/AAL2 → operation permissions** are separate checks. Hiding a route is not authorization. Do not query business tables as a fallback for an unavailable Admin API.
- **Relationship, consent and access grant** are different states. Ordinary staff roles, including senior roles, do not gain private health access. Sensitive access requires the applicable purpose, scope, time limit and audit contract.
- **Empty, unavailable, stale, partial and forbidden** are different responses. Preserve source/exclusion metadata and permission failures. Never fill gaps with fixture values or label an unverified provider result as published or healthy.
- Sensitive changes require server-side authorization, validation, audit and idempotency where the contract calls for it. Keep authenticated operational data out of shared caches; preserve paging and bounded fetches.
- Use only synthetic QA staff/users and test tokens. Do not request production access, send real SMS, or attach actual health records, account identifiers, tokens or screenshots containing real data.
- Commerce distinguishes plan, entitlement, order, transaction, provider event, promotion and discount code. Do not collapse these concepts, guess provider outcomes or round lossless money fields.
- Analytics must preserve metric definitions, dates, source provenance and suppression where configured. Do not infer small cohorts or export private health attributes through an analytics view.

## Choose a verification path

| Change | Evidence to bring to review |
| --- | --- |
| Documentation or navigation | Confirm current file/issue links and run formatting and public-source boundary checks. |
| UI or accessibility | Add coverage in [`e2e/`](../../e2e) or a focused fixture; follow the [browser QA gate](../qa/COMMAND_CENTER_QA_GATE.md). Verify RTL, keyboard interaction and denied/unavailable states where relevant. |
| Auth, permissions or API client | Test accepted and denied paths with synthetic evidence, preserve parser invariants, and link the exact Core contract. Never test using another person's data. |
| Data or performance | Test realistic bounded datasets through the approved read model and apply the [performance guardrails](PERFORMANCE_GUARDRAILS.md). |
| Environment or deployment | See [delivery notes](../operations/DELIVERY.md). Use your own development project for integration evidence. A public PR grants no production access. |

If a Core contract is missing, preserve the current Admin fallback state and propose the contract upstream rather than implementing a second source of truth in this repository.
